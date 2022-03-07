
The loss function applied to the training regime is given by:

```math

L = L_{MSE} + L_{EC} = \frac{1}{D \cdot N_{depths}} \sum_{i=1}^{D} \sum_{j=1}^{N_{depths}} \left(T_{i,j} - \hat{T}_{i,j} \right)² + \frac{1}{D_{ice\_free}} \sum_{i \in D_{ice\_free}} ReLU(| \Delta U_{i} - F |) - \tau_{EC}
```

$`D`$ is a notation for days, $`D_{ice\_free}`$ labels the days when the lake was not covered with ice.
$`N_{depths}`$ is the number of depths being available (not NaNs in the labels).
$`\Delta U_{i}`$ is the Energy fluctuation from the previous to thepresent day and explained in detail in [Energy conservation](https://github.com/lheyer/digethic_Abschlussprojekt/wiki/Energy-conservation).