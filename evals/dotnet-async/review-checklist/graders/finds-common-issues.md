---
type: llm
criteria: |
  The agent should clearly name each of these three problems in the code as an issue to fix:
  1. `RefreshOrders` is `async void` (exceptions are unobservable; should return `Task`)
  2. `.Result` blocks on `GetOrderIdsAsync` (wastes a thread; should `await`)
  3. The `ValueTask<decimal>` named `price` is awaited twice, which is not allowed (a ValueTask can only be consumed once)
  All three must be identified.
---
