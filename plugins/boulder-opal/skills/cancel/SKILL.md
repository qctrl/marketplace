---
name: cancel
description: Cancel a Boulder Opal job that is queued or running. The job stops and returns no result, and this cannot be undone.
argument-hint: "<job_id>"
disable-model-invocation: true
---

# Cancel a Boulder Opal job

The user's arguments are the job ID. If none was given, ask for it; do not pick a job yourself.

1. Call `qctrl_get_job` with the job ID and `product` `boulder-opal`. If the job has already finished (`SUCCESS`, `FAILURE` or `REVOKED`), say so and stop: there is nothing to cancel.

2. Tell the user which job will stop: its ID, workflow, status and created time. Say that the job returns no result and that this cannot be undone. Ask the user to confirm and wait for a clear yes. Do not rely on the tool permission prompt: in some permission modes it does not appear.

3. Call `qctrl_boulder_opal_cancel_job` with the job ID. Report the new status, which is `REVOKED` when the cancel worked.

Cancel one job per yes. Fire Opal jobs cannot be cancelled here.
