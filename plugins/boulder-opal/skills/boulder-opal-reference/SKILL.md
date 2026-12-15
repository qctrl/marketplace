---
name: boulder-opal-reference
description: Reference for writing Python code with Q-CTRL's boulderopal package (Graph and its operations, execute_graph, run_optimization, run_stochastic_optimization, run_gradient_free_optimization, closed_loop, ions and Mølmer–Sørensen gates, superconducting systems, noise_reconstruction, signals, cloud jobs and machines) and for building the graph input of the Boulder Opal MCP tools. Use when writing, reviewing or debugging code that imports boulderopal, or answering questions about the Boulder Opal API.
user-invocable: false
---

# Boulder Opal Python API reference

Package: `boulder-opal` (Python 3.12 or 3.13), used as `import boulderopal as bo`. Requires an active Boulder Opal subscription. Docs: <https://docs.q-ctrl.com/boulder-opal> · Graph operations: <https://docs.q-ctrl.com/references/boulder-opal/boulderopal/graph/nodes>

To run calculations from Claude Code, prefer this plugin's commands. They run Boulder Opal through the Q-CTRL MCP server, so the user needs no local package:

| Command | Wraps |
| --- | --- |
| `/boulder-opal:simulate` | `execute_graph` |
| `/boulder-opal:optimize` | `run_optimization`, `run_stochastic_optimization`, `run_gradient_free_optimization` |
| `/boulder-opal:closed-loop` | `closed_loop.step` |
| `/boulder-opal:result`, `/boulder-opal:jobs`, `/boulder-opal:cancel` | `cloud.get_job`, `cloud.show_activity_monitor`, `BoulderOpalJob.cancel` |
| `/boulder-opal:status` | `cloud.show_machine_status`, `cloud.show_queue_status` |

The commands take a graph as a JSON list of operations. [references/graph-input.md](references/graph-input.md) says how to write one from Python `Graph` code.

Some parts of the package have no command. Write Python for the user's own environment for these:

- `bo.ions` (ion chain properties, Mølmer–Sørensen simulation and optimization)
- `bo.superconducting` (transmon and cavity systems)
- `bo.noise_reconstruction` (noise spectrum from filter functions and infidelities)
- `bo.closed_loop.optimize` (a closed loop that calls the user's own Python cost function)
- `bo.cloud.request_machines` and `shut_down_machines`

For full signatures, return formats and worked examples, read [references/api.md](references/api.md). For the current docs, the `qctrl_search_docs` and `qctrl_get_doc` tools search and read docs.q-ctrl.com.

## Essentials

To sign in, follow the set-up guide in the [Boulder Opal docs](https://docs.q-ctrl.com/boulder-opal); find it with `qctrl_search_docs`. `bo.cloud.authenticate()` signs in through the browser. The user fills in their own values. Never write keys into code. User code runs in the user's own Python environment, with `boulder-opal` installed there; this plugin installs nothing and keeps no keys locally.

**Graphs.** Every calculation is a `bo.Graph()`. Each method call adds a node and returns a handle; nothing is calculated until the graph is sent to the cloud. Give `name=` to each node you want back.

**Node types.** A `Tensor` is an array. A `Pwc` is a piecewise-constant function of time (controls and Hamiltonians). An `Stf` is a smooth function of time. Operators are square arrays in the last two dimensions; leading dimensions are batches.

**Units.** Boulder Opal has no built-in units. Use angular frequencies in rad/s and times in seconds, or any consistent set. A missing factor of 2π is the most common mistake.

### Choosing a function

| Goal | Function |
| --- | --- |
| Simulate or calculate with fixed values | `bo.execute_graph(graph, output_node_names)` |
| Optimize a model, cost has a gradient | `bo.run_optimization(graph, cost_node_name, output_node_names)` |
| Optimize with random nodes (noise sampled each iteration) | `bo.run_stochastic_optimization(...)` |
| Optimize when a node has no gradient | `bo.run_gradient_free_optimization(...)` |
| Tune real hardware, no model | `bo.closed_loop.optimize(cost_function, optimizer)` or `bo.closed_loop.step(optimizer, results)` |
| Trapped-ion gates | `bo.ions.obtain_ion_chain_properties`, `ms_simulate`, `ms_optimize` |
| Transmons and cavities | `bo.superconducting.simulate`, `optimize` |
| Noise spectrum from measurements | `bo.noise_reconstruction.reconstruct` |

**Jobs.** `execute_graph`, `run_optimization` and `run_stochastic_optimization` take `run_async=True` and then return a `BoulderOpalJob` straight away, with `.action_id`, `.get_status()`, `.get_result()` (blocks until done) and `.cancel()`. Fetch a job later with `bo.cloud.get_job(action_id)`. `bo.cloud.get_result` is deprecated.

**Results** are dicts. `execute_graph` returns `{"output": {name: {...}}, "metadata": ...}`. Optimizations add `"cost"`, and `"cost_history"` when `cost_history_scope` is not `NONE`. A tensor output is `{"value": array}`; a piecewise-constant output has `"durations"` and `"values"`.

**Compute.** Each calculation runs on a cloud machine that starts on demand and takes a few minutes. `bo.cloud.request_machines(machine_count)` starts machines ahead of a batch. To run several calculations at once, submit each with `run_async=True`; `bo.cloud.group_requests()` is deprecated.
