# OAuth: callback и upsert внешнего логина

```csharp
app.MapGet("/api/auth/{provider}/callback", async (
    string provider,
    string code,
    string state,
    IHttpContextAccessor contextAccessor,
    IAuthService authService,
    CancellationToken ct) =>
{
    var expectedState = contextAccessor.HttpContext!.Request.Cookies["oauth_state"];
    if (!string.Equals(expectedState, state, StringComparison.Ordinal))
    {
        return Results.BadRequest("Invalid OAuth state.");
    }

    var token = await authService.ExchangeCodeAsync(provider, code, ct);
    var profile = await authService.GetProfileAsync(provider, token.AccessToken, ct);
    var jwt = await authService.UpsertExternalLoginAndIssueJwtAsync(provider, profile, ct);

    return Results.Ok(new { accessToken = jwt });
})
.WithTags("Auth")
.WithOpenApi();
```
