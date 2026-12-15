---
name: result
description: Check the status of a Boulder Opal job and fetch and summarize its result once finished. Use when the user gives a Boulder Opal job ID or asks whether a submitted Boulder Opal calculation is done.
argument-hint: "<job_id> [output nodes]"
---

# Fetch a Boulder Opal result

The user's arguments are the job ID, then optional output node names. If no job ID was given, call `qctrl_list_jobs` with `product` `boulder-opal` and `limit` 5, use the most recent job, and say which one you picked.

1. Call `qctrl_get_job` with the job ID and `product` `boulder-opal`.

   - **Still queued or running**: give the status, and say the user can run `/boulder-opal:result <job_id>` again later. For a job that stays `PENDING`, `/boulder-opal:status` shows whether a machine is online. Check a few more times only if the user asks you to keep waiting.
   - **FAILURE or REVOKED**: show the errors. A shape or operator error means the graph was wrong. If no error text comes back, say so and do not guess the cause; the user can read the error in their own Python with `boulderopal.cloud.get_job`.
   - **SUCCESS**: go on.

2. Call `qctrl_boulder_opal_get_results` with the job ID, and `node_names` when the user named outputs. Summarize by job type:

   - Simulation: each output's shape and values. Small arrays come in full; for a large one give the shape and statistics, and read the part the user cares about with `index`, for example the final time step.
   - Optimization: the final cost first, then the optimized outputs, then the cost history when the result has one.
   - Closed-loop step: the test points as a table, and that the next step takes this job ID as `previous_job_id`.
   - Filter function: frequencies, inverse powers and, when present, uncertainties.

   If the result lists more outputs than it returned, name them and offer to read them.

3. **Full result.** The tool returns summaries, not every value of a large array. When the user wants all the data or a file, they read the job in their own Python with `boulderopal.cloud.get_job(job_id).get_result()`. Ion chain property and noise reconstruction jobs are read that way too.
