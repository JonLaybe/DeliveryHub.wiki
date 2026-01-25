## Акторы

Buyer / Seller

## Основной сценарий

1. Frontend открывает чат

1. Устанавливается SignalR соединение

1. Client вызывает:

`hub.joinConversation(conversationId)`


4. Backend:

* валидирует доступ

* добавляет в группу SignalR

5. Пользователь помечен как online