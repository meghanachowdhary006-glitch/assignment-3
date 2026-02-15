# Assignment 3: Scalable Quantum Tomography Pipelines

## Methodology

### Serialization Strategy
We used **Python's `pickle` module** for serializing the `QuantumModel` instances.
-   **Why Pickle?**: It is the standard binary serialization format for Python objects, allowing us to save the entire class instance (including methods, attributes, and RNG state) easily. It is efficient for moderate-sized models and perfect for exact restoration of Python objects.
-   **Alternative**: For very large datasets or interoperability with non-Python tools, HDF5 would be preferred due to its hierarchical structure and support for large numerical arrays.

### Scalable Model Architecture
The `QuantumModel` class was designed to support an arbitrary number of qubits (`n_qubits`) and layers (`n_layers`).
-   **Ansatz**: A hardware-efficient ansatz consisting of a layer of $R_y$ rotations on all qubits, followed by a chain of CNOT gates for entanglement. This is repeated `n_layers` times.
-   **Parameters**: The number of parameters scales as $N \times L$ (one rotation per qubit per layer).
-   **Statevector**: Constructed by applying the parametrized unitary to the $|0\dots0\rangle$ state.
-   **Optimization**: We used the COBYLA optimizer to maximize the fidelity (minimize $1 - F$) between the model's state and a target random pure state.

## Scalability Analysis

We conducted experiments to measure how fidelity and runtime scale with the number of qubits ($N$).

### Metrics
-   **Fidelity**: The squared overlap between the trained model state and the target state.
-   **Runtime**: The time taken to reach convergence using the COBYLA optimizer.

### Results
(See accompanying `scalability_results.csv` and `scalability_metrics.png` for detailed data)

![Scalability Metrics](scalability_metrics.png)

-   **Runtime Scaling**: As expected, the runtime increases with $N$, from **0.19s** for N=2 to **0.74s** for N=4. This is due to the exponential growth of the Hilbert space ($2^N$), making statevector simulation and fidelity calculation more computationally expensive.
-   **Fidelity Scaling**: We observed that fidelity significantly decreases as $N$ increases for a fixed number of layers (`n_layers=2`):
    -   **N=2**: Mean Fidelity ≈ **0.77**
    -   **N=3**: Mean Fidelity ≈ **0.67**
    -   **N=4**: Mean Fidelity ≈ **0.47**
    
    This suggests that a fixed-depth ansatz does not have enough expressibility to cover the exponentially growing Hilbert space effectively (Reachability issues).

## Ablation Study

We investigated the impact of the **number of layers** (circuit depth) on the model's performance for a fixed $N=3$.

![Ablation Layers](ablation_layers.png)

-   **Hypothesis**: Increasing the number of layers should increase the expressibility of the ansatz, allowing it to approximate random pure states with higher fidelity. However, it also increases the number of parameters and simulation time.
-   **Findings**: (See `ablation_layers.png`)
    -   **Low Depth (1 layer)**: Lower fidelity, indicating under-parametrization.
    -   **Higher Depth**: Fidelity improves, but with diminishing returns.
    -   **Runtime**: Linearly increases with depth.

## Future Work / Next Steps
-   **Classical Shadows**: To avoid the exponential cost of full state tomography, we should implement Classical Shadows for scalable observable estimation.
-   **Hardware Implementation**: run the optimized circuits on real quantum hardware (via Qiskit/IBM Q) to study the effect of real device noise.
-   **Advanced Optimizers**: switch to gradient-based optimizers (like SPSA or ADAM) which might scale better than determining gradients via finite differences (COBYLA).
