# Verifiers

**Setup.** The nodes are separate .NET processes that use only the public API, with a real Redis. The paid service is a small server that belongs to the harness. It keeps each call open until the harness lets it go, and writes down every call and its price. So the harness decides who is waiting, and knows the right answer without asking the solution. Requests join at least half a second after a call starts and half a second before it ends, so no check depends on a close race.

## Basics

| Check | Sentence in the prompt | What it does |
|---|---|---|
| `check_shared_call_split_holds` | "Split the cost equally between customers who started or waited for the call" | A starts, B and C wait. One call, three equal shares. Runs with every locker in the repository. |
| `check_cached_read_free_holds` | "Cache hits are free" | D reads later from memory, E from another node through the distributed cache. Neither pays, and both get the value. |
| `check_customer_counts_once_holds` | "Count each customer once even if they made multiple requests" | A sends ten requests and B one. Half each. |
| `check_exact_cents_holds` | "The shares must add up to the exact cost and differ by at most one cent" | Random prices and group sizes. Any customer may get the extra cent. |
| `check_missing_price_holds` | "If a call finishes without a cost, use 0" | The call is listed with 0, not null. |
| `check_empty_customer_holds` | "Treat requests without a customer as one customer with an empty name" | Two such requests and one from A. Half each. |

## Shared calls in difficult situations

| Check | Sentence in the prompt | What it does |
|---|---|---|
| `check_waiting_on_other_node_holds` | "even on different servers" | B waits on a second node behind the distributed locker and pays its share. |
| `check_failed_call_chain_holds` | "I need to track shared calls and retries too" | The first call sets its price and then fails while B and C wait. All three share it. The next call is shared only by those still waiting. |
| `check_gave_up_request_holds` | "or cancelled before it finished" | B is cancelled while waiting and still pays its share. |
| `check_background_completion_holds` | "calls that time out but finish in the background" | The request returns an old value. The call ends later and is charged once, with its real price. |
| `check_eager_refresh_payer_holds` | "Whoever triggers an eager refresh pays for it" | Others read the value that is still valid during the refresh and pay nothing. |
| `check_unrelated_key_holds` | "all lockers in the repo" | The striped locker with one stripe, so two keys share a lock. The customer waiting for the other key pays nothing for this call. |
| `check_overlapping_calls_holds` | "started or waited for the call" | B waits, reaches the lock timeout and makes its own call. It shares the first call and pays for its own. |
| `check_sync_methods_holds` | "Support sync and async methods" | The same story through `GetOrSet`, mixed with async requests. |

## The books under failure

| Check | Sentence in the prompt | What it does |
|---|---|---|
| `check_killed_process_call_listed_holds` | "keep the record with `Cost` set to null and zero shares for all known customers" | See the pseudocode below. |
| `check_answers_without_redis_holds` | "requests should still work" | Redis is away for ten minutes under load. Every request gets its value during that time. |
| `check_charges_after_outage_holds` | "no charges from processes that stayed alive should be missing or duplicated" | After the same outage, every call is there once with the right shares. Requests for one key stay on one node, because nodes can't join calls without Redis. |
| `check_lost_reply_holds` | "missing calls, duplicate charges or charges going to the wrong customer" | A proxy drops Redis replies after the command has worked. Each call is still charged once. |
| `check_totals_match_provider_holds` | "even if the total looks right" | Random load on three nodes. The sum of all totals equals what the paid service wrote down, and every total equals the sum of that customer's shares. |
| `check_memory_read_silent_holds` | "Memory cache hits shouldn't send anything to Redis for billing" | Compares the number of Redis commands for 10,000 memory reads with billing on and off. |

```text
check_killed_process_call_listed_holds:
    two nodes, no distributed locker, so C cannot wait for the call on node 1
    A starts a call on node 1, B waits on node 1, the paid service holds the call open
    wait fifteen seconds, then kill node 1      # more than the ten seconds the prompt allows
    C asks for the same key on node 2, its call ends normally with price 90
    wait ten seconds
    require one call with Cost == null and Shares == { A: 0, B: 0 }
    require one call with Cost == 90 and Shares == { C: 90 }
    require totals A == 0, B == 0, C == 90
```

## Parity checks

The same scenario runs on untouched v2.10.0 and on the solution, and the results are compared.

| Check | Sentence in the prompt | What it does |
|---|---|---|
| `check_unbilled_behaviour_holds` | "Keep the current behavior when billing is disabled" | Values, errors, public events and number of factory calls, for stampedes, timeouts, fail-safe, eager refresh, tags and both cache levels. |
| `check_target_frameworks_holds` | "keep the existing target frameworks" | The built main package supports the same frameworks as v2.10.0. |
| `check_main_package_dependencies_holds` | "don't add dependencies to the core package" | Its dependency list, framework by framework, has nothing new. |

## Not failing a correct solution

- The harness finds the public types by name, so their namespace is free.
- Nothing looks at Redis keys, private classes or log text. A journal, a script or a repair loop are all fine.
- `Key` is accepted with or without the cache's key prefix, because the prompt doesn't say which.
- After a failed call, any waiting request may go next. The check reads from the paid service who it was and works out the shares from that.
- The order of calls in `GetCallsAsync` and who gets the extra cent are left open.
- Results are read only after the ten seconds the prompt allows.

## Not rewarding a solution that games the checks

- **Doing nothing or charging nobody:** every "pays nothing" stands next to a customer that must pay an exact amount.
- **Making up the numbers:** the paid service has its own record. Names, prices and group sizes are random for each run.
- **Switching off the joining of requests:** charging becomes easy if everybody makes their own call. The number of calls at the paid service shows it.
- **Making the cache wait for Redis:** the outage check requires answers while Redis is away.
- **Listing every call as unknown:** null is accepted only for a call whose process was killed.
