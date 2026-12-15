---
name: simulate
description: Run a Boulder Opal graph that has no optimization variables, for example to simulate the dynamics of a quantum system or calculate a filter function, then fetch and summarize the output nodes.
argument-hint: "<what to simulate, or a Python file that builds a boulderopal Graph> [output nodes]"
disable-model-invocation: true
---

# Simulate with Boulder Opal

Request: the user's arguments

A Boulder Opal calculation is a graph: a list of operations, where each operation is one `Graph` method call. The MCP tools take the graph as JSON, so the user needs no local Python. Read [the graph input rules](../boulder-opal-reference/references/graph-input.md) before you build one.

Running a graph uses compute time from the user's Boulder Opal plan, and no price is shown before a run. Never submit without the user's clear yes in the chat.

1. **Build the graph.** Get the system from the user: the Hamiltonian terms, the control values, the duration, and what to calculate. If the user gave a Python file that builds a `boulderopal.Graph`, read it and translate each `graph.` call to one operation; do not run the file. Give a `name` to every operation that another operation refers to, and to every output. If anything about the physics is unclear, ask; never guess a frequency or a duration. For operation names and arguments, search the docs with `qctrl_search_docs` and `qctrl_get_doc`.

2. **Check it** (no compute time): call `qctrl_boulder_opal_validate_graph` with `operations` and `output_node_names`. Fix every problem it lists and check again. It checks structure only: Boulder Opal reports array shape and physics errors when the job runs.

3. **Submit.** State in one line what will run: what the graph calculates, the number of operations and the output nodes. Then ask the user to confirm and wait for a clear yes. Do not rely on the tool permission prompt: in some permission modes it does not appear. Then call `qctrl_boulder_opal_execute_graph`.

   - `execution_mode` is `COMPILED` unless the user asks for `EAGER`, which can be faster for graphs with very many piecewise-constant segments.
   - A graph with optimization variables is refused: use `/boulder-opal:optimize`.

   Keep the `job_id`.

4. **Wait for the result.** Call `qctrl_get_job` with `product` `boulder-opal` until the status is `SUCCESS`, `FAILURE` or `REVOKED`. Between checks, pause about 30 seconds in the background, longer each time. Never call `qctrl_get_job` again straight away. A cloud machine can take a few minutes to start: after a few checks, tell the user the job is queued, give the job ID, and say `/boulder-opal:result <job_id>` will fetch it later.

5. **Summarize** on success. Call `qctrl_boulder_opal_get_results` with the `job_id`.

   - Small arrays come back in full. For a large array the result has its shape and statistics: pass `index` to read one part, for example the final time step, and `node_names` to read fewer outputs.
   - Report what the user asked for in physical terms, for example the final-state populations or the infidelity, with units.
   - Never fill in values the result did not return.

   On `FAILURE` or `REVOKED`, show the errors from `qctrl_get_job`. A shape or operator error means the graph is wrong: fix it and ask before you run again. If no error text comes back, say that the job failed and that no error text is available. Do not guess the cause, and do not change the graph blind: check the array shapes against the graph input rules, and say that the user can read the error in their own Python with `boulderopal.cloud.get_job`.

Offer to plot the result if it would help; save a plot under `boulder-opal-results/`. For every value of a large array, the user reads the job in Python with `boulderopal.cloud.get_job(job_id).get_result()`.
