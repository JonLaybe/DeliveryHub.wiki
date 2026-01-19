Actor: Пользователь (через Web в браузере)

Goal: Пользователь входит в систему и получает токены

Preconditions:
* 	Web client зарегистрирован в AuthService как доверенное веб-приложение, то есть [client_type =] public в  таблице oidc_applications.
* 	Возврат после логина возможен только на заранее разрешённые адреса сайта, запросы приходят с допустимого домена.
* 	Пользователь — реальный, не заблокированный и не удалённый.

Trigger: пользователь нажимает “Войти”

Main flow

 1.	Web редиректит на GET /connect/authorize (это стандартный OAuth/OIDC endpoint для старта логина) (PKCE + state).
 2.	Auth Service проверяет, что запрос на логин разрешён и безопасен (валидирует client,redirect_uri,scope,PKCE).
 3.	Пользователь вводит email + password (в базе он не хранится, хранится только хэш пароля).
 4.	Auth идёт в таблицу users и проверяет, можно ли этому человеку входить (status учетки, мб сделаю lockout- автоматическая временная блокировка из-за перебора пароля , сравнение введённого пароля с password_hash (хэш в БД)).
 5.	Если логин успешен, Auth не отдаёт токены сразу, а отдаёт authorization code (Auth возвращает redirect на redirect_uri (страница callback) с code). Пр.: https://deliveryhub.ru/auth/callback?code=XYZ&state=ABC
 6.	Сайт (из браузера) отправляет запрос в Auth Service: “Обменяй этот code на токены”. То есть Web делает POST /connect/token(endpoint, который выдаёт токены) . Способ получения токенов grant=authorization_code (код есть, обменяй его). “Ключ” PKCE code_verifier сравнивается с code_challenge из шага 1).
 7.	Auth возвращает JSON с токенами. То есть Auth выдаёт access_token, id_token (токен “для клиента”, который подтверждает личность пользователя (OIDC)) и refresh_token.
 8.	Web сохраняет токены.

Alternative flows

* 	неверный пароль → failed_login_count++, lockout при превышении лимита
* 	если status в таблице users locked/deleted → отказ
* 	неверный redirect_uri → invalid_request (В oidc_applications.redirect_uris лежит список разрешённых redirect-адресов для конкретного client_id)
* 	PKCE неверен (тот, кто начал логин, и тот, кто меняет code на токены, — это НЕ одно и то же приложение) → invalid_grant

Postconditions

* 	Пользователь аутентифицирован
* 	Токены выданы
