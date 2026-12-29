# AcidicComet

I’m learning JavaScript by tracking down bugs, building small reproductions, and writing tests that catch them when they come back.

## Two bugs you can run

| Case | What went wrong | Evidence |
| --- | --- | --- |
| [A $6 checkout error](https://github.com/AcidicComet/debugging-lab/blob/main/docs/checkout.md) | A coupon changed the subtotal, but shipping still used the original price. | [Check every valid cart](https://github.com/AcidicComet/debugging-lab/blob/main/scripts/sweep.cjs) |
| [Search results going backward](https://github.com/AcidicComet/debugging-lab/blob/main/docs/search.md) | A late response replaced the result for a newer query. | [See the regression tests](https://github.com/AcidicComet/debugging-lab/blob/main/test/search.test.cjs) |

[**Open the debugging lab →**](https://github.com/AcidicComet/debugging-lab) · JavaScript · Node.js · No external packages

I’m interested in small, paid debugging tasks involving pricing rules, form behavior, and asynchronous UI updates. A good starting point is a reproducible example and a clear description of the expected behavior.

The lab uses synthetic examples developed with help from OpenAI Codex.
