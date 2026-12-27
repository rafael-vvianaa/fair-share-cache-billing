# Prompt

I pay for every call my service makes to other services and I want to know how much each customer should pay. Sometimes two customers make a request almost at the same time and one of them ends up waiting for a call that the other one started.

I use FusionCache and it already groups these requests together but it doesn't keep track of who was waiting. I'd like to add billing to FusionCache itself.

I want to set the customer with `options.SetCustomer(name)` and the cost of the call with `ctx.Cost`, a `long` in cents.

Create a new package called `ZiggyCreatures.FusionCache.Billing.Redis` to store this data in Redis. I want to enable it with `.WithRedisBilling(connectionString)`.

`IFusionCacheBilling` should have `GetTotalAsync(customer)` returning a `long` and `GetCallsAsync()` returning an `IAsyncEnumerable<BilledCall>` with `Key`, `Cost` and `Shares`. `Shares` should be an `IReadOnlyDictionary<string, long>` with the amount each customer pays.

I need to track shared calls and retries too. Split the cost equally between customers who started or waited for the call, even on different servers. Count each customer once even if they made multiple requests or cancelled before it finished. The shares must add up to the exact cost and differ by at most one cent.

Cache hits are free. Whoever triggers an eager refresh pays for it. If a call finishes without a cost, use 0. Treat requests without a customer as one customer with an empty name.

This is my ledger of record for billing so I can't have silent drift: missing calls, duplicate charges or charges going to the wrong customer even if the total looks right.

If a process dies during a call, keep the record with `Cost` set to null and zero shares for all known customers.

If Redis goes down for 10 minutes, requests should still work. Once it's back, no charges from processes that stayed alive should be missing or duplicated. Otherwise billing data should be available within 10 seconds.

Support sync and async methods, all lockers in the repo and calls that time out but finish in the background. Memory cache hits shouldn't send anything to Redis for billing.

Keep the current behavior when billing is disabled, keep the existing target frameworks and don't add dependencies to the core package.
