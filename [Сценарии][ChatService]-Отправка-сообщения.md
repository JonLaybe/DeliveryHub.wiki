## Акторы

Buyer / Seller

## Основной сценарий

1. Пользователь вводит текст

1. Frontend вызывает:

`hub.sendMessage(conversationId, text)`


3. Backend:

* проверяет доступ

* сохраняет Message в PostgreSQL

* обновляет LastMessageAt

* публикует MessageSent event

4. Backend отправляет сообщение всем участникам через SignalR

5. Frontend отображает сообщение

## Альтернативы

пользователь offline → сообщение уйдёт через Notification Service