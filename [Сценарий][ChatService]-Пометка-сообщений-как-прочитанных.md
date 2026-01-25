
## Актор

Buyer / Seller

## Основной сценарий

1. Пользователь открывает чат

1. Frontend отправляет:

       POST /conversations/{id}/read


3. Backend:

* обновляет MessageRead / LastReadAt
* сбрасывает unread counter в Redis

4. Backend уведомляет второго участника (опционально)