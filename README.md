# Stellar densities of Kepler planet hosts with neural posterior estimation

Supplementary material for the PHYS2550 final project
*One Network for Many Stars: Neural Posterior Estimation of Stellar Densities from Kepler Transits*
by Chengnuo Zhang and Qiushi Yu (Brown University, 2026).

This repository holds corner plots of the network posterior for all 69 targets.

| Path | Contents |
|---|---|
| `train67/` | 67 targets the network was trained on (one PNG per KOI) |
| `separate2/` | KOI-7430.01 and KOI-2925.01, kept out of training. The network is **not calibrated** on these two; see Section 4.4 of the report for the likelihood analysis |
| `corner_all.pdf` | All 69 plots in one file |

Each plot shows samples from the five-network ensemble (4,000 per network, restricted to the prior support).

- Parameters shown: log10 stellar density (kg m^-3), impact parameter *b*, log10 radius ratio *k*, the limb-darkening coefficients *q1* and *q2*, √e cos ω, √e sin ω, and the mid-transit time offset Δt0.
- Diagonal panels: the marginal of each parameter, with dashed lines at the 16th, 50th and 84th percentiles.
- Off-diagonal panels: the 39% (black) and 86% (grey) probability regions, i.e. 1σ and 2σ in two dimensions.
- The label under each KOI gives the cadence (LC or SC) and the network's probability that the transit is grazing (b > 1 − k).
