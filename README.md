# Fair share cache billing

A long-horizon engineering task in C#: find out which customer pays for a call when several customers were waiting for the same one.

A cache such as [FusionCache](https://github.com/ZiggyCreatures/FusionCache) joins equal requests, so ten customers can cause a single paid call. The cache saves money, but it doesn't remember who was waiting. The task is to build the billing into the library and to keep it right through failures, background work and killed processes.

- [PROMPT.md](PROMPT.md): the request, as the engineer or model receives it
- [VERIFIERS.md](VERIFIERS.md): how the result is checked

**Starting point:** FusionCache [v2.10.0](https://github.com/ZiggyCreatures/FusionCache/tree/a93a9ba35f98e28ef57303e9f0bf3c8a8fc7fb79) (MIT). This repository contains none of its code.

**Status:** this is a design. There is no solution or runnable harness yet.
