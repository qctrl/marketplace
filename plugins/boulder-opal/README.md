# Boulder Opal plugin for Claude Code

Simulate quantum systems and design robust control pulses with the [Q-CTRL Boulder Opal](https://q-ctrl.com/boulder-opal) toolkit, directly from Claude Code.

The plugin runs Boulder Opal through the Q-CTRL MCP server. You sign in with your Q-CTRL account, and the calculations run on Q-CTRL's cloud. Nothing is installed on your computer, and no API keys are kept there.

## Commands

| Command | What it does | Uses compute time? |
| --- | --- | --- |
| `/boulder-opal:setup` | Signs you in and checks your organization's Boulder Opal access and compute status | No |
| `/boulder-opal:status [organization]` | Shows compute time left, machines online or starting, and jobs queued and running | No |
| `/boulder-opal:simulate <what to simulate>` | Builds a graph, checks it, runs it, and summarizes the outputs | Yes |
| `/boulder-opal:optimize <what to optimize>` | Finds the control values that minimize a cost, with gradient, stochastic or gradient-free optimization | Yes |
| `/boulder-opal:closed-loop <parameters and bounds>` | Tunes parameters on your hardware step by step: you measure the costs, Boulder Opal proposes the next test points | Yes |
| `/boulder-opal:result <job_id>` | Fetches and summarizes a job's result | No |
| `/boulder-opal:jobs [limit] [status]` | Lists recent jobs | No |
| `/boulder-opal:cancel <job_id>` | Stops a job that is queued or running. This cannot be undone | No |

You describe the system in plain language, for example "a qubit driven on resonance with a 10 MHz maximum Rabi rate, robust to dephasing", or you name a Python file that builds a `boulderopal.Graph`. Claude reads such a file and translates it; it does not run it.

The plugin also includes a background reference skill covering the `boulderopal` Python package. Claude uses it when you ask it to write or debug your own Boulder Opal code, which runs in your own Python environment. That is how to use the parts of Boulder Opal that have no command: trapped-ion gates, superconducting systems, noise reconstruction, and closed loops that call your own cost function.

Commands that submit a calculation (`simulate`, `optimize`, `closed-loop`) and `cancel` run only when you type them, and Claude asks for your yes in the chat before anything is sent or stopped. No tools are pre-approved, so in permission modes that prompt, Claude Code asks you to approve each tool call, including checks, status reads and result retrieval.

### Boulder Opal function coverage

| Boulder Opal function | Command | MCP tool |
| --- | --- | --- |
| `execute_graph` | `/boulder-opal:simulate` | `qctrl_boulder_opal_validate_graph`, `qctrl_boulder_opal_execute_graph` |
| `run_optimization`, `run_stochastic_optimization`, `run_gradient_free_optimization` | `/boulder-opal:optimize` | `qctrl_boulder_opal_validate_graph`, `qctrl_boulder_opal_optimize_graph` |
| `closed_loop.step` | `/boulder-opal:closed-loop` | `qctrl_boulder_opal_closed_loop_step` |
| `cloud.get_job`, `BoulderOpalJob.get_status`, `BoulderOpalJob.get_result` | `/boulder-opal:result` | `qctrl_get_job`, `qctrl_boulder_opal_get_results` |
| `cloud.show_activity_monitor` | `/boulder-opal:jobs` | `qctrl_list_jobs` |
| `BoulderOpalJob.cancel` | `/boulder-opal:cancel` | `qctrl_boulder_opal_cancel_job` |
| `cloud.show_machine_status`, `cloud.show_queue_status` | `/boulder-opal:status` | `qctrl_boulder_opal_get_compute_status` |
| `cloud.authenticate`, `cloud.set_organization` | `/boulder-opal:setup` | `qctrl_whoami`, `qctrl_boulder_opal_get_compute_status` |
| `ions`, `superconducting`, `noise_reconstruction`, `closed_loop.optimize`, `cloud.request_machines` | None: Claude writes Python for your own environment | None |

## Set up

After you add the plugin, sign in and set up:

```text
/mcp
/boulder-opal:setup
```

In `/mcp`, select `plugin:boulder-opal:qctrl` and sign in with your Q-CTRL account in the browser.

## What this plugin runs, sends and fetches

**Sends.** Through the Q-CTRL MCP server (`https://mcp.q-ctrl.com/mcp`), the plugin sends the graphs you ask it to run: operation names, their arguments and arrays (Hamiltonian terms, control values, durations), output and cost node names, optimizer settings and, in a closed loop, the parameters and costs you measured. Read-only calls send job IDs, an organization name and documentation search text. Boulder Opal runs on Q-CTRL's cloud, so nothing is sent to a hardware provider or to any other service. See the [Q-CTRL privacy policy](https://q-ctrl.com/privacy).

**Runs on your computer.**

- A short background pause between job status checks.
- Optional Python with your own numpy or matplotlib, only when you ask for a plot or a calculation on the results.
- The commands do not run your Python files. Code that Claude writes with the reference skill runs only when you run it, or when you ask Claude to.

**Writes.** Files go only to `boulder-opal-results/` in your project. `/boulder-opal:closed-loop` saves the loop history there as it goes, so a break keeps the finished steps. Plots are saved only when you ask.

**Sign-in.** You sign in with your Q-CTRL account through the server's OAuth flow in your browser. The plugin never asks for keys in the chat and stores none on your computer. Boulder Opal needs no hardware-provider credentials.

## How it works

- The plugin adds the Q-CTRL MCP server (`qctrl`) with the public OAuth client `mcp-login`. Claude Code signs you in with your Q-CTRL account. It points at the production server (`https://mcp.q-ctrl.com/mcp`).
- Each skill tells Claude which MCP tools to call and how to explain the results. No tools are pre-approved, so Claude Code asks before each MCP tool call unless you allow it.
- A Boulder Opal calculation is a graph. Claude sends it as a list of operations, so the server runs no code from you or from Claude.
- Tools that submit a job return a job ID straight away. Claude checks `qctrl_get_job` until it finishes, then reads the result.

## Limits

- The graph check finds wrong operation names, arguments and references. It does not check array shapes or the physics: such a graph fails when the job runs, and the failed job may come back with no error text.
- Results come as summaries. Small arrays are shown in full; a large array comes as its shape, statistics and the part you ask for. For every value, read the job in your own Python with `boulderopal.cloud.get_job(job_id).get_result()`.
- A graph has at most 2000 operations, and one array at most 1,000,000 elements.
- A closed loop is one tool call per step, with at most 500 steps, and you measure the costs yourself. To run a loop unattended, use `boulderopal.closed_loop.optimize` in your own Python.
- No price is shown before a run. `/boulder-opal:status` shows the compute time left.

## Notes

- **No local setup.** `/boulder-opal:setup` needs no Python packages and no local settings.
- **Machines start on demand.** A job can stay `PENDING` for a few minutes while a cloud machine starts. `/boulder-opal:status` shows it.
- **`/boulder-opal:result` takes no wait time.** It checks the job once. Ask Claude to keep checking if you want it to wait.
- **Scale Up is not covered.** This plugin covers the Boulder Opal toolkit only.

## Requirements

- Claude Code with plugin and MCP OAuth support
- A Q-CTRL account in an organization with Boulder Opal
- Optional, only for your own code: Python 3.12 or 3.13 with the `boulder-opal` package

## Support and troubleshooting

- **Not signed in, or a tool call fails with an auth error:** run `/mcp`, select `plugin:boulder-opal:qctrl`, and sign in again.
- **A job stays `PENDING`:** run `/boulder-opal:status` to see the machines and the queue.
- **A job fails:** when the error names a shape or an operator, the graph is wrong. Ask Claude to fix it and run `/boulder-opal:simulate` or `/boulder-opal:optimize` again. When no error text comes back, read the job in your own Python with `boulderopal.cloud.get_job`.
- **A job is still running:** run `/boulder-opal:result <job_id>` again later.

For anything else, contact Q-CTRL at https://q-ctrl.com/contact.
