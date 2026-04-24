# Analysis Checklist

## Data-Preparation Checklist

- Confirm one row per device or sample.
- Include sample ID, device type, package/module type, and stress condition.
- Include lifetime or last observation time.
- Include event indicator: failed, censored, or ambiguous.
- Include failure/EoL indicator and threshold.
- Include measurement checkpoint schedule if degradation histories are used.
- Preserve raw measurements separately from derived EoL labels.

## Unit Consistency and Grouping Checks

- Verify lifetime units: hours, cycles, switching count, dose, or equivalent exposure.
- Do not mix time and cycle count without a conversion rationale.
- Confirm cycle definitions are consistent across active/passive power cycling or thermal cycling.
- Check that stress-condition labels are complete.
- Separate groups by stress condition before fitting.
- Avoid pooling unless stress equivalence and common failure mechanism are justified.

## Stress-Condition Separation

For each condition, report:

- Number of tested samples.
- Number of failures.
- Number of right-censored samples.
- Number of ambiguous samples.
- Test termination rule.
- EoL criterion.
- Dominant observed failure modes if known.

When comparing conditions, use common target exposure points where possible.

## Failure / Censoring Labeling Checks

- Failed means EoL criterion was met.
- Right-censored means no EoL before final valid observation.
- Ambiguous means classification needs an assumption.
- Do not assign failure at test end to all non-failed devices.
- Do not discard censored samples without explaining why.
- Record test interruptions separately from device failures.

## Plotting and Diagnostic Suggestions

Use plots to reveal structure before making distribution claims:

- Event/censoring timeline by sample.
- Histogram or dot plot of failure and censoring times.
- Kaplan-Meier or nonparametric survival curve if enough samples exist.
- Weibull probability plot for candidate Weibull fit.
- Lognormal probability plot for candidate lognormal fit.
- Fitted reliability curves by condition.
- Degradation trajectories with EoL threshold line when checkpoint data exist.

Mark censored observations visually.

## Model-Fitting Suggestions

- Use censoring-aware estimation rather than treating censored values as failures.
- Fit each stress group separately unless pooling is justified.
- Compare Weibull and lognormal models when enough failures exist.
- Use exponential only as a justified baseline, not a default.
- Report parameter estimates with uncertainty when possible.
- Avoid extrapolating far beyond observed failure/censoring times.

## Cross-Condition Comparison Cautions

- Differences in test duration can create different censoring patterns.
- Stronger stress may produce more failures and narrower uncertainty, but this does not automatically prove acceleration behavior.
- Failure modes must be comparable before fitting a shared acceleration trend.
- EoL thresholds must be consistent or explicitly adjusted.
- Do not compare raw cycle counts when stress profiles differ substantially unless an equivalent damage metric is justified.

## Reporting Checklist for Papers and Reports

- State the device type and test scenario.
- Define stress conditions and lifetime axis.
- Define EoL/failure criterion and rationale.
- Report failures, censored samples, and ambiguous samples by condition.
- State how censored samples were handled.
- Name candidate models and justify final model choice.
- Report key quantities: fitted parameters, reliability at target exposure, median life, B10 life, characteristic life, or MTTF as appropriate.
- Include uncertainty or confidence interval discussion.
- Describe limitations from sample size, censoring, threshold choice, and extrapolation.
- Keep any prognostics or AI transition as a future-work bridge unless directly analyzed.
