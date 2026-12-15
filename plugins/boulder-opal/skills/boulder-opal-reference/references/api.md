# boulderopal API — detailed reference

Signatures below were taken from the `boulder-opal` 7.0.0 source. If the user's version differs, check with `inspect.signature(bo.<name>)`, or run `bo.print_package_versions()`.

## Contents

1. Sign-in and cloud
2. Graph basics
3. execute_graph
4. Optimization: gradient, stochastic, gradient-free
5. Closed-loop optimization
6. Trapped ions
7. Superconducting systems
8. Noise reconstruction
9. Signals
10. Jobs and results

---

## 1. Sign-in and cloud

- `bo.cloud.authenticate()` signs in to Q-CTRL through the browser. It also accepts a Q-CTRL API key; the user supplies their own from their environment, never written in code.
- `bo.cloud.set_organization(organization_slug)` picks the organization, only if the account has several.
- `bo.cloud.request_machines(machine_count)` starts machines and waits until they are online.
- `bo.cloud.shut_down_machines(force=False)`. With `force=True` it stops machines that are running jobs, for every member of the organization. Confirm with the user before writing that.
- `bo.cloud.show_machine_status()`, `bo.cloud.show_queue_status(only_user_results=False)`, `bo.cloud.show_activity_monitor(limit=5, offset=0, status=None)` print tables.
- `bo.cloud.group_requests()` is deprecated. To run several calculations at once, submit each with `run_async=True`.

## 2. Graph basics

```python
import numpy as np
import boulderopal as bo

graph = bo.Graph()

# Controls: piecewise-constant signals.
omega = graph.pwc_signal(values=np.array([1e6, 2e6, 1e6]), duration=3e-6, name="omega")

# Hamiltonian: signal times operator. Pauli matrices: graph.pauli_matrix("X"), with labels I, X, Y, Z, M, P.
hamiltonian = omega * graph.pauli_matrix("X") / 2

# Sum several terms.
hamiltonian = graph.pwc_sum([hamiltonian, graph.constant_pwc_operator(duration=3e-6, operator=1e5 * graph.pauli_matrix("Z") / 2)])

# Time evolution.
unitaries = graph.time_evolution_operators_pwc(hamiltonian=hamiltonian, sample_times=np.linspace(0, 3e-6, 50), name="unitaries")
```

Common operations, by task (each has a page in the API reference):

- Signals and operators: `pwc_signal`, `complex_pwc_signal`, `pwc`, `pwc_sum`, `constant_pwc_operator`, `hermitian_part`, `kron`, `pauli_matrix`, `annihilation_operator`, `creation_operator`, `number_operator`
- Evolution: `time_evolution_operators_pwc`, `time_evolution_operators_stf`, `state_evolution_pwc`, `density_matrix_evolution_pwc`, `steady_state`
- Costs: `target`, `infidelity_pwc`, `infidelity_stf`, `unitary_infidelity`, `state_infidelity`, `density_matrix_infidelity`
- Robustness and noise: `filter_function`, `random.normal`, `random.uniform`, `random.colored_noise_stf_signal`
- Optimization variables: `optimization_variable`, `real_optimizable_pwc_signal`, `complex_optimizable_pwc_signal`, `optimizable_scalar`, `anchored_difference_bounded_variables`, `real_fourier_pwc_signal`
- Bandwidth limits: `filter_and_resample_pwc` with `sinc_convolution_kernel(cutoff_frequency)`
- Large systems: `sparse_pwc_operator`, `constant_sparse_pwc_operator`, `sparse_pwc_sum`
- Ions: `ions.ms_phases`, `ions.ms_displacements`, `ions.ms_infidelity`, `ions.ms_dephasing_robust_cost`, `ions.ms_phases_multitone`
- Analytic pulses: `graph.signals.gaussian_pulse_pwc`, `cosine_pulse_pwc`, `hann_series_pwc`, `square_pulse_pwc`, `sech_pulse_pwc`, `linear_ramp_pwc`, `tanh_ramp_pwc`, `sinusoid_pwc`, and the smooth forms `gaussian_pulse_stf`, `hann_series_stf`, `sech_pulse_stf`, `linear_ramp_stf`, `tanh_ramp_stf`, `sinusoid_stf`. There is no `cosine_pulse_stf` or `square_pulse_stf`.

