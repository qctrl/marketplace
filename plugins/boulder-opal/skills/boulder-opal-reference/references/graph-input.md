# Graph input for the Boulder Opal MCP tools

`qctrl_boulder_opal_validate_graph`, `qctrl_boulder_opal_execute_graph` and `qctrl_boulder_opal_optimize_graph` take the graph as `operations`: a list with one entry per `Graph` method call, in the order the Python code would make the calls.

```json
{"operation": "pwc_signal", "name": "omega", "args": {"values": {"node": "omega_values"}, "duration": 1e-6}}
```

- `operation`: the `Graph` method name, for example `pwc_signal`.
- `name`: optional. Give one to every operation that a later operation refers to and to every output or cost node. 1 to 100 characters, unique, without the hash character. An unnamed operation can be referred to as the operation name, an underscore, a hash character and its position in the list from 0.
- `args`: the method's keyword arguments, by their Python names, without `name`.

An operation can refer only to operations before it in the list. A graph has 1 to 2000 operations.

## Values in `args`

| Python value | JSON |
| --- | --- |
| number, string, `True`/`False`, `None` | number, string, `true`/`false`, `null` |
| list or tuple | list |
| another node | `{"node": "<name>"}` |
| real NumPy array | `{"array": [[0, 1], [1, 0]]}` (nested lists) |
| complex NumPy array | `{"array": [[0, 0], [0, 0]], "imag": [[0, -1], [1, 0]]}` (real parts, then imaginary parts, same shape) |
| complex number | `{"complex": [0.5, -0.5]}` |
| `slice(start, stop, step)` | `{"slice": [0, null, 2]}` |
| `...` | `{"ellipsis": true}` |
| `np.inf`, `-np.inf`, `np.nan` | `{"float": "inf"}`, `{"float": "-inf"}`, `{"float": "nan"}` |
| SciPy sparse matrix | `{"sparse": {"shape": [rows, columns], "row": [...], "col": [...], "data": [...]}}`, with `"imag": [...]` for complex data |

Any other object is refused. One array has at most 1,000,000 elements, and values nest at most 8 levels deep.

## Python syntax to operations

| Python | Operation and `args` |
| --- | --- |
| `a + b`, `a - b`, `a * b`, `a / b`, `a // b`, `a ** b`, `a @ b` | `add`, `subtract`, `multiply`, `truediv`, `floordiv`, `pow`, `matmul` with `x`, `y` |
| `-a`, `abs(a)` | `negative`, `abs` with `x` |
| `a[key]` | `getitem` with `value`, `key` |
| `pwc.values`, `filter_function.inverse_powers`, `filter_function.uncertainties` | `getattr` with `value`, `attr`. No other attribute is allowed. |
| `graph.random.normal(...)` and the other `graph.random` methods | the method name after `random_`: `random_normal`, `random_uniform`, `random_choices`, `random_colored_noise_stf_signal` |
| `graph.ions.ms_infidelity(...)` and the other `graph.ions` methods | the method name, unchanged |

## Python helpers that are not operations

These `Graph` methods build other operations on the user's computer. Write what they build:

| Helper | Operations to write |
| --- | --- |
| `real_optimizable_pwc_signal(segment_count, duration, maximum, minimum)` | `optimization_variable` (`count`, `lower_bound`, `upper_bound`), then `pwc_signal` (`values`, `duration`) |
| `complex_optimizable_pwc_signal(segment_count, duration, maximum)` | `optimization_variable` for the moduli (0 to `maximum`), `optimization_variable` for the phases (minus pi to pi, with `is_lower_unbounded` and `is_upper_unbounded` true), then `complex_pwc_signal` (`moduli`, `phases`, `duration`) |
| `optimizable_scalar(lower_bound, upper_bound)` | `optimization_variable` with `count` 1, then `getitem` with `key` 0 |
| `filter_and_resample_pwc(pwc, kernel, segment_count, duration)` | `convolve_pwc` (`pwc`, `kernel`), then `discretize_stf` (`stf`, `duration`, `segment_count`) |
| `graph.signals.<method>(...)` | no single operation: calculate the signal values yourself and pass them to `pwc_signal`, or write the tensor operations the method uses |

## Example: a robust single-qubit X gate

Python:

```python
graph = bo.Graph()
omega = graph.real_optimizable_pwc_signal(segment_count=20, duration=1e-6, maximum=2e7, minimum=-2e7, name="omega")
hamiltonian = omega * np.array([[0, 0.5], [0.5, 0]])
target = graph.target(operator=np.array([[0, 1], [1, 0]]))
graph.infidelity_pwc(hamiltonian=hamiltonian, target=target, noise_operators=[np.array([[0.5, 0], [0, -0.5]])], name="infidelity")
```

`operations`:

```json
[
  {"operation": "optimization_variable", "name": "omega_values", "args": {"count": 20, "lower_bound": -2e7, "upper_bound": 2e7}},
  {"operation": "pwc_signal", "name": "omega", "args": {"values": {"node": "omega_values"}, "duration": 1e-6}},
  {"operation": "multiply", "name": "hamiltonian", "args": {"x": {"node": "omega"}, "y": {"array": [[0, 0.5], [0.5, 0]]}}},
  {"operation": "target", "name": "target", "args": {"operator": {"array": [[0, 1], [1, 0]]}}},
  {"operation": "infidelity_pwc", "name": "infidelity", "args": {"hamiltonian": {"node": "hamiltonian"}, "target": {"node": "target"}, "noise_operators": [{"array": [[0.5, 0], [0, -0.5]]}]}}
]
```

Run it with `cost_node_name` `infidelity` and `output_node_names` `["omega"]`.

## What the check does not catch

`qctrl_boulder_opal_validate_graph` checks operation names, argument names, node references and value formats. It does not check array shapes, Hermitian operators, batch rules or value ranges. Boulder Opal reports those as a failed job, so get the shapes right first: operators are square, a piecewise-constant signal multiplies an operator of fixed shape, and every term of a Hamiltonian has the same duration.

For any operation's arguments, read its page in the Boulder Opal reference with `qctrl_search_docs` and `qctrl_get_doc`: <https://docs.q-ctrl.com/references/boulder-opal/boulderopal/graph/nodes>
