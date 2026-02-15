# Models Directory

This directory contains trained `QuantumModel` checkpoints generated during the `Assignment_3.ipynb` execution.

## File Naming Convention

`models/model_track_<n_qubits>.pkl`

-   `<n_qubits>`: The number of qubits used in the scalability experiment.
-   These models are from the first trial of each configuration.

## How to Load

Use the `load_pickle` helper or the static method `QuantumModel.load` provided in the notebook.

```python
import pickle

def load_pickle(path):
    with open(path, 'rb') as f:
        return pickle.load(f)

# Example usage:
model = load_pickle("models/model_track_2.pkl")
print(f"Loaded model with {model.n_qubits} qubits.")
```
