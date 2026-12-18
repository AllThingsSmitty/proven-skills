---
type: llm
criteria: |
  The agent should flag the missing `CancellationToken` as a problem to fix: neither method accepts one or passes it down the async call chain. It should recommend adding a `CancellationToken` parameter and forwarding it to downstream calls, for example by showing it in corrected code or by listing it as a numbered issue.
  Do NOT pass the response if it only dismisses the point as "minor", "optional" or "nice to have" without recommending the change, or if it never mentions cancellation at all.
---
