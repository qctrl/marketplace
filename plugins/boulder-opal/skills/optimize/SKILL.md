---
name: optimize
description: Optimize a Boulder Opal graph, meaning find the values of its optimization variables that minimize a cost node, for example to design a robust control pulse or estimate system parameters. Covers gradient, stochastic and gradient-free optimization.
argument-hint: "<what to optimize, or a Python file that builds a boulderopal Graph> [gradient|stochastic|gradient_free]"
disable-model-invocation: true
---

# Optimize with Boulder Opal

Request: the user's arguments

The graph is a list of operations sent as JSON. Read [the graph input rules](../boulder-opal-reference/references/graph-input.md) before you build one.

An optimization uses compute time from the user's Boulder Opal plan, each of the `optimization_count` runs can use its own machine, and no price is shown before a run. Never submit without the user's clear yes in the chat.

1. **Build the graph.** Get from the user: the system, the controls to optimize and their limits (maximum Rabi rate, segment count, duration), the target, and any noise the result must be robust to. The graph needs:

   - at least one optimization variable: `optimization_variable`, `anchored_difference_bounded_variables`, `real_fourier_pwc_signal` or `real_fourier_stf_signal`
   - one named cost node that gives a real scalar, for example `infidelity_pwc`
   - a `name` on every output the user wants back, for example the optimized signal

   The Python helpers `real_optimizable_pwc_signal`, `complex_optimizable_pwc_signal`, `optimizable_scalar` and the `graph.signals` methods are not operations. Write the operations they stand for, as the graph input rules show. If the user gave a Python file, read it and translate it; do not run it.

2. **Pick the algorithm.**

   | `algorithm` | Use it when | Settings |
   | --- | --- | --- |
   | `gradient` (default) | most graphs | `optimization_count` (default 4), `max_iteration_count`, `cost_tolerance` |
   | `stochastic` | the graph has random nodes, for example noise sampled each iteration | `iteration_count` (default 1000), `learning_rate` (default 0.01), `resume_from_job_id` |
   | `gradient_free` | the cost depends on a node with no gradient (`steady_state`, `wigner_transform`) | `iteration_count` (default 100), `optimization_count` (default 4) |

   All three take `target_cost`, `cost_history_scope` and `seed`. A setting the algorithm does not take is refused.

3. **Check it** (no compute time): call `qctrl_boulder_opal_validate_graph` with `operations`, `output_node_names` and `cost_node_name`. Fix every problem and check again.

4. **Submit.** State in one line what will run: the goal, the algorithm, `optimization_count` or `iteration_count`, and the output nodes. Ask the user to confirm and wait for a clear yes. Do not rely on the tool permission prompt: in some permission modes it does not appear. Then call `qctrl_boulder_opal_optimize_graph`. Keep the `job_id`.

5. **Wait for the result.** Call `qctrl_get_job` with `product` `boulder-opal` until the status is `SUCCESS`, `FAILURE` or `REVOKED`. Between checks, pause about 30 seconds in the background, longer each time. Never call `qctrl_get_job` again straight away. Optimizations can take minutes to hours: after a few checks, give the job ID and say `/boulder-opal:result <job_id>` will fetch it later.

6. **Summarize** on success. Call `qctrl_boulder_opal_get_results`.

   - Report the final cost first, and say what it means, for example an infidelity of 1e-6.
   - Report the optimized controls: their shape, range and, when small, their values. Use `node_names` and `index` for large outputs.
   - A cost that is far from the target means the problem may be too hard as posed. Say so, and suggest more segments, a longer duration, a higher `optimization_count`, or looser limits. Ask before you run again.
   - To continue a `stochastic` optimization, pass its `job_id` as `resume_from_job_id`, with the same graph and without `learning_rate`.

   On `FAILURE` or `REVOKED`, show the errors from `qctrl_get_job`. If no error text comes back, say that the job failed and that no error text is available. Do not guess the cause, and do not change the graph blind: check the array shapes against the graph input rules, and say that the user can read the error in their own Python with `boulderopal.cloud.get_job`.

Offer to plot the pulse or the cost history (ask for `cost_history_scope` `ITERATION_VALUES` before the run if the user wants the history); save a plot under `boulder-opal-results/`. For the full arrays, the user reads the job in Python with `boulderopal.cloud.get_job(job_id).get_result()`.