Do not guess an operation name or argument. Search the reference with `qctrl_search_docs`.

## 3. execute_graph

```python
bo.execute_graph(
    graph, output_node_names: str | list[str],
    execution_mode=bo.graph.ExecutionMode.COMPILED, *, run_async=False,
) -> dict | BoulderOpalJob

result = bo.execute_graph(graph, "unitaries")
result["output"]["unitaries"]["value"]  # array of shape (50, 2, 2)
```

The graph must have no optimization variables. `ExecutionMode.EAGER` can be faster for very many segments.

## 4. Optimization

```python
bo.run_optimization(
    graph, cost_node_name: str, output_node_names: str | list[str],
    max_iteration_count=None, target_cost=None, cost_tolerance=None,
    optimization_count=4, cost_history_scope=bo.optimization.HistoryScope.NONE,
    seed=None, *, run_async=False,
) -> dict | BoulderOpalJob

bo.run_stochastic_optimization(
    graph, cost_node_name, output_node_names,
    optimizer=None,            # bo.stochastic.Adam(learning_rate=0.01), or the "state" string of an earlier result to resume
    iteration_count=1000, target_cost=None,
    cost_history_scope=HistoryScope.NONE, seed=None, *, run_async=False,
) -> dict | BoulderOpalJob   # result also has "state"

bo.run_gradient_free_optimization(
    graph, cost_node_name, output_node_names,
    iteration_count=100, target_cost=None, optimization_count=4,
    cost_history_scope=HistoryScope.NONE, seed=None,
) -> dict
```

`HistoryScope`: `NONE`, `ITERATION_VALUES`, `HISTORICAL_BEST`, `ALL`.

Worked example, a robust X gate:

```python
graph = bo.Graph()
omega = graph.real_optimizable_pwc_signal(
    segment_count=20, duration=1e-6, maximum=2e7, minimum=-2e7, name="omega"
)
hamiltonian = omega * graph.pauli_matrix("X") / 2
graph.infidelity_pwc(
    hamiltonian=hamiltonian,
    target=graph.target(operator=graph.pauli_matrix("X")),
    noise_operators=[graph.pauli_matrix("Z") / 2],
    name="infidelity",
)
result = bo.run_optimization(graph, cost_node_name="infidelity", output_node_names="omega")
result["cost"]
result["output"]["omega"]["values"], result["output"]["omega"]["durations"]
```

Rules: the cost node is a real scalar. The gradient and stochastic optimizers refuse a cost that depends on `steady_state` or `wigner_transform`; use the gradient-free one. A graph with `graph.random` nodes belongs to the stochastic optimizer.

## 5. Closed-loop optimization

```python
from boulderopal.closed_loop import Bounds, BoundType, Cmaes, GaussianProcess, NeuralNetwork, SimulatedAnnealing, Results

bounds = Bounds(values=np.array([[0.0, 1.0], [-np.pi, np.pi]]), bound_type=[BoundType.NON_PERIODIC, BoundType.PERIODIC])

Cmaes(bounds, initial_mean=None, initial_step_size=None, population_size=None, seed=None)
GaussianProcess(bounds, length_scale_bounds=None, seed=None)
NeuralNetwork(bounds, seed=None)
SimulatedAnnealing(bounds, temperatures, temperature_cost, seed=None)

# Whole loop, with the user's cost function: parameters of shape (points, parameter_count) -> costs of shape (points,)
bo.closed_loop.optimize(
    cost_function, optimizer, initial_parameters=None, target_cost=None,
    max_iteration_count=100, callback=None, verbose=True, auto_machine_management=False,
) -> dict

# One step at a time.
bo.closed_loop.step(optimizer, results: Results | None = None, test_point_count=None) -> dict
# -> {"test_points": array, "state": str}; pass result["state"] as `optimizer` in the next step
Results(parameters, costs, cost_uncertainties=None)
```

The cost function runs the user's experiment. It must return measured values.

## 6. Trapped ions

