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

Пусть сервис A хочет получить что-то из сервиса B.

В конфигурации сервиса A (env/secret store) лежит его "учётка":

* Auth__BaseUrl = http://auth-service:8080 (внутри docker сети)

* Auth__ClientId = orders-service

* Auth__ClientSecret = supersecret

* Auth__Scope = orders

## 1) Сервис A вызывает хочет получить у AuthService /service-token

Core сервис получает service token у AuthService:

Сервис A делает HTTP POST:

URL: 
POST /api/v1/auth/service-token

Body: JSON

{

  "clientId": "orders-service",

  "clientSecret": "supersecret",

  "scope": "orders"

}

Где хранится clientSecret :  либо в переменных окружения , либо в  secret storage 

В ответ получает Response: JSON 

{

  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",

  "token_type": "Bearer",

  "expires_in": 900

}

## 2) Где и как сервис A хранит этот service token

Service token хранится **в памяти процесса** (in-memory cache) вместе со временем истечения (expires_at).

Сервис A после получения токена сохраняет у себя:

* cachedToken = access_token
* expiresAt = now + expires_in - safetyWindow

, где safetyWindow (например 30–60 секунд) нужен, чтобы не попасть в ситуацию “токен истёк прямо во время запроса”.

А при следующих вызовах в сервис B: если now < expiresAt → берёт токен из памяти и не ходит в AuthService, иначе → заново запрашивает новый service token.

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

Базовая настройка (JWT Bearer) в каждом core сервисе:

### 1) Добавить аутентификацию и авторизацию

builder.Services.AddAuthentication("Bearer")

    .AddJwtBearer("Bearer", options =>

    {

        options.Authority = "http://auth-service:8080"; // потом надо заменить на url API Gateway/AuthService



        options.TokenValidationParameters = new()

        {

            ValidateIssuer = true,

            ValidIssuer = "AuthService",



            ValidateAudience = false, // или true, если добавим валидацию с aud

            ValidateLifetime = true

        };

    });



builder.Services.AddAuthorization();

И обязательно:

app.UseAuthentication();

app.UseAuthorization();

### 2) Закрывать контроллеры, либо только методы атрибутами

•	Можно закрыть полностью:

[Authorize]

[ApiController]

[Route("api/v1/orders")]

public class OrdersController : ControllerBase { ... }

•	Можно закрыть по ролям:

[Authorize(Roles = "Admin")]

•	А можно закрыть по policy:

[Authorize(Policy = "Orders.Read")]

### 2) Проверка подписи через JWKS (без “Authority”)

Забирать JWKS по URL:

•	AuthService JWKS: http://auth-service:8080/.well-known/jwks.json

Дальше реализовать IssuerSigningKeyResolver с кешем.

### 3) Как закрывать “важные” endpoint’ы

•	Все write операции (POST/PUT/PATCH/DELETE) закрывать минимум [Authorize].

•	Админские операции закрывать по ролям:

	[Authorize(Roles="Admin")]

•	Операци сервис-сервис закрывать по Policy :

В JWT service token есть поле typ=service. 

Значит можно проверять:

builder.Services.AddAuthorization(o =>

{

    o.AddPolicy("ServiceOnly", p =>

        p.RequireClaim("typ", "service"));

});

И закрывать:

[Authorize(Policy = "ServiceOnly")]


