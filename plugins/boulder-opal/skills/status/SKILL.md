---
name: status
description: Show an organization's Boulder Opal compute status, meaning the compute time left in its plan, the cloud machines online or starting, and the jobs queued and running. Use when the user asks how much Boulder Opal compute time is left or why a job is still pending.
argument-hint: "[organization]"
---

# Boulder Opal compute status

The user's arguments are an optional organization slug.

Call `qctrl_boulder_opal_get_compute_status`, with `organization` when given. It uses no compute time and starts no job.

Report, in a few lines:

- the compute time left in the plan, or that it is not available
- machines online and starting
- jobs queued and running. When `counts_are_capped` is true, say "99 or more". When a count is missing, say the queue could not be read; do not show it as zero.

Then pass on what `next_step` says. A machine starts by itself shortly after a job is queued and takes a few minutes, so a `PENDING` job with no machine online is normal.

If the call fails because the user is not signed in, tell them to run `/mcp` and sign in to `plugin:boulder-opal:qctrl`.
