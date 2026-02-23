# 20 - Entropy Flow Portfolio

## Overview
**Dynamic portfolio optimization** using entropy flow dynamics. Models portfolio weight evolution as a continuous-time stochastic process driven by entropy gradients, incorporating temperature-dependent allocation and time-varying risk.

## Files
| File | Description |
|------|-------------|
| `dynamic_entropy_flow_portfolio.py` | Full dynamic implementation (~116 KB) |
| `results.png` | Main results figure |
| `temperature_effects.png` | Portfolio behavior across temperatures |
| `vs_frontier.png` | Comparison with Markowitz efficient frontier |
| `entropy_flow_weights.csv` | Saved portfolio weight time series |

## Method

### Entropy Flow Dynamics
Portfolio weights evolve according to:

```
dw_i/dt = -∂F/∂w_i + noise
```

where the free energy `F` includes both risk and entropic terms:

```
F[w] = w^T Σ w - μ^T w + T Σ w_i log(w_i)
```

### Temperature Sweep
- Low T → risk-minimizing weights (Markowitz-like)
- High T → uniform weights (maximum entropy)
- Intermediate T → balanced diversification

### Dynamic Rebalancing
- Simulates portfolio weight trajectories over time
- Accounts for changing market conditions
- Entropy gradient provides natural rebalancing force

## Outputs
| Output | Description |
|--------|-------------|
| `results.png` | Final optimized portfolio weights |
| `temperature_effects.png` | Weight sensitivity to temperature |
| `vs_frontier.png` | Entropy flow vs. Markowitz efficient frontier |
| `entropy_flow_weights.csv` | Time series of portfolio weights |

## Dependencies
- `numpy`
- `scipy`
- `torch` (with CUDA)
- `matplotlib`
- `pandas`

## Usage
```bash
python dynamic_entropy_flow_portfolio.py
```
