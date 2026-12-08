# What Precipitation Isotopes Can and Cannot Tell Us About the Atmosphere
 
Shreya Jangada · Anders Lab, School of Earth, Society, and Environment, University of Illinois Urbana-Champaign
 
 
## Motivation
 
The hydrogen isotope ratio of precipitation (δD) records how moist air rises over mountains, cools and rains out. Inverting δD for atmospheric conditions such as wind speed, stability and cloud delay is common practice, and prior work has tuned these parameters directly from isotope data. Whether δD actually contains enough information to recover them individually has rarely been tested.
 
## Research Questions
 
1. To what extent does long-term δD constrain each atmospheric parameter, and which combinations does it identify instead?
2. Why do physically different atmospheres produce near-identical δD, and does model structure predict which parameters trade off?
3. How accurately can known atmospheric states be recovered from noisy synthetic data, and what should an inversion report when individual parameters cannot be recovered?
 
## Methods
 
- **Forward model:** linear orographic precipitation (Smith & Barstad, 2004) → moisture drying → Rayleigh fractionation → δD at 93 sites, with seven parameters: wind direction, wind speed *U*, moist stability *Nm*, cloud delay τ, surface temperature *T₀*, source-vapor δD₀ and a fractionation term α.
- **Computation:** ported the MATLAB model to Python and vectorized it (15 s → 0.09 s per run, about 170×), fixing an integer-overflow bug.
- **Inversion:** CRS and differential evolution over all seven parameters, followed by 40 multistart bounded least-squares fits.
- **Profile analysis (RQ1):** fixed each parameter at 9 values and re-optimized the other six (189 fits).
- **Structural analysis (RQ2):** traced how τ enters the model's transfer function and tested the predicted invariance numerically.
- **Synthetic recovery (RQ3):** inverted synthetic δD generated from known parameters, with noise matched to the best-fit residual (σ = 4.64‰), from 24 starts.
 
## Findings
 
- **Different atmospheres, same isotopes:** best fits of 44 m/s × 995 s and 16 m/s × 2808 s reproduce the observations almost equally well (RMSE 4.64 vs. 4.65‰).
- **Only two parameters are well constrained:** wind direction (240–265°) and δD₀ (−52 to −49‰).
- **δD records drift distance, not its parts:** speed and delay trade off along *U*·τ ≈ 40–58 km (log-log slope −0.97, 95% CI −1.18 to −0.82). τ enters the transfer function only through the product *k*·*U*·τ, and rescaling *U*, τ and *Nm* together changes δD by less than 1‰.
- **Recovery confirms it:** in synthetic tests, median error was 49% for wind speed but 10% for *U*·τ.
 
## Implication
 
Isotope-based inversions should report the identifiable combination (drift distance) with its uncertainty rather than individual wind speeds or cloud delays. Profile analysis and synthetic recovery should be standard checks before any parameter from such an inversion is interpreted physically.
 
## References
 
- Smith, R. B., & Barstad, I. (2004). A linear theory of orographic precipitation. *Journal of the Atmospheric Sciences*, 61, 1377–1391.
- Smith, R. B., & Evans, J. P. (2007). Orographic precipitation and water vapor fractionation over the Southern Andes. *Journal of Hydrometeorology*, 8, 3–19.
- Raue, A., et al. (2009). Structural and practical identifiability analysis of partially observed dynamical models by exploiting the profile likelihood. *Bioinformatics*, 25, 1923–1929.
- Beven, K. (2006). A manifesto for the equifinality thesis. *Journal of Hydrology*, 320, 18–36.
 