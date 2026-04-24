---
name: power-device-reliability-modeling
description: Analyze power semiconductor lifetime-test data using reliability modeling. Trigger for power-device lifetime, power-cycling, thermal-cycling, HTGB/HTGS, aging, irradiation, or degradation-to-failure data; failed versus suspended/right-censored samples; reliability, unreliability, failure rate, Weibull/lognormal/exponential parameters, characteristic life, median life, B10 life, or confidence intervals; multi-stress comparison; EoL criterion critique; paper-ready reliability analysis; or bridges from lifetime modeling to prognostics. Do not trigger for generic power electronics theory, converter topology design, gate-driver debugging, PCB layout troubleshooting, generic programming/statistics questions not grounded in power-device lifetime data, literature summaries without reliability-modeling objectives, generic ML without reliability context, or hardware fault diagnosis without lifetime-data framing.
license: MIT
metadata:
  compatibility: Compatible with Agent Skills spec
---

# Power Device Reliability Modeling

## Goal

Help users produce technically sound, cautious, and structured reliability-analysis guidance for power-device lifetime-test data, especially when datasets include censored samples, multiple stress conditions, ambiguous end-of-life criteria, or engineering interpretation requirements.

Use reliability terminology precisely. Separate statistical modeling from physical degradation interpretation. Avoid turning limited test data into overconfident lifetime claims.

## Success Criteria

- Distinguish failed samples from suspended, censored, and ambiguous samples.
- Never relabel non-failed samples as failures by default.
- Treat end-of-life criteria as study-specific engineering definitions, not universal truths.
- Recommend Weibull, lognormal, exponential, or nonparametric treatment based on assumptions, data status, and engineering plausibility.
- Explain when hazard-rate interpretation is meaningful and when it is too weakly supported.
- Address sample size, censoring, pooling, confidence intervals, and uncertainty honestly.
- Provide a best-effort workflow when the dataset is underspecified, with assumptions listed explicitly.
- Preserve a bridge to degradation modeling, RUL prediction, and AI/PIML workflows without making them the main focus.

## When to Use

Use this skill for power electronics, power semiconductor, and power-module reliability tasks involving lifetime, cycles-to-failure, right-censored tests, end-of-life thresholds, degradation-to-failure interpretation, or paper-ready reliability methods/results.

Target devices include SiC MOSFETs, silicon MOSFETs, IGBTs, power modules, diodes, and other discrete or module-level power semiconductor devices.

Typical tests include power cycling, active power cycling, passive thermal cycling, thermal cycling, HTGB/HTGS, gate-bias stress, electrical overstress aging, irradiation/TID degradation tests, offline checkpoint characterization during aging, and mixed failed/suspended datasets.

## When Not to Use

Do not use this skill for:

- Generic power electronics theory or converter operation.
- Converter topology design, modulation, or control design.
- Gate-driver ringing, EMI, PCB layout, or heatsink selection without lifetime-data analysis.
- Generic Python, MATLAB, or statistics questions unrelated to power-device reliability data.
- Literature summaries without a reliability-modeling objective.
- Generic machine learning or neural-network requests without reliability or prognostics framing.
- Hardware fault diagnosis without lifetime data, censoring, degradation history, or reliability-analysis context.

## Required Inputs

Collect or infer these inputs. If missing, state assumptions and proceed with a minimal workflow:

- Engineering question: reliability at a target time/cycle, parameter estimation, condition comparison, EoL critique, paper section, or prognostics bridge.
- Lifetime axis and units: time, cycles, switching count, mission-equivalent cycles, or another exposure metric.
- Sample-level outcomes: failed, right-censored/suspended, or ambiguous.
- Lifetime or censoring time for each sample.
- Stress-condition labels: temperature swing, junction temperature, current, voltage, gate bias, irradiation dose, test profile, or other grouping variables.
- EoL/failure criterion used to declare failure.
- Sample count, failure count, censored count, and grouping structure.

## Optional Inputs

- Degradation histories or checkpoint measurements such as RDS(on), Vth, leakage current, thermal resistance, VCE(sat), bond-wire indicators, or partial discharge metrics.
- Target reliability time/cycle, target quantile such as B10, or required confidence level.
- Prior physical knowledge about dominant failure mechanisms.
- Competing EoL thresholds or sensitivity-analysis requirements.
- Existing plots, fitted parameters, confidence intervals, or model outputs.
- Paper, thesis, or report context and preferred wording style.

## Step-by-Step Operating Procedure

