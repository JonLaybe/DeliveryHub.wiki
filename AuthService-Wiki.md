	Access token (JWT) — короткоживущий токен (5 минут) для вызова API.
	Refresh token — длинноживущий токен ( 30 дней) для получения нового access token.
	JWKS — публичные ключи AuthService для проверки подписи JWT (они сами тоже в формате JSON).
	User token — JWT с typ=user, содержит роли (role) и scope.
	Service token — JWT с typ=service, sub=clientId, scope.

AuthService endpoints

•	JWKS: GET /.well-known/jwks.json

•	User login: POST /api/v1/auth/login

•	User refresh: POST /api/v1/auth/refresh

•	Service token: POST /api/v1/auth/service-token

•	Admin создает user-а: POST /admin/users

•	Admin добавляет role user-у: POST /admin/users/{id}/roles



# 1. Регистрация пользователя
Регистрация создаёт запись пользователя в таблице users и назначает дефолтную роль Customer.

По-нормальному регистрация должна идти с сайта. Пока нет. Позже сделаю отдельный endpoint:

•	POST /api/v1/auth/register (публичный)

Сейчас есть только админская ручка:

•	POST /admin/users — создаёт пользователя. Пока не защищена авторизацией. Позже нужно закрыть /admin/* ролью [Admin].

**Пример **Регистрация, пока через админский endpoint:

POST /admin/users

{

  "email": "user@example.com",

  "password": "Qwerty123!"

}

# 2. Аутентификация пользователя (login и токены)

### Логин:

POST /api/v1/auth/login

### Request:

{

  "email": "user@example.com",

  "password": "Qwerty123!"

}

### Response:

{

  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",

  "token_type": "Bearer",

  "expires_in": 900,

  "refresh_token": "...."

}

Где:

•	access_token — отправляется в core сервисы как Authorization: Bearer <token>

•	refresh_token — хранится на клиенте (говорят, что лучше http-Only cookie или защищённое хранилище). Используется только для хождения на /refresh.

### Обновление access token (refresh):

POST /api/v1/auth/refresh

### Request:

{

  "refreshToken": "<refresh_token>"

}

### Response 
 новый access и новый refresh (это и есть ротация).

# 3. Как пользователь вызывает core микросервисы

### Что делает клиент (сайт):

1	Логинится в AuthService и получает access_token.

2	При вызове core сервисов добавляет заголовок:

	Authorization: Bearer <access_token>

### Что делает core микросервис:

1	принимает JWT

2	проверяет подпись по JWKS AuthService

3	проверяет issuer/exp/audience

4	строит ClaimsPrincipal (User)

5	дальше применяет правила авторизации (по ролям или политикам – как решите на своем микросервисе).

# 4. Как core микросервисы получают и используют токены (service-to-service)

Пусть, например, OrderService хочет получить данные из → DiscountService.

Принципиальная схема такая:
1. OrderService получает service-token у AuthService.
2. OrderService вызывает DiscountService с заголовком Authorization: Bearer <token>.
3. DiscountService проверяет:
   - токен подписан AuthService;
   - подпись валидна через JWKS;
   - токен не истёк;
   - typ = service;
   - scope содержит нужное разрешение, например discount.read.

ВАЖНО: принимающий сервис (DiscountService) может валидировать подпись токена без обращения к AuthService на каждый запрос. Для этого достаточно после старта сервиса скачать публичные ключи для валидации JWT тут: GET http://localhost:7119/.well-known/jwks.json

## 1) Как OrderService получает service-to-service token у AuthService для чтения данных из DiscountService

OrderService отправляет запрос:
POST /api/v1/auth/service-token (если ntcnbnm через postman, внешний адрес POST http://localhost:7119/api/v1/auth/service-token)

request body: JSON

{

  "clientId": "orders-service",

  "clientSecret": "order-service-secret-dev",

  "scope": "service discount.read"  //ВАЖНО: точное название смотри в docker-compose.yml для order-service. Для запроса service admin.root -> будет 403 Forbidden

}


В ответ получает Response: JSON 

{

  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6...", // это JWT, который OrderService будет использовать при запросе в DiscountService

  "token_type": "Bearer",

  "expires_in": 900 //Токен живёт 900 секунд, то есть 15 минут

}

Что внутри service-to-service token:

{
  "sub": "order-service", //Кто делает запрос
  "typ": "service", //Тип токена
  "scope": "service discount.read", //Права, которые получил сервис
  "iss": "AuthService", //Кто выпустил токен
  "nbf": 1779724125,
  "exp": 1779725025
}


## 2) Где OrderService хранит полученный service-to-service token

Service token хранится в памяти процесса (in-memory cache) вместе со временем истечения (expires_at).
Не надо на каждый запрос к Discount лезть в Auth.
OrderService перед запросом в DiscountService проверяет, есть ли актуальный service-token в памяти.
Если токена нет — получает новый у AuthService.
Если токен есть и ещё не истекает — использует его.
Если токен скоро истечёт — заранее получает новый.
Например, токен живёт 15 минут. Тогда OrderService может обновлять его за 1–2 минуты до истечения.

### Как микросервис А использует токен при вызове другого микросервиса В:

Сервис A делает HTTP запрос к сервису B: 

GET http://discount-service:8080/api/v1/discount/rules

и кладёт в header токен ровно так же, как user JWT: 

Authorization: Bearer <cached_service_access_token>

## 3) Как сервис B принимает запрос и валидирует service token

В сервис B приходит обычный HTTP запрос, где есть заголовок:

Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6...

Сервис В уже имеет:

* AddAuthentication().AddJwtBearer(...)

* UseAuthentication(); UseAuthorization();

* валидация подписи — по JWKS AuthService (/.well-known/jwks.json)

* проверяются: iss (AuthService), exp (срок) и подпись RS256 - если что-то не верно → вернёт 401 автоматически.

Чтобы эндпоинт сервиса В был только для сервисов, его помечают:

* [Authorize(Policy="ServiceOnly")]  , то есть требовать claim ServiceOnly: typ=service 
* дополнительно можно требовать [Authorize(Policy="Scope.Orders")]

После успешной авторизации контроллер сервиса B работает как обычно и возвращает HTTP response сервису A:

200 + JSON, или 403/401 если авторизация не прошла.

# 5. Авторизация на core микросервисах

Договорились, что на фронте refresh_token и access_token будем хранить в localStorage.
Это не безопасно, но для простоты пока так. В идеале надо refresh_token хранить в HttpOnly cookie, а access_token хранить в памяти приложения, для React в store/контексте, без записи в localStorage.

## 1) От фронта приходит запрос вида:

Когда будет через gateway:

GET https://api.example.com/api/v1/orders/123

Пока напрямую (в dev):

GET http://localhost:8081/api/v1/orders/123

С заголовком (именно header) "Authorization: Bearer <access_token>"

## 2) Как настроена аутентификация и авторизация на core-сервисе (Program.cs)

Добавить NuGet: Microsoft.AspNetCore.Authentication.JwtBearer.

Включить авторизацию и аутентификацию в микросервисе.
После var app = builder.Build(); добавить:

app.UseAuthentication();
app.UseAuthorization();

Как проверяем токен на сервисе:
1. Публичные ключи берём из /.well-known/jwks.json
2. Проверяем issuer = "AuthService"
3. Шифрование по RS256

Как это выглядит в коде (нашла пример в чужом проекте): 
// 1) AuthN: JWT Bearer

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.RequireHttpsMetadata = false;

        // откуда брать ключи подписи (JWKS)
        //options.MetadataAddress = "http://auth-service:8080/.well-known/openid-configuration"; 
        // пока у меня нет openid-configuration, поэтому НЕ используем это

        // А делаем через IssuerSigningKeyResolver (ниже):
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = "AuthService",
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromSeconds(30),

            ValidateIssuerSigningKey = true,

            RoleClaimType = ClaimTypes.Role,
            NameClaimType = ClaimTypes.Name
        };

        // Подпись через JWKS: сюда подключается резолвер ключей
        options.TokenValidationParameters.IssuerSigningKeyResolver =
            (token, securityToken, kid, validationParameters) =>
            {
                // Здесь нужно вернуть IEnumerable<SecurityKey> по kid из JWKS.
                var jwksJson = new HttpClient().GetStringAsync("http://auth-service:8080/.well-known/jwks.json").GetAwaiter().GetResult();
                var jwks = new JsonWebKeySet(jwksJson);

                // Если kid найден — вернет нужный ключ; если kid нет — вернет все
                return jwks.Keys;
            };
    });

// 2) AuthZ: policies
builder.Services.AddAuthorization(o =>
{
    o.AddPolicy("ServiceOnly", p => p.RequireClaim("typ", "service"));
    // пример для user-only:
    o.AddPolicy("UserOnly", p => p.RequireClaim("typ", "user"));
});

## 3) Как закрывать контроллеры/методы

Вариант 1: закрыть весь контроллер:

using Microsoft.AspNetCore.Authorization;

[Authorize] // нужен любой валидный JWT

[ApiController]

[Route("api/v1/orders")]

public class OrdersController : ControllerBase

{

     [HttpGet("{id}")]

     public IActionResult GetOrder(Guid id) => Ok();

 }

Вариант 2: закрывать только некоторые методы

[ApiController]

[Route("api/v1/orders")]

public class OrdersController : ControllerBase

{

    [HttpGet("{id}")]

    [Authorize] // читать можно только авторизованным

    public IActionResult GetOrder(Guid id) => Ok();

    [HttpPost]

    [Authorize(Roles = "Admin")] // создавать может только Admin

    public IActionResult CreateOrder() => Ok();

}


Вариант 3: закрыть policy (например, только сервисы)

[Authorize(Policy = "ServiceOnly")]

[HttpPost("internal/recalc")]

public IActionResult RecalcSomething() => Ok();

## 4) Как именно происходит проверка подписи через JWKS

4.1) Middleware JwtBearer достаёт токен: берёт заголовок Authorization, проверяет что там Bearer <jwt>, извлекает JWT строку.

4.2) JWT разбирается на части

JWT = header.payload.signature

Где: 
* header содержит alg=RS256, kid=auth-key-001
* payload содержит claims (sub, typ, role, scope, exp, iss)

4.3) Получение публичного ключа по kid

Через IssuerSigningKeyResolver handler видит kid; затем вызывает resolver; resolver скачивает /.well-known/jwks.json; находит ключ с нужным kid → получает n и e; строит SecurityKey.

4.4) Проверка подписи

JwtBearer вычисляет подпись заново:

* Берёт base64url(header) + "." + base64url(payload)
* Проверяет RSA SHA256 подпись against signature
* Если подпись не совпала → 401

4.5) Проверка стандартных валидаторов
* issuer: iss == "AuthService"
* lifetime: exp > now (+ ClockSkew)

Если всё ок → формируется ClaimsPrincipal (HttpContext.User).

4.6) Авторизация

UseAuthorization() + [Authorize]:

* проверяет, аутентифицированный ли юзер
* если [Authorize(Roles="Admin")] → проверяет наличие role claim
* если policy → проверяет claim typ и т.п.

Если не проходит → 403 (или 401, если вообще не аутентифицирован).


