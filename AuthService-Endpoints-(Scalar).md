Можно открыть Scalar UI:  http://localhost:7119/scalar

## Создание пользователя
POST /api/v1/auth/register

## Получение access/refresh token
POST /api/v1/auth/login

## Перевыпуск access token
POST /api/v1/auth/refresh

POST /api/v1/auth/logout
отзыв refresh token

## Получение профиля текущего пользователя
GET /api/v1/profile/me

## Редактирование профиля
PUT/PATCH /api/v1/profile/me

## Service-to-service token
POST /api/v1/auth/service-token

## Публичные ключи для проверки JWT
GET /.well-known/jwks.json

## Админские операции с пользователями и ролями
/admin/users, /admin/users/{id}/roles

## Документация и тестирование API
GET /scalar, /openapi/v1.json

