# Predator-Prey Ecosystem Simulation

A reaction-diffusion model of a fox-bunny ecosystem on a 200x200 grid. The system evolves through logistic prey growth, diffusion-driven spatial spread, and stochastic predator mortality -- producing emergent spatial patterns and complex population dynamics.

---

## What it models

Each cell on the grid tracks two continuous values: bunny population density (capped at carrying capacity) and fox population density. At every time step, four processes run in sequence:

1. **Bunny reproduction** -- logistic growth toward carrying capacity `k_b`
2. **Bunny diffusion** -- a fraction `d_b` spreads to the 4 direct neighbors (periodic boundaries)
3. **Predator-prey dynamics** -- hunting, fox starvation, fox reproduction, stochastic old-age death
4. **Fox diffusion** -- a fraction `d_f` spreads to neighbors

Default parameters: `grid_size=200`, `bunny_capacity=100`, `bunny_growth_rate=0.3`, `fox_consumption_rate=0.1`, `fox_growth_rate=0.1`, `fox_death_rate=0.01`, diffusion rates `0.1` for both species.

---

## Key findings

### Effect of fox growth rate (g_f)

Sweeping `g_f` from 0.01 to 0.35 (5000-step burn-in, 5000-step recording) identifies two phase boundaries:

- **g_f < ~0.04**: foxes go extinct; bunnies saturate at carrying capacity
- **0.04 < g_f < ~0.27**: stable coexistence with sustained oscillations
- **g_f > ~0.27**: system destabilizes; both populations collapse

Near the upper boundary (g_f = 0.27-0.31), 10 independent replicates per value show that extinction probability rises sharply from 0 to 1 over a narrow parameter window -- a clear stochastic phase transition rather than a smooth crossover.

### Effect of fox diffusion rate (d_f)

Fixing `g_f = 0.1` and sweeping `d_f` from 0.005 to 0.40 shows that predator mobility reshapes spatial structure without destabilizing the global population balance. High diffusion smooths out local clustering; low diffusion lets foxes and bunnies form persistent spatial patches.

### Spatial pattern formation

At low diffusion rates, the system produces Turing-like spatial patterns: localized clusters of high prey density with predator patches trailing behind. As `d_f` increases, these patterns break down into more uniform distributions. The transition is visible in static heatmaps and most clearly in the frame-by-frame animations.

---

## Structure

```
predator_prey_simulation.ipynb   # full simulation, analysis, and visualizations
README.md
```

The notebook has two parts:

**Part 1 -- Implementation and visualization**
- `PredatorPreySimulator` class with `initialize()`, `update()`, `observe()`
- `_diffuse()` using `np.roll` with periodic boundary conditions
- HTML5 animation of the full spatial dynamics

**Part 2 -- Empirical analysis**
- `vary_parameter()`: parameter sweeps with burn-in and steady-state recording
- `vary_parameter_replicates()`: multiple seeds per value for stochastic boundary analysis
- Extinction probability curves near the g_f phase transition
- Spatial snapshots at 5 diffusion rates
- Side-by-side animations at d_f = 0.01, 0.1, 0.4

---

## Setup

```bash
pip install numpy matplotlib tqdm jupyter
jupyter notebook predator_prey_simulation.ipynb
```

Run all cells top to bottom. The full parameter sweeps (Part 2) take several minutes depending on your machine -- the replicate analysis at 10 seeds x 9 parameter values x 12,000 steps each is the slowest part.

---

## Skills

- Reaction-diffusion modeling on a 2D spatial grid
- Vectorized update rules with NumPy (no Python loops over cells)
- Parameter sweeps with burn-in periods and steady-state statistics
- Stochastic phase transition analysis with replicated trials
- Spatial pattern visualization and HTML5 animation
