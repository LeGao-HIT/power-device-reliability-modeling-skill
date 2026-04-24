# Paper Output Template

## Problem Setup

This study evaluates the lifetime behavior of [device type] under [test scenario] using reliability analysis of [time/cycle/exposure]-to-failure data. The reliability objective is to [estimate reliability at target exposure / estimate life-distribution parameters / compare stress conditions / evaluate EoL threshold sensitivity].

## Device and Test Conditions

The tested devices were [SiC MOSFET / silicon MOSFET / IGBT / power module / other], operated under [stress condition details]. The lifetime axis was defined as [hours/cycles/switching count/dose/equivalent exposure]. Samples were grouped by [temperature swing/current/voltage/gate bias/irradiation dose/test profile].

## Failure Criterion / EoL Criterion

Failure or end-of-life was defined as [measured parameter] reaching [threshold] relative to [initial value / absolute limit / standard]. This criterion was selected because [application requirement / prior literature / physical degradation rationale / measurement constraint]. Devices that did not reach this criterion before test termination were not treated as failures.

## Data Summary and Censoring Status

For each stress condition, the dataset contains [number] tested samples, [number] observed failures, [number] right-censored/suspended samples, and [number] ambiguous samples. Right-censored samples were assigned censoring times equal to their final valid test exposure. Ambiguous cases were handled by [assumption or exclusion/sensitivity rule].

## Reliability Model Selection

Candidate lifetime models included [Weibull/lognormal/exponential/nonparametric]. The [selected model] was used because [engineering and statistical rationale]. The exponential model was [used/not used] because [constant-hazard justification or lack thereof]. Model interpretation was limited by [sample size/censoring/threshold uncertainty].

## Parameter Estimation and Key Quantities

The estimated quantities were [Weibull shape and scale / lognormal parameters / reliability at target exposure / B10 life / median life / characteristic life / MTTF]. Censored observations were included using [censoring-aware fitting method if known]. Confidence intervals or uncertainty bounds were [reported qualitatively/estimated using method].

## Comparison Across Conditions

Reliability was compared across [stress conditions] using [common exposure point / life quantile / fitted distribution parameters / nonparametric survival estimates]. Conditions were analyzed separately because stress level, failure mechanism, and censoring pattern can affect lifetime distributions. Pooling was [not performed / performed with justification].

## Main Findings

The analysis indicates that [main reliability finding]. The fitted results suggest [wear-out trend / approximately constant risk / strong threshold sensitivity / higher stress reducing life], subject to the limitations of the dataset. The presence of censored samples [increased uncertainty / provided survival evidence beyond test duration].

## Limitations

The conclusions are limited by [small sample size / few observed failures / heavy censoring / ambiguous EoL threshold / sparse checkpoints / possible competing failure modes / extrapolation beyond observed data]. Distribution parameters should therefore be interpreted as [engineering estimates / exploratory approximations] rather than definitive population descriptors.

## Possible Transition to Prognostics / Data-Driven Modeling

If degradation trajectories are available, the next step beyond classical lifetime distribution modeling is to construct health indicators from [RDS(on)/Vth/leakage/thermal resistance/VCE(sat)/other measurements], model degradation progression, and estimate remaining useful life. Physics-informed or hybrid data-driven models may be considered when sample histories, stress variables, and failure labels are sufficient, but they should preserve the same failure/censoring discipline used in the reliability analysis.
