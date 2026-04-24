# Reliability Quantities

## Reliability Function R(t)

`R(t)` is the probability that a device survives beyond time, cycle count, or exposure level `t`.

Interpretation:

- `R(t) = P(T > t)`, where `T` is lifetime.
- In cycle-based tests, `t` may be power cycles, thermal cycles, switching cycles, or another exposure metric.
- Reliability estimates should specify the stress condition and EoL criterion.

## Unreliability F(t)

`F(t)` is the cumulative probability of failure by `t`.

Interpretation:

- `F(t) = P(T <= t)`.
- For continuous lifetime models, `F(t) = 1 - R(t)`.
- `F(t)` is often easier to communicate as "fraction expected to reach EoL by this cycle count" when the model and assumptions are clear.

## Probability Density f(t)

`f(t)` is the lifetime probability density. It describes how probability mass is distributed over lifetime, not the probability of failing exactly at one instant.

In engineering reports, `f(t)` is usually less directly useful than `R(t)`, `F(t)`, quantile life, or hazard unless the user is explaining the fitted distribution.

## Hazard Rate / Failure Rate h(t)

`h(t)` is the instantaneous conditional failure rate at exposure `t`, given survival up to `t`.

Interpretation:

- `h(t) = f(t) / R(t)` for continuous models.
- Increasing hazard can be compatible with wear-out.
- Constant hazard is the exponential-model assumption.
- Decreasing hazard can reflect early weak-sample effects or mixed populations, but needs evidence.

Be cautious with hazard-rate interpretation in small datasets. The apparent hazard trend is often driven by model assumptions rather than direct evidence.

## Cumulative Hazard

Cumulative hazard summarizes accumulated risk over exposure. It is useful in diagnostics and model fitting, especially for Weibull analysis and survival-analysis methods.

Engineering audiences usually need cumulative hazard only when discussing model diagnostics or statistical method details.

## Weibull Characteristic Life

For a two-parameter Weibull model, characteristic life is the scale parameter. It is the exposure at which unreliability is approximately 63.2%, so reliability is approximately 36.8%.

Do not confuse characteristic life with mean life, median life, or guaranteed life.

## Median Life

Median life is the exposure at which `R(t) = 0.5` and `F(t) = 0.5`.

It is often more intuitive than characteristic life because half the modeled population has reached EoL by this point.

## B10 Life

B10 life is the exposure at which 10% of the population is expected to fail or reach EoL:

- `F(t) = 0.10`
- `R(t) = 0.90`

B10 is often highly relevant in reliability engineering because it describes early-life risk and conservative design margins. It can have wide uncertainty with small or censored datasets.

## MTTF / Mean Life

MTTF is the expected lifetime under the fitted distribution. It can be useful, but it is not always the best quantity for power-device reliability discussions.

Use MTTF cautiously when:

- The fitted distribution tail is uncertain.
- The model extrapolates far beyond observed data.
- The dataset is small or heavily censored.
- The engineering concern is early failures or warranty-style quantiles.

Quantile lives such as B10 and median life are often more informative than MTTF for power-device aging studies.

## Confidence Intervals

Report uncertainty when estimating fitted parameters, reliability at target exposure, or quantile life. Censoring and small sample size often make confidence intervals wide.

If formal intervals are unavailable, state uncertainty qualitatively and avoid precise claims.

## Practical Notes for Power-Device Lifetime Experiments

- Always tie reliability quantities to the stress condition and EoL criterion.
- Use the same lifetime unit across samples before fitting.
- Do not compare B10 or characteristic life across conditions if EoL criteria differ.
- Avoid hazard-rate claims when there are too few failures.
- Treat checkpoint-based threshold crossing as approximate unless interval-censoring methods are used.
- For accelerated tests, distinguish test-condition reliability from field-use reliability unless an acceleration model is justified.
