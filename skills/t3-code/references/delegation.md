# Delegate a worker

Pick the mechanism in [SKILL.md](../SKILL.md) "Choose what continues" (and [phases.md](phases.md) for multi-phase runs); this file sets each worker's tier, effort and capacity, and how to accept its work.

## Tier and effort

- **Tier floor:** choose the lowest sufficient tier from comparable accepted work and what verification catches. C for mechanical extraction with an exact oracle, B for bounded fixes or exploration, A for ambiguous engineering, domain reasoning or review, S for frontier problems. Start stronger when subtle errors propagate or a second attempt repeats expensive work. Ask before S and offer A only if viable.
- **Effort ladder:** start medium, low for simple checked work, high for deep dependencies or difficult self-checks. On failure improve the check, then raise effort, then move up a tier at lower effort. Seek S approval before exceeding A/high. Retest effort when the model changes.
- **Eligibility:** honor user and project choices, approval, clearance and funding. Availability in `orchestrator_capabilities` proves neither competence nor funding. Stop and disclose if none qualify.

## Shared-pool limits

When several subscriptions qualify, read their limits once per batch before dispatch unless a fresh observation for this account and window is supplied. Check `t3 usage limits` (cached server-side balances; never consumes resets) or another registered limits operation first; a T3 Usage screen or model catalog supplies no agent-readable balance. Never inspect credentials or private histories, start inference to probe limits, redeem credits or enable overages.

- `agy usage --json` reports remaining percentages by model group and window. It needs the CLI's own sign-in (`Please sign in` otherwise); T3's Antigravity login does not count. The same Google login on another machine can appear twice.
- `muse usage --json` reports the subscription allowance. `"reason":"api_key"` means it cannot read the allowance for an API-key sign-in, which a subscription may still back, so the pool is unknown.
- ChatGPT: [Codex App Server](https://learn.chatgpt.com/docs/app-server) `account/rateLimits/read` gives used percentages and resets per limit:

```sh
{
  printf '%s\n' '{"method":"initialize","id":1,"params":{"clientInfo":{"name":"quota_check","version":"1"}}}' \
    '{"method":"initialized","params":{}}' '{"method":"account/rateLimits/read","id":2}'
  sleep 3
} | timeout 6 codex app-server 2>/dev/null | jq -ce 'select(.id==2) | .result.rateLimitsByLimitId | map_values({primary,secondary})'
```

Count a shared pool once across models and machines. Compare ability to finish, competing demand through acceptance and time to reset, never raw percentages across pools. Missing, stale or conflicting data stays unknown and grants no preference or spending permission.

## Brief and accept

Give the goal, inputs, constraints, writable vs. read-only paths (stop and report if a shared contract must change), artifact, acceptance check and checking budget (which checks to run, and how often). Cap concurrent writers to review capacity (typically 2–3) and serialize shared commits.

For coordinated grouped threads (`notifyOnCompletion: true`), ask for changed files, behavior changed, revision, check results on that commit, open questions and any checks commit. Accept evidence that names the revision and its check results; read a checks commit's full diff for new exclusions, and rerun checks only when evidence is missing, stale or contradictory. For autonomous threads, confirm scope, shared artifacts and ownership without report-back loops. A branch's passing checks go stale once another change lands: rerun combined-tree checks before advancing the target branch.

## Review independence

Send the reviewer the goal, artifact and checks, never the author's transcript or verdict. A full review prefers a fresh A or approved S from another authorized family; a lite review needs only a fresh reviewer. When the user requires independence, exclude every builder family including fallbacks, and stop if none qualify. When optional, disclose a fresh same-family fallback. If delegation is unavailable, run local checks and disclose unmet requirements.
