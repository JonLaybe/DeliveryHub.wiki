	Access token (JWT) — короткоживущий токен (5 минут) для вызова API.
	Refresh token — длинноживущий токен ( 30 дней) для получения нового access token.
	JWKS — публичные ключи AuthService для проверки подписи JWT (они сами тоже в формате JSON).
	User token — JWT с typ=user, содержит роли (role) и scope.
	Service token — JWT с typ=service, sub=clientId, scope.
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