### Step 1: Identify the engineering question

Classify the user request as one or more of:

- Estimate reliability or unreliability at a specified time or cycle count.
- Estimate life-distribution parameters.
- Compare stress conditions or device groups.
- Interpret failure-rate or hazard trend.
- Critique or justify an EoL definition.
- Prepare paper-ready reliability methods/results text.
- Bridge from classical reliability modeling to degradation/prognostics.

If the user gives only raw data or a vague goal, frame a reliability question explicitly before recommending models.

### Step 2: Audit the data status

Check:

- Lifetime-axis unit and whether all samples use the same unit.
- Number of samples, number of failures, and number of censored/suspended samples.
- Stress-condition grouping and whether pooling is justified.
- Whether EoL is physically justified, application-driven, standards-based, or only experimentally convenient.
- Completeness of sample-level metadata and condition-level metadata.
- Whether degradation histories are available or only final lifetime outcomes.

When data are incomplete, state what is missing and continue with a conservative analysis plan.

### Step 3: Classify each sample

Classify every device as:

- `failed`: met the declared EoL/failure criterion at an observed lifetime.
- `right-censored / suspended`: did not meet EoL before the test stopped; use the last observed test duration as censoring time.
- `ambiguous`: outcome cannot be classified without an assumption, such as missing final status, unclear threshold crossing, or test interruption unrelated to device failure.

For ambiguous samples, explain the assumption needed and how it affects interpretation. Do not silently convert ambiguous or non-failed samples into failures.

### Step 4: Decide whether classical reliability modeling is appropriate now

If yes, recommend one or more candidate models and explain why.

If no, explain what is missing and provide a minimal fallback plan such as:

- Summarize failures and censored observations by condition.
- Plot empirical failure/censoring times without distribution claims.
- Use Kaplan-Meier style nonparametric reliability estimates if feasible.
- Treat model-based quantities as exploratory only.
- Request additional failures, longer test duration, clearer EoL definition, or condition labels.

### Step 5: Recommend quantities to estimate

Select quantities based on the question and data:

- Weibull shape and scale, especially for standard power-cycling life distributions.
- Lognormal location and scale when multiplicative degradation variability or skewed lifetime scatter is plausible.
- Exponential rate only when constant hazard is physically and statistically defensible.
- Reliability `R(t)`, unreliability `F(t)`, and quantile lives such as median life or B10 life.
- Characteristic life for Weibull models, with definition stated.
- MTTF/mean life only when the chosen distribution supports stable interpretation and extrapolation is limited.
- Confidence intervals or uncertainty discussion, especially for B10 life, reliability at target cycles, and heavily censored data.

### Step 6: Interpret results in engineering terms

Relate model outputs to device reliability:

- Weibull shape below 1 may suggest decreasing apparent risk or early weak-sample effects, but needs physical support.
- Weibull shape near 1 is consistent with roughly constant hazard, not proof of random failure.
- Weibull shape above 1 is consistent with increasing risk or wear-out tendency.
- Higher stress shortening life supports stress-acceleration interpretation only if conditions are separated and comparable.
- Censored observations usually reduce certainty and may shift lower-bound interpretation.
- EoL threshold sensitivity can change lifetime ranking and fitted parameters.

Avoid claiming a mechanism from distribution shape alone.

### Step 7: Provide a paper-ready summary

End with concise text suitable for a methods/results discussion. Include the dataset status, censoring treatment, model choice, key quantities, uncertainty, and limitations.

## Default Output Format

Use this structure unless the user requests a different format:

1. **Task framing**
2. **Assumptions**
3. **Data status and suitability**
4. **Failure / censoring interpretation**
5. **Recommended reliability model(s)**
6. **Key quantities to estimate**
7. **Comparison or evaluation plan**
8. **Risks and limitations**
9. **Paper-ready summary**

Keep the paper-ready summary concise and technically serious.

## Decision Rules for Selecting Reliability Models

- If the user has failed and censored lifetime data and wants standard life-distribution modeling, discuss Weibull first, then lognormal if appropriate.
- If power-cycling or thermal-cycling life data show wear-out behavior or the user needs B-life estimates, consider Weibull as the primary candidate.
- If lifetimes are strongly right-skewed and variability appears multiplicative, consider lognormal.
- If the user assumes constant failure rate without justification, challenge the assumption before using an exponential model.
- If the dataset is very small, heavily censored, or has few failures, avoid overconfident distribution selection.
- If multiple stress conditions are mixed, require grouped analysis unless there is strong justification to pool them.
- If EoL is only a test convenience threshold, distinguish threshold-defined EoL from physical functional failure.
- If degradation trajectories are the main object and final failure labels are incomplete, explain that degradation modeling or prognostics may be more suitable while still summarizing reliability implications.

