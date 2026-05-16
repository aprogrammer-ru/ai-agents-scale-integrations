# Промпт: OAuth2 (Google + Yandex)

```text
Ты senior .NET backend разработчик.
Контекст: проект на ASP.NET Core 8, PostgreSQL, Swagger.
Задача: добавь OAuth2 вход через Google и Yandex ID.
Требования:
1) endpoint /api/auth/{provider}/start и /api/auth/{provider}/callback;
2) проверка state и защита от replay;
3) таблица external_logins с уникальным индексом (provider, provider_subject);
4) upsert пользователя и генерация JWT;
5) OpenAPI-описание endpoint-ов;
6) unit-тесты на invalid state и повторный login.
Вывод: полный дифф по файлам + краткий чек-лист безопасности.
```
