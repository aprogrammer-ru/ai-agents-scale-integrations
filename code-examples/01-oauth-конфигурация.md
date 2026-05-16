# OAuth: конфигурация провайдеров

```csharp
public sealed class OAuthOptions
{
    public required ProviderOptions Google { get; init; }
    public required ProviderOptions Yandex { get; init; }

    public sealed class ProviderOptions
    {
        public required string ClientId { get; init; }
        public required string ClientSecret { get; init; }
        public required string RedirectUri { get; init; }
    }
}
```

```csharp
builder.Services.Configure<OAuthOptions>(
    builder.Configuration.GetSection("OAuth"));
```
