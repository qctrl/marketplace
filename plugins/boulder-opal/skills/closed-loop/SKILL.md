---
name: closed-loop
description: Tune control parameters on real hardware with Boulder Opal closed-loop optimization, one step at a time. The user measures a cost at each test point, and Boulder Opal proposes the next test points. Use when there is no model of the system.
argument-hint: "<parameters and their bounds> [cmaes|gaussian_process|neural_network|simulated_annealing]"
disable-model-invocation: true
---

# Closed-loop optimization with Boulder Opal

Request: the user's arguments

In a closed loop the user's experiment is the cost function. Each step sends the costs measured at the last test points and returns the next test points. `qctrl_boulder_opal_closed_loop_step` runs one step. The server keeps the optimizer state between steps: you pass only the `job_id` of the step before.

**The user measures the costs. Never invent, estimate or fill in a cost.** If a measurement is missing, stop and ask.

Each step uses compute time from the user's Boulder Opal plan, and no price is shown before a run.

1. **Agree the plan** with the user and wait for a clear yes before step 1:

   - the parameters and a lower and upper bound for each (`bounds.values`); mark a parameter `PERIODIC` in `bounds.bound_type` when it is an angle
   - the optimizer:

     | `algorithm` | Good for | Extra settings |
     | --- | --- | --- |
     | `cmaes` | a robust default for noisy costs | `initial_mean`, `initial_step_size`, `population_size` |
     | `gaussian_process` | few parameters, costly measurements | `length_scale_bounds` |
     | `neural_network` | many measurements, structured landscapes | none |
     | `simulated_annealing` | rough landscapes with many local minima | `temperatures` (one per parameter) and `temperature_cost`, both required |

   - `max_steps`: the most steps, 1 to 500. One yes covers the loop up to that limit.
   - how the user measures the cost, and what cost is good enough to stop
   - `test_point_count` when the user can measure only a fixed number of points per step

2. **Step 1.** Call `qctrl_boulder_opal_closed_loop_step` with `optimizer`, `step` 1 and `max_steps`. Pass `results` when the user already has measurements; leave it out to get initial test points, where the optimizer allows it.

3. **After every call of the tool**, step 1 included: if the result has no test points yet, the step is still running because a machine is starting. Call `qctrl_get_job` with `product` `boulder-opal` until the status is `SUCCESS`, `FAILURE` or `REVOKED`, pausing about 30 seconds in the background between checks. On `SUCCESS`, read the test points with `qctrl_boulder_opal_get_results`. On `FAILURE` or `REVOKED`, show any errors, stop the loop and tell the user; the last finished step's job ID still continues the loop.

4. **Each later step.**

   1. Show the test points as a table, one row per point, in order. Ask the user to measure the cost at each one. If the user has a script or instrument they run themselves, they paste the costs back.
   2. Call the tool with `previous_job_id` (the `job_id` of the step before), `results` (`parameters` exactly as returned, `costs` in the same order, and `cost_uncertainties` when the user has them), and `step` and `max_steps`. Do not pass `optimizer` again.

5. Keep the history (step, job ID, parameters, costs) in `boulder-opal-results/` as JSON as you go, so a break in the conversation keeps the finished steps.

6. **Stop** when the cost is good enough, `max_steps` is reached (the tool then refuses with `step-limit-reached`; don't raise `max_steps` without the user), or the user says stop. Nothing needs releasing.

7. **Report** the best parameters and their cost, the number of steps, and the cost per step. Offer a plot of cost against step, saved under `boulder-opal-results/`.

To run the loop unattended from the user's own code, with a Python cost function, the user calls `boulderopal.closed_loop.optimize`; the `boulder-opal-reference` skill covers it.
