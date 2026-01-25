## Актор

Buyer

## Предусловия

* Buyer авторизован

* Товар существует

* Seller активен

## Основной сценарий

1. Buyer нажимает «Задать вопрос продавцу»

2. Frontend вызывает:

`hub.joinConversation(conversationId)`


3. Backend:

* проверяет JWT

* проверяет, что Buyer ≠ Seller

* создаёт Conversation

4. Backend возвращает conversationId

5. Frontend открывает чат

## Постусловие

* Создан новый диалог со статусом Open