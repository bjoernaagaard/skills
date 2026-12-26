# Technology adoption grade

When evaluating a new technology, library, or major version against an existing repository, verify its current stable release and official docs live, then grade the option. Defer building a proof of concept to authorized implementation. Grade it on six axes:

| Axis | What to evaluate |
| --- | --- |
| API surface | Nuance or ambiguity in the API (fewer choices and clearer defaults score higher for agents). |
| Type safety | How well static types catch misuse at compile time. |
| Verifiability | How easily real behavior can be proven end to end without mocks. |
| Complexity | How much cognitive and cyclomatic complexity it adds or removes. |
| Documentation | How clear, accurate, and up to date the official docs are. |
| Deployment impact | Build, runtime, infrastructure, or operational changes required. |

Open the recommendation with BLUF (`adopt`, `defer`, or `reject`) and the decisive tradeoff.
