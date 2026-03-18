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

# 4. Как core микросервисы получают токены (service-to-service)

Core сервис получает service token у AuthService:

POST /api/v1/auth/service-token

### Request

{

  "clientId": "orders-service",

  "clientSecret": "supersecret",

  "scope": "orders"

}

### Response

{

  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",

  "token_type": "Bearer",

  "expires_in": 900

}

### Как микросервис использует токен при вызове другого микросервиса:

	Authorization: Bearer <service_access_token>

Где хранить clientSecret :  либо в переменных окружения , либо в  secret storage 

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


