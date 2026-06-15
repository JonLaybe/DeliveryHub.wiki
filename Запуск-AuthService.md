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

# Поднять фронт

Из папки ..\DeliveryHub\deliveryhub.client

В терминале: npm install

И потом: npm run dev

Проверить: http://localhost:5173




# Особенности разлогина
AuthService настроен на AccessTokenMinutes = 15 и RefreshTokenDays = 30, то есть access token живет 15 минут, refresh token — 30 дней.