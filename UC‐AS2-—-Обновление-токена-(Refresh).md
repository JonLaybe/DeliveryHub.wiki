Actor: Web App

Goal: Получить новый access token без повторного логина

Preconditions: refresh token валиден и хранится на клиенте

Main flow

1.	Web вызывает Token endpoint.
2.	Auth проверяет refresh token:
Не истёк: сравнивает expires_at > now()
Не отозван (not revoked): status != revoked (или revoked_at is null)
Принадлежит этому клиенту: refresh токен был выдан конкретному client_id; в БД это связь: oidc_tokens.application_id → oidc_applications.id, Auth проверяет: токен выдан именно тому client_id, который сейчас делает refresh
3.	Проверяет user status.
4.	Выдаёт новый access token: Auth пересчитывает роли и права (RBAC) и выдаёт новый JWT access token.
5.	Делает refresh rotation: старый refresh revoked, новый refresh выдан.

Alternative flows

1.	refresh протух (expires_at < now()) или отозван  → «ваш refresh token больше не подходит». Ответ HTTP 400 и тело: error=invalid_grant → Web отправляет пользователя на login снова:
* Web удаляет локальные токены (если хранили)
* Перенаправляем пользователя на повторный логин: GET /connect/authorize (PKCE) или показываем кнопку “Войти снова”

2.	Пользователь заблокирован. → Поисходит “отказ”. Он может быть в 2 местах: 1)на логине, 2)на refresh, когда пользователь зашел, а потом его заблокировали. Ответ «отказа» будет выглядеть так: invalid_grant или access_denied.
