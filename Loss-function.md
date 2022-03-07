
The loss function applied to the training regime is given by:

```math

L = L_{MSE} + \lambda_{EC} L_{EC} = \frac{1}{D \cdot N_{depths}} \sum_{i=1}^{D} \sum_{j=1}^{N_{depths}} \left(T_{i,j} - \hat{T}_{i,j} \right)² + \lambda_{EC} \frac{1}{D_{ice\_free}} \sum_{i \in D_{ice\_free}} ReLU(| \Delta U_{i} - F |) - \tau_{EC}
```
$`L_{MSE}`$ is the data loss term (supervised loss) and $`\lambda_{EC} L_{EC}`$ the unsupervised energy conservation loss term.

>$`$`D`$ is a notation for days, $`D_{ice\_free}`$ labels the days when the lake was not covered with ice.
>
>$`N_{depths}`$ is the number of $`D`$ is a notation for days, $`D_{ice\_free}`$ labels the days when the lake was not covered with ice.
>
>$`N_{depths}`$ is the number of depths being available (not NaNs) in the labels.
>
>$`\Delta U_{i}`$ is the sensible heat calculated from predicted temperatures of 2 consecutive days.
>
>$`F`$ represents the sum of heat fluxes, calculated from the meteorological variables (features) that lead to the changes of the temperatures in the lake. F should approximately correspond to $`\Delta U_{i}`$ if energy conservation holds (see [Energy conservation](https://github.com/lheyer/digethic_Abschlussprojekt/wiki/Energy-conservation)).

