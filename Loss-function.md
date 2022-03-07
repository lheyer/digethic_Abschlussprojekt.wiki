

```math

L = L_{MSE} + L_{EC} = \frac{1}{D \cdot N_{depths}} \sum_{i=1,j=1}^{D,N_{depths}} \left(T_{i,j} - \hat{T}_{i,j} \right)² + \frac{1}{D_{ice_free} \cdot N_{depths}} \sum_{i \in D_{ice_free}} ReLU(\| \Delta U_{i} - F \|) - \tau_{EC}
```

