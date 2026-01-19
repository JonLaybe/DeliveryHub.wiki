Actor: Пользователь

Goal: Завершить сессию (отозвать refresh token - чтобы нельзя было получить новые access tokens, которые вообще нельзя отменить, они живут до exp)

Preconditions: refresh token есть у Web клиента

Main flow

1.	Web вызывает POST /connect/revoke и передаёт refresh token
2.	Auth помечает refresh revoked (в БД oidc_tokens.status = 'revoked' и revoked_at = now())
3.	Web удаляет локальные токены (access, refresh, чистит состояние пользователя (user profile, корзину в памяти и т.п.))

Alternative flows

refresh не найден → ответ сервера 200 OK (даже если токен уже не существует или отозван, чтобы не ломать UX)
