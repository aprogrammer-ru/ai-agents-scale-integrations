# OAuth: endpoint старта авторизации

```csharp
app.MapGet("/api/auth/{provider}/start", (
    string provider,
    IHttpContextAccessor contextAccessor) =>
{
    var state = Convert.ToBase64String(Guid.NewGuid().ToByteArray());
    contextAccessor.HttpContext!.Response.Cookies.Append("oauth_state", state);

    var redirect = provider.ToLowerInvariant() switch
    {
        "google" => $"https://accounts.google.com/o/oauth2/v2/auth?response_type=code&client_id=...&scope=openid%20email%20profile&state={state}",
        "yandex" => $"https://oauth.yandex.ru/authorize?response_type=code&client_id=...&state={state}",
        _ => throw new BadHttpRequestException("Unknown provider")
    };

    return Results.Redirect(redirect);
})
.WithTags("Auth")
.WithOpenApi();
```
