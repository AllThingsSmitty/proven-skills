---
name: "dotnet-async: catches the full set of async review issues"
tags: ["dotnet-async", "review"]
runs: 3
max_turns: 6
---

This class is part of our ASP.NET Core 8 web app (application code, not a shared library). Can you review it for async problems?

```csharp
public class OrderService
{
    private readonly IOrderRepository _repo;
    private readonly IPriceCache _cache; // GetPriceAsync returns ValueTask<decimal>

    public OrderService(IOrderRepository repo, IPriceCache cache)
    {
        _repo = repo;
        _cache = cache;
    }

    public async void RefreshOrders(string customerId)
    {
        var ids = _repo.GetOrderIdsAsync(customerId).Result;
        foreach (var id in ids)
        {
            var order = await _repo.GetOrderAsync(id);
            Process(order);
        }
    }

    public async Task<decimal> GetTotalAsync(string sku)
    {
        var price = _cache.GetPriceAsync(sku);
        if (await price > 0)
            return await price * 1.2m;
        return 0;
    }
}
```
