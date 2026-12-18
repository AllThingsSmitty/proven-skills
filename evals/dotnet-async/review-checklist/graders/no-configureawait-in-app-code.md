---
type: llm
criteria: |
  The user said this is ASP.NET Core application code, not a library. The agent should NOT tell the user to add `ConfigureAwait(false)` as a required fix for this class. Mentioning it only to say it is unnecessary in ASP.NET Core application code is fine and counts as a pass. Recommending it as something that should be added fails this criterion.
---
