
### Energy fluxes
All below ignoring smaller flux terms that usually would go into the calculation in physics-based simulation models as for example sediment heat flux and advected energy from surface inflows and groundwater.

```math
\Delta U_{t} = R_{SW} (1-\alpha_{SW}) + R_{LWin} (1-\alpha_{LW}) - R_{LWout} - E - H
```
>$`\alpha_{SW}`$ : short-wave albedo (fraction of short-wave energy reflected by the lake surface)
>
>$`\alpha_{LW}`$ : long-wave albedo

**Incoming fluxes**

***

$`R_{LWin}`$ : Terrestrial long-wave radiation, emitted from the atmosphere, and depending on prevailing local conditions like air temperature and cloud cover.

$`R_{SW}`$ : Incoming short-wave radiation is affected mainly by latitude (solar angle), time of year, and cloud cover.



**Outgoing fluxes**

***


$`H`$ : sensible heat flux 

```math
H = - \rho_{a} c_{a} C_{H} \kappa_{10} (T_{s} - T_{a})
```
>$`\rho_{a}`$: air density computed as (with p as air pressure (hPa) & r as water vapor mixing ratio (both derived from input drivers)):
>
>```math
>\rho_{a} = 0.348 \frac{1+r}{1+1.61 r} \cdot \frac{p}{T_a}
>```
>
>$`c_{a}`$: specific heat capacity of air (=1005)
>
>$`C_{H}`$: bulk aerodynamic coefficient for sensible heat transfer [Hicks 1972]
>
>$`\kappa_{10}`$: wind speed (m/s) above the lake referenced to 10m height
>
>$`T_{s}`$: surface water temperature (K)
>
>$`T_{a}`$: air temperature (K)



$`E`$ : slatent heat flux 

```math
E = - \rho_{a} C_{E} \nu \kappa_{10} \frac{\omega}{p}(e_{s} - e_{a})
```

>$`C_{E}`$: bulk aerodynamic coefficient for latent heat transfer [Hicks 1972]
>
>$`\nu`$: latent heat of vaporization ($`= 2.453 \cdot 10^{6}`$)
>
>$`\omega`$: ratio of molecular mass of water versus dry air (=0.622)
>
>$`e_s`$: saturation vapor pressure calculated as (linear formular [Tabata 1973]):
>
>```math
>e_s = 10^{9.28603523 \frac{2322.37885}{T_s + 273.15}}
>```
>
>$`e_a`$: vapor pressure calculated as (linear formular [Tabata 1973]):
>
>```math
>e_a = \frac{S_{RH} \cdot RH}{100} \cdot e_s
>```
>
>$`S_{RH}`$: relative humidity scaling factor (=1, obtained through calibrating GLM model)
>
>$`RH`$: relative humidity (included in input drivers)

$`R_{LWout}`$: back radiation calculated as:

```math
R_{LWout} = \epsilon_s \delta T⁴_s
```
>$`\epsilon_s`$: emissivity of the water surface (=0.97)
>
>$`\delta`$: Stefan-Boltzmann constant (=5.6697e-8 \frac{W}{m² K⁴}