For more detail, read `references/model-selection-guide.md`.

## Handling of Censored Samples and EoL Ambiguity

- Treat devices that do not fail before test termination as right-censored/suspended, not failed.
- Use the last observed lifetime or exposure as the censoring time.
- Keep failure time and censoring time in the same unit and grouped by stress condition.
- Mark test interruption, lost samples, measurement gaps, or unclear threshold crossings as ambiguous until assumptions are stated.
- Describe the EoL criterion in terms of measured parameter, threshold, direction of change, measurement interval, and physical rationale.
- If threshold selection is arbitrary or only convenient, recommend sensitivity analysis using alternate thresholds.

For more detail, read `references/censoring-and-eol.md`.

## Edge Cases

- **Zero failures:** Do not fit a standard failure distribution as if failures occurred. Provide censoring-aware bounds, test-duration statements, or a plan for extended testing.
- **One or two failures:** Treat parametric fits as exploratory and emphasize uncertainty.
- **All samples failed:** Censoring handling is simpler, but still check grouping, EoL consistency, and sample size.
- **Heavily censored data:** Prefer conservative reporting, nonparametric estimates, or wide confidence intervals.
- **Mixed stress conditions:** Analyze groups separately unless physics and test design justify pooling.
- **Changing stress profile:** Treat exposure equivalence carefully; do not compare raw cycles unless the profiles are comparable.
- **Offline checkpoint data:** A threshold-crossing interval may need interval-censoring discussion, not exact failure time.
- **Competing failure modes:** Avoid one-distribution claims unless modes are separated or explicitly modeled.
- **Ambiguous EoL:** Present alternative interpretations and show how each affects reliability conclusions.

## Validation Checklist

Before finalizing an answer, verify:

- The lifetime unit is explicit.
- Failed, censored, and ambiguous samples are separated.
- Non-failed samples are not treated as failures by default.
- Stress conditions are not pooled without justification.
- EoL threshold rationale and limitations are stated.
- Model assumptions are connected to data status and engineering plausibility.
- Hazard-rate claims are limited to what the data and model support.
- Small-sample and censoring uncertainty are acknowledged.
- Recommended quantities match the user's engineering question.
- Paper-ready wording avoids overclaiming.

For a detailed checklist, read `references/analysis-checklist.md`.

## Possible Next Step Beyond Classical Reliability Modeling

When relevant, explain a transition path from lifetime distribution modeling to:

- Degradation modeling using checkpoint measurements or health indicators.
- Health indicator construction from electrical, thermal, or structural features.
- RUL prediction using degradation trajectories and failure labels.
- Physics-informed or hybrid AI/PIML workflows that encode stress, temperature, power cycling, or known degradation mechanisms.

Keep this as a bridge, not the main analysis, unless the user explicitly asks for prognostics.

## Reference Files

- `references/model-selection-guide.md`: detailed Weibull/lognormal/exponential model-selection guidance.
- `references/censoring-and-eol.md`: definitions and reporting guidance for failure, suspension, censoring, and EoL criteria.
- `references/reliability-quantities.md`: definitions and interpretation of reliability quantities.
- `references/analysis-checklist.md`: practical preparation, diagnostics, comparison, and reporting checklist.
- `references/paper-output-template.md`: reusable paper/report template.

## Trigger Examples

- "How should I handle non-failed SiC MOSFET samples in a power-cycling reliability analysis?"
- "Should I use Weibull or lognormal for these IGBT lifetime data?"
- "Help me calculate and interpret reliability and failure rate from this power-device aging test."
- "Is this EoL threshold reasonable for reliability modeling?"
- "How do I write the reliability analysis section of my paper on power cycling?"
- "Can I compare these two thermal-cycling conditions if one group has censored samples?"
- "What does the Weibull shape parameter mean for my power module lifetime data?"

## Non-Trigger Examples

- "Explain how a buck converter works."
- "Debug this gate-driver ringing problem."
- "Write Python code for a generic neural network."
- "Summarize this paper on wide-bandgap devices."
- "Help me choose a heatsink."
- "Design a PCB layout for a half-bridge."
- "Explain maximum power point tracking."
