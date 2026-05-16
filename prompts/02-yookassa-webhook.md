# Промпт: ЮKassa и webhook


Ты senior .NET backend разработчик.
Нужно реализовать интеграцию оплаты через ЮKassa в ASP.NET Core 8.
Сделай:
1) клиент для создания платежа;
2) endpoint /api/webhooks/yookassa;
3) идемпотентность webhook через таблицу payment_events (уникальный event_id);
4) транзакционное обновление payment/status/order;
5) retry policy (Polly) и structured logging.
6) используй SDK https://github.com/morpher-ru/Yandex.Checkout.V3
Добавь миграции PostgreSQL и примеры запросов в Swagger.
Покажи edge-cases: duplicate webhook, out-of-order events, temporary network failure.
Пример работы с SDK

csharp```
using System.Threading.Tasks;
using Microsoft.ApplicationInsights.AspNetCore.Extensions;
using Microsoft.AspNetCore.Mvc;
using Yandex.Checkout.V3.Demo.Pages.BaseModels;

namespace Yandex.Checkout.V3.Demo.Pages
{
    public class AsyncModel : NewPaymentModel
    {
        public async Task<IActionResult> OnPostAsync()
        {
            var client = new Client(ShopId, SecretKey).MakeAsync();
            var id = PaymentStorage.GetNextId();

            var url = Request.GetUri();
            var redirect = $"{url.Scheme}://{url.Authority}/ConfirmAsync?id={id}";

            var data = await client.CreatePaymentAsync(
                new NewPayment
                {
                    Amount = new Amount
                    {
                        Value = Amount,
                    },
                    Confirmation = new Confirmation
                    {
                        Type = ConfirmationType.Redirect,
                        ReturnUrl = redirect
                    },
                    Description = "Order"
                });

            PaymentStorage.Payments[id] = new QueryData {AsyncClient = client, Payment = data};

            return Redirect(data.Confirmation.ConfirmationUrl);
        }
    }
}
```
