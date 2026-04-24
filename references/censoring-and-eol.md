# Censoring and End-of-Life Guidance

## Core Definitions

**Failure:** A device is failed when it meets the study's declared failure or end-of-life criterion at an observed lifetime. Failure can mean functional loss, safety limit violation, parametric drift beyond threshold, or another explicitly justified condition.

**Suspension:** A device is suspended when testing stops before it reaches the failure/EoL criterion. Suspension is common when the experiment ends at a fixed duration, samples are removed for unrelated reasons, or the device remains operational at the final checkpoint.

**Right censoring:** A lifetime observation is right-censored when the true failure time is greater than the last observed test time. The device has survived at least to the censoring time, but its eventual failure time is unknown.

**Ambiguous end-of-test case:** A sample is ambiguous when the final status cannot be classified without an assumption. Examples include missing final measurement, unclear threshold crossing between checkpoints, test interruption, sample damage unrelated to the intended stress, or inconsistent failure criteria.

## Handling Devices That Do Not Fail Before Test End

Treat non-failed devices as right-censored at their last valid observation time. Their data still matter: they show survival up to that exposure and should inform reliability estimates.

Do not drop suspended samples without justification. Dropping them usually biases the analysis toward shorter life because survival information is discarded.

Do not relabel suspended samples as failures at the final test duration. That treats "survived until test stop" as "failed at test stop," which changes the physics and biases fitted distributions.

For each sample, keep:

- Sample ID.
- Stress condition.
- Lifetime or censoring time.
- Event indicator: failed or censored.
- Failure/EoL mode or threshold if failed.
- Notes for ambiguity, interruption, or measurement gaps.

## Why Non-Failed Samples Should Not Automatically Become Failures

Non-failed samples have unknown future failure times. Assigning failure at the end of the experiment falsely asserts that failure occurred at that time. This can:

- Underestimate characteristic life and quantile life.
- Distort Weibull shape.
- Inflate apparent failure probability.
- Misrepresent stronger conditions or more robust devices.
- Create false comparisons across stress groups with different test durations.

Use censoring-aware methods instead.

## EoL Criteria in Power-Device Studies

An EoL criterion should define what parameter is monitored, what threshold is used, how crossing is detected, and why the threshold matters.

Common EoL criteria include:

- Increase in on-state resistance such as RDS(on) by a specified percentage.
- Shift in threshold voltage beyond a limit.
- Increase in leakage current beyond a limit.
- Change in VCE(sat), thermal resistance, or other module-level indicators.
- Functional failure such as inability to switch, short circuit, open circuit, or safety-limit violation.

The criterion should be tied to one or more of:

- Application requirement.
- Device datasheet or standard.
- Prior literature with comparable devices and tests.
- Physical degradation mechanism.
- Measurement repeatability and noise floor.

## Common Threshold-Setting Mistakes

- Using a convenient percentage threshold without explaining why it represents EoL.
- Mixing different EoL criteria across conditions without stating it.
- Treating a parametric threshold as the same as catastrophic functional failure.
- Ignoring measurement noise near the threshold.
- Reporting threshold crossing as exact when measurements are only available at sparse checkpoints.
- Changing the criterion after seeing the data without disclosure.
- Pooling devices with different dominant failure modes under one threshold-defined failure label.

## Ambiguous Threshold Crossings

If a device crosses a threshold between offline checkpoints, the exact failure time is not observed. Options include:

- Use the first checkpoint at which the threshold is exceeded as a conservative observed failure time.
- Use interval-censoring methods if available.
- Perform sensitivity analysis using the previous checkpoint, midpoint, and first-exceedance checkpoint.

State the chosen convention clearly.

## Reporting EoL Decisions in Papers

Report:

- The measured degradation or failure indicator.
- The threshold value and direction of crossing.
- The measurement interval and instrumentation context.
- Whether failure time is exact, checkpoint-based, or interval-censored.
- The number of failed, suspended, and ambiguous samples per condition.
- The rationale for the EoL criterion.
- Any sensitivity analysis for alternative thresholds.

Use wording such as:

"Devices that did not reach the EoL threshold before test termination were treated as right-censored at their final accumulated cycle count. This preserves survival information and avoids treating administrative test termination as device failure."
