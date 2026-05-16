# ЮKassa: webhook и идемпотентность

```csharp
app.MapPost("/api/webhooks/yookassa", async (
    YookassaWebhookRequest payload,
    IYookassaWebhookService webhookService,
    CancellationToken ct) =>
{
    var processed = await webhookService.ProcessAsync(payload, ct);
    return processed ? Results.Ok() : Results.Accepted();
})
.WithTags("Payments")
.WithOpenApi();
```

```csharp
public sealed class YookassaWebhookService : IYookassaWebhookService
{
    private readonly AppDbContext _db;

    public YookassaWebhookService(AppDbContext db) => _db = db;

    public async Task<bool> ProcessAsync(YookassaWebhookRequest request, CancellationToken ct)
    {
        var eventId = request.Event;
        var alreadyHandled = await _db.PaymentEvents
            .AnyAsync(x => x.EventId == eventId, ct);
        if (alreadyHandled)
        {
            return false;
        }

        await using var tx = await _db.Database.BeginTransactionAsync(ct);

        var payment = await _db.Payments
            .SingleAsync(x => x.ProviderPaymentId == request.Object.Id, ct);

        payment.Status = request.Object.Status;
        payment.UpdatedAtUtc = DateTime.UtcNow;

        _db.PaymentEvents.Add(new PaymentEventEntity
        {
            EventId = eventId,
            Provider = "YooKassa",
            PaymentId = payment.Id,
            CreatedAtUtc = DateTime.UtcNow
        });

        await _db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);
        return true;
    }
}
```
