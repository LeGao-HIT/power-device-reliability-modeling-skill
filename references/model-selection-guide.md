# Model Selection Guide

## Choosing Weibull, Lognormal, or Exponential Models

Select a reliability model by combining data evidence, censoring status, physical plausibility, and the engineering question. Do not choose a distribution only because it gives the highest visual fit quality on a small dataset.

For power-device lifetime studies, Weibull and lognormal models are often more useful starting points than exponential models. Exponential modeling is narrow because it assumes constant hazard. Constant hazard is rarely a safe default for aging, cycling, or degradation-driven tests.

## Weibull Model

The Weibull model is common for power-cycling, thermal-cycling, and wear-out-oriented lifetime data.

It is useful when the user needs:

- Shape parameter interpretation.
- Characteristic life.
- B-life estimates such as B10.
- A flexible hazard trend.
- Standard life-distribution analysis with failed and right-censored samples.

The Weibull shape parameter controls hazard behavior:

- Shape less than 1: decreasing hazard, sometimes associated with early weak-sample removal or infant-mortality effects.
- Shape near 1: approximately constant hazard, mathematically similar to exponential behavior.
- Shape greater than 1: increasing hazard, often compatible with wear-out or accumulated degradation.

Do not claim a physical failure mechanism from the Weibull shape alone. The shape parameter should be interpreted with test physics, failure analysis, degradation measurements, and sample size.

## Lognormal Model

The lognormal model is useful when lifetime scatter appears multiplicative or strongly right-skewed. It can be plausible for degradation processes governed by many multiplicative variations such as material properties, assembly variability, local thermal paths, or stress concentration.

Lognormal hazard behavior is not monotonic for all time: it can rise and then eventually decline. This late decline may be a mathematical artifact rather than a physically meaningful reduction in risk. Be cautious when interpreting lognormal hazard far beyond the observed data.

Use lognormal modeling when:

- The log-lifetime distribution looks approximately symmetric.
- Weibull probability plotting shows systematic curvature but lognormal plotting is more plausible.
- The engineering question focuses on quantile life rather than a simple monotonic hazard trend.

## Exponential Model

The exponential model assumes constant hazard. It has one rate parameter and no aging trend.

Use it only when:

- Constant failure rate is physically plausible.
- The test is not primarily degradation-to-wear-out.
- The data do not support a trend and the user explicitly needs a simple baseline model.
- There is enough reason to treat failures as memoryless over the modeled interval.

Challenge exponential assumptions for power cycling, thermal cycling, gate-bias aging, irradiation degradation, and EoL-threshold studies because these tests often involve accumulated damage or parameter drift.

## Hazard-Rate Compatibility

- Weibull: compatible with decreasing, constant, or increasing hazard depending on shape.
- Exponential: compatible only with constant hazard.
- Lognormal: can imply non-monotonic hazard; use caution for physical hazard interpretation.

Hazard-rate interpretation is meaningful only when:

- The fitted model is appropriate.
- There are enough failures to support trend inference.
- Censoring is handled correctly.
- Stress conditions are not improperly pooled.
- The modeled time range stays close to observed data.

With small datasets, report hazard trends qualitatively and avoid precise claims.

## Sample Size and Engineering Plausibility

Small power-device lifetime datasets are common because tests are expensive and slow. Small datasets can still support useful engineering discussion, but they rarely support strong distribution claims.

Guidance:

- Zero failures: do not fit a failure distribution as if failures occurred.
- One or two failures: treat parametric fits as exploratory.
- Few failures with many suspensions: emphasize lower-bound information and uncertainty.
- Moderate failures under one condition: Weibull/lognormal comparison may be reasonable.
- Multiple conditions with few samples per condition: compare cautiously and prioritize test-design transparency.

Engineering plausibility should constrain model selection. A statistically neat fit that contradicts known degradation physics should be treated skeptically.

## Cautions Against Overclaiming Fit Quality

Avoid statements such as "the data prove a Weibull distribution" or "the failure mechanism is confirmed by the Weibull slope" unless supported by strong evidence outside the fit.

Use cautious language:

- "The data are consistent with..."
- "A Weibull model was used as an engineering life-distribution approximation..."
- "Given the limited number of failures, the fitted parameters should be interpreted as exploratory..."
- "The confidence interval is wide because of censoring and sample size..."

Probability plots, likelihood comparison, AIC/BIC, and goodness-of-fit tests are useful diagnostics, but they are weak with very small samples.

## Single-Stress Analysis

For a single stress condition:

- Separate failures and right-censored samples.
- Fit candidate distributions using censoring-aware methods.
- Estimate reliability at target exposure and quantile lives.
- Report uncertainty.
- Interpret parameters in the context of the test profile and EoL criterion.

Avoid extrapolating far beyond observed lifetimes unless the purpose is clearly exploratory.

## Multi-Stress Comparisons

For multiple stress conditions:

- Do not pool conditions by default.
- Fit or summarize each stress group separately.
- Compare life quantiles, characteristic life, median life, and reliability at common exposure points.
- Check whether failure mechanisms and EoL criteria are comparable across conditions.
- Consider acceleration modeling only when stress variables are known, controlled, and physically meaningful.

Pooling is defensible only when the user can justify equivalent stress exposure, common failure mechanism, and compatible lifetime-axis scaling.

## When to Avoid Forcing a Model Choice

Avoid forcing Weibull, lognormal, or exponential selection when:

- There are no failures.
- EoL status is unclear.
- Stress conditions are mixed without labels.
- Failure mechanisms differ across samples.
- Lifetime units are inconsistent.
- Test termination is administrative and most samples are suspended.
- The goal is degradation trajectory prediction rather than lifetime distribution modeling.

In these cases, provide a data-audit plan, nonparametric summary, sensitivity analysis, or transition toward degradation/prognostics methods.
