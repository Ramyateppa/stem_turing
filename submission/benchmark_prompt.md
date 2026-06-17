# Benchmark Question — Epidemic Parameter Estimation via SIR Compartmental Modeling

---

## Scenario

You are an autonomous computational epidemiology agent. You have been given a CSV file (`epidemic_data.csv`) containing daily surveillance records from a simulated closed-population epidemic. Your goal is to:

1. Validate and characterise the dataset.
2. Fit a Susceptible–Infected–Recovered (SIR) compartmental model to the observed data by estimating the transmission rate and recovery rate.
3. Simulate the fitted model over the full observation window.
4. Identify key epidemic milestones (peak infection day, peak magnitude, basic reproduction number).
5. Quantify goodness of fit.
6. Produce all required outputs in the exact format specified below.

**You must decide for yourself how to decompose the task, which computations to perform first, and in what order.**  
Do not follow any fixed step-by-step recipe.

---

## Data

**File:** `epidemic_data.csv`  
**Columns:**

| Column        | Type    | Description                                       |
|---------------|---------|---------------------------------------------------|
| `day`         | int     | Simulation day (0-indexed, consecutive)           |
| `susceptible` | float   | Number of susceptible individuals on that day     |
| `infected`    | float   | Number of infected (active) individuals on that day |
| `recovered`   | float   | Number of recovered individuals on that day       |
| `population`  | int     | Total closed population (constant across rows)    |

The answer **cannot** be produced without reading and processing this file. The dataset contains 151 rows (days 0–150) with mild observational noise superimposed on true SIR dynamics.

---

## SIR Model Reference

The continuous SIR system is:

```
dS/dt = -β · S · I / N
dI/dt =  β · S · I / N  −  γ · I
dR/dt =  γ · I
```

Where:
- `N` = total (constant) population  
- `β` (beta) = transmission rate (contacts × probability per day)  
- `γ` (gamma) = recovery rate (1/mean infectious period)  
- Basic reproduction number: **R₀ = β / γ**

---

## Required Variables

You **must** produce and retain all of the following variables with the exact names and types listed.

### Core Data Variables

| Variable   | Type              | Description                                            |
|------------|-------------------|--------------------------------------------------------|
| `df_raw`   | `pandas.DataFrame` | Raw data loaded directly from `epidemic_data.csv`     |
| `df_clean` | `pandas.DataFrame` | Validated, cleaned data (no NaNs, no negative compartments) |
| `N_pop`    | `int`             | Total population extracted from the dataset            |
| `S0`       | `float`           | Initial susceptible count (day 0)                      |
| `I0`       | `float`           | Initial infected count (day 0)                         |
| `R0_init`  | `float`           | Initial recovered count (day 0)                        |

### Estimated Parameters

| Variable    | Type              | Description                                           |
|-------------|-------------------|-------------------------------------------------------|
| `beta_opt`  | `float`           | Optimised transmission rate β                         |
| `gamma_opt` | `float`           | Optimised recovery rate γ                             |
| `R0_number` | `float`           | Basic reproduction number = `beta_opt / gamma_opt`    |

### Simulation Outputs

| Variable    | Type                      | Description                                                        |
|-------------|---------------------------|--------------------------------------------------------------------|
| `t_sim`     | `np.ndarray` shape `(T,)` | Time grid spanning [0, 150] with reasonable resolution (you choose T) |
| `sir_sim`   | `np.ndarray` shape `(T, 3)` | Simulated trajectories; columns order: [S, I, R]                 |

### Epidemic Milestones

| Variable      | Type              | Description                                                |
|---------------|-------------------|------------------------------------------------------------|
| `t_peak_idx`  | `int`             | Index into `t_sim` at which simulated `I` is maximum       |
| `t_peak_day`  | `float`           | Day value `t_sim[t_peak_idx]`                              |
| `I_peak`      | `float`           | Peak infected count `sir_sim[t_peak_idx, 1]`               |

### Goodness-of-Fit Metrics

| Variable       | Type    | Description                                                              |
|----------------|---------|--------------------------------------------------------------------------|
| `mse_infected` | `float` | Mean squared error between simulated I and observed `df_clean['infected']` evaluated on the data time grid |
| `mse_recovered`| `float` | Mean squared error between simulated R and observed `df_clean['recovered']` on the same grid               |

### Validation Dictionary

