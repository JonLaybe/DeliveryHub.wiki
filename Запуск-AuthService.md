# Поднять весь бекенд

Микросервис AuthService запускается совместно с остальными микросервисами в Docker:

Из папки ..\DeliveryHub\Infrastructure\Docker\docker-compose.yml

запустить:
docker compose up --build

Проверить, что контейнеры поднялись: docker ps

Проверить логи всех микросервисов: docker compose logs -f

Только логи AuthService: docker compose logs -f auth-service

## Проверка, что AuthService поднялся и доступен
http://localhost:7119/scalar

и:

http://localhost:7119/openapi/v1.json

Еще можно проверить JWKS:

http://localhost:7119/.well-known/jwks.json

## Проверка логина

В терминале PowerShell проверяем, что логин сидированного пользователя проходит, выдается аксесс токен:

$login = Invoke-RestMethod `
  -Method Post `
  -Uri "http://localhost:7119/api/v1/auth/login" `
  -ContentType "application/json" `
  -Body '{"email":"seller.electronics@deliveryhub.local","password":"Seller123!"}'

$login

Сохранить токен:  $token = $login.access_token

И проверить профиль:

Invoke-RestMethod `
  -Method Get `
  -Uri "http://localhost:7119/api/v1/profile/me" `
  -Headers @{ Authorization = "Bearer $token" }

Если это работает, значит AuthService и профиль работают, а дальше уже проверяем фронт.

### Сидированные пользователи для проверок

* seller.electronics@deliveryhub.local
* seller.clothes@deliveryhub.local
* seller.food@deliveryhub.local
* seller.books@deliveryhub.local

Пароль у всех:

Seller123!

ID:

seller.electronics@deliveryhub.local
10000000-0000-0000-0000-000000000001

seller.clothes@deliveryhub.local
10000000-0000-0000-0000-000000000002

seller.food@deliveryhub.local
10000000-0000-0000-0000-000000000003

seller.books@deliveryhub.local
10000000-0000-0000-0000-000000000004

У всех роль: Seller

Единственный сидированный пользователь админ: 
admin@deliveryhub.local / Admin123!

# Поднять фронт

Из папки ..\DeliveryHub\deliveryhub.client

В терминале: npm install

И потом: npm run dev

Проверить: http://localhost:5173




# Особенности разлогина
AuthService настроен на AccessTokenMinutes = 15 и RefreshTokenDays = 30, то есть access token живет 15 минут, refresh token — 30 дней.