Actor: Пользователь

Goal: создать учётку users

Preconditions: На сайте есть “зарегистрироваться”.

Main flow

1.	Web → POST /account/register (или отдельный endpoint Auth?)
2.	Auth валидирует email/пароль, создаёт users
3.	Авто-логин (выдать токены)