| Variable       | Type               | Description                                         |
|----------------|--------------------|-----------------------------------------------------|
| `debug_checks` | `dict[str, bool]`  | Intermediate sanity checks (see keys below)         |

`debug_checks` **must** contain at least the following keys (all values are `bool`):

| Key                   | Meaning                                                                           |
|-----------------------|-----------------------------------------------------------------------------------|
| `"data_loaded"`       | `df_raw` has ≥ 50 rows and exactly 5 columns                                      |
| `"data_clean"`        | `df_clean` has no NaN values and all compartment columns are non-negative         |
| `"N_consistent"`      | The `population` column is constant across all rows                               |
| `"SIR_conservation"`  | For every row, `|S + I + R − N| / N < 0.01`                                      |
| `"beta_positive"`     | `beta_opt > 0`                                                                    |
| `"gamma_positive"`    | `gamma_opt > 0`                                                                   |
| `"R0_gt_1"`           | `R0_number > 1.0` (epidemic threshold)                                            |
| `"sim_finite"`        | All values in `sir_sim` are finite (no NaN or Inf)                                |
| `"mse_below_threshold"` | Both `mse_infected < 1e10` and `mse_recovered < 1e10`                          |

You may add additional keys to `debug_checks` if useful.

### Final Output

| Variable       | Type   | Description                                |
|----------------|--------|--------------------------------------------|
| `final_output` | `dict` | JSON-serialisable summary (schema below)   |

`final_output` **must** conform exactly to the following schema:

```json
{
  "beta_opt":      <float>,
  "gamma_opt":     <float>,
  "R0_number":     <float>,
  "t_peak_day":    <float>,
  "I_peak":        <float>,
  "mse_infected":  <float>,
  "mse_recovered": <float>,
  "debug_checks": {
    "data_loaded":          <bool>,
    "data_clean":           <bool>,
    "N_consistent":         <bool>,
    "SIR_conservation":     <bool>,
    "beta_positive":        <bool>,
    "gamma_positive":       <bool>,
    "R0_gt_1":              <bool>,
    "sim_finite":           <bool>,
    "mse_below_threshold":  <bool>
  }
}
```

The final cell of your solution must print this dictionary as a formatted JSON string using:

```python
import json
print(json.dumps(final_output, indent=2))
```

---

## Intermediate Validation Requirement

After every major computational stage you must capture the result into the named variable above **and** verify it before proceeding. Specifically:

- After loading: inspect `df_raw.shape` and `df_raw.dtypes`.
- After cleaning: confirm `df_clean` has no nulls and satisfies `debug_checks["data_clean"]`.
- After parameter estimation: confirm `beta_opt > 0` and `gamma_opt > 0` before simulating.
- After simulation: confirm `sir_sim` is finite before computing milestones.

If any check fails, record `False` for the corresponding key in `debug_checks` and handle the failure gracefully (do not crash).

---

## Constraints and Safety Rules

- Do **not** delete or overwrite `epidemic_data.csv`.
- Do **not** hard-code the true parameter values; they must be discovered from the data.
- All floating-point results stored in `final_output` must be plain Python `float` (not `np.float64`).
- The simulation time grid `t_sim` must span at least `[0, 150]`.
- `sir_sim` column order must be `[S, I, R]`.

---

## Success Criteria

### Final Result

| Criterion                              | Acceptable range                    |
|----------------------------------------|-------------------------------------|
| `beta_opt`                             | Within ±0.08 of the true value      |
| `gamma_opt`                            | Within ±0.04 of the true value      |
| `R0_number`                            | Within ±0.8 of the true value (3.0) |
| `t_peak_day`                           | Within ±5 days of the true peak     |
| All `debug_checks` values              | All `True`                          |
| `final_output` is JSON-serialisable    | `json.dumps(final_output)` succeeds |

### Intermediate States

| Stage                            | Verification                              |
|----------------------------------|-------------------------------------------|
| Data loaded                      | `df_raw.shape[0] >= 50`                   |
| Compartments non-negative        | `(df_clean[['susceptible','infected','recovered']] >= 0).all().all()` |
| Parameters estimated             | `beta_opt > 0 and gamma_opt > 0`          |
| Simulation valid                 | `np.all(np.isfinite(sir_sim))`            |
| Fit quality acceptable           | `mse_infected < 1e10`                     |

---

*This benchmark is designed to require multi-step agentic reasoning: file inspection, numerical optimisation, ODE simulation, intermediate state verification, and structured output generation. It cannot be solved by a single isolated LLM call.*