```python
bo.ions.obtain_ion_chain_properties(
    atomic_mass, ion_count, center_of_mass_frequencies, wavevector, laser_detuning=None,
) -> dict   # Lamb–Dicke parameters and relative detunings

bo.ions.ms_simulate(
    drives: list[bo.ions.Drive], duration, lamb_dicke_parameters, relative_detunings,
    target_phases=None, sample_count=128,
) -> dict

bo.ions.ms_optimize(
    drives: list[OptimizableDrive], duration, lamb_dicke_parameters, relative_detunings,
    target_phases, sample_count=128, robust=False, **optimization_kwargs,
) -> dict

bo.ions.Drive(values, addressing)                                      # addressing: ion index or tuple of indices
bo.ions.ComplexOptimizableDrive(count, maximum_rabi_rate, addressing, name="drive")
bo.ions.RealOptimizableDrive(count, minimum_rabi_rate, maximum_rabi_rate, addressing, name="drive")
```

`robust=True` makes the gate robust to dephasing; it needs drives that are symmetric in time, which the optimizable drives handle. `optimization_kwargs` go to `run_optimization`.

## 7. Superconducting systems

```python
from boulderopal.superconducting import (
    Transmon, Cavity, TransmonTransmonInteraction, TransmonCavityInteraction, CavityCavityInteraction,
    RealOptimizableConstant, ComplexOptimizableConstant, RealOptimizableSignal, ComplexOptimizableSignal,
)

Transmon(dimension, frequency=None, anharmonicity=None, drive=None, name="transmon")
Cavity(dimension, frequency=None, kerr_coefficient=None, drive=None, name="cavity")
TransmonCavityInteraction(dispersive_shift=None, rabi_coupling=None, transmon_name="transmon", cavity_name="cavity")
TransmonTransmonInteraction(transmon_names, effective_coupling)
CavityCavityInteraction(cavity_names, cross_kerr_coefficient)

RealOptimizableConstant(min, max);  ComplexOptimizableConstant(max_modulus)
RealOptimizableSignal(count, min, max);  ComplexOptimizableSignal(count, max_modulus)

bo.superconducting.simulate(
    transmons, cavities, interactions, gate_duration,
    sample_count=128, cutoff_frequency=None, initial_state=None,
) -> dict

bo.superconducting.optimize(
    transmons, cavities, interactions, gate_duration,
    initial_state=None, target_state=None, target_operation=None,
    sample_count=128, cutoff_frequency=None, **optimization_kwargs,
) -> dict
```

Coefficients are numbers, arrays (piecewise-constant in time) or, in `optimize`, the optimizable classes. Give `optimize` either `target_operation`, or `initial_state` with `target_state`.

## 8. Noise reconstruction

```python
from boulderopal.noise_reconstruction import FilterFunction, ConvexOptimization, SVDEntropyTruncation, SVDFixedLengthTruncation

FilterFunction(frequencies, inverse_powers, uncertainties=None)
ConvexOptimization(power_density_lower_bound, power_density_upper_bound, regularization_hyperparameter)

bo.noise_reconstruction.reconstruct(
    filter_functions: list[list[FilterFunction]],   # one inner list per noise channel, one filter function per measurement
    infidelities, infidelity_uncertainties=None, method=None,
) -> dict
```

Calculate the filter functions with `graph.filter_function` for each control sequence, measure the infidelity of each sequence on hardware, then reconstruct.

## 9. Signals

`bo.signals` builds analytic pulses on the user's computer, with no cloud call: `square_pulse`, `cosine_pulse`, `gaussian_pulse`, `sech_pulse`, `hann_series`, `linear_ramp`, `tanh_ramp`, `sinusoid` and others. Each returns an object with `export_with_time_step` and `export_with_sampling_rate`. Inside a graph, use `graph.signals` instead.

## 10. Jobs and results

```python
job = bo.run_optimization(graph, "infidelity", "omega", run_async=True)
job.action_id
job.get_status()     # PENDING, STARTED, SUCCESS, FAILURE, REVOKED, ...
job.get_result()     # blocks until done
job.cancel()

bo.cloud.get_job(action_id) -> BoulderOpalJob   # bo.cloud.get_result(action_id) is deprecated
```

A job ID from the plugin's commands is the same action ID, so `bo.cloud.get_job(job_id).get_result()` reads a job that a command started.
