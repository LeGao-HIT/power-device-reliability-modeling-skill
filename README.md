# Power Device Reliability Modeling Skill

This repository provides an **Agent Skill** for analyzing lifetime-test data from power semiconductor devices using reliability modeling methods.

It is not a Python package or a MATLAB toolbox. It is an instruction-first skill for agents that support the `SKILL.md` pattern. The skill helps an agent give more consistent, technically cautious guidance on lifetime data, failure and suspension handling, reliability model selection, end-of-life criteria, and paper-ready engineering interpretation.

## What This Skill Helps With

Use this skill for tasks such as:

- Assessing whether a power-device lifetime dataset is suitable for reliability analysis
- Handling failed, suspended, right-censored, and ambiguous samples
- Choosing between Weibull, lognormal, exponential, or nonparametric reliability analysis
- Estimating or interpreting reliability `R(t)`, unreliability `F(t)`, failure rate / hazard rate, B10 life, median life, characteristic life, and MTTF
- Analyzing power cycling, thermal cycling, HTGB / HTGS, irradiation, electrical overstress, and aging-test data
- Comparing reliability across multiple stress conditions
- Critiquing or justifying end-of-life / failure criteria
- Writing the reliability-analysis section of a paper, thesis, or technical report
- Bridging from classical lifetime-distribution modeling toward degradation modeling, RUL prediction, or AI / PIML prognostics

Target devices include:

- SiC MOSFETs
- Silicon MOSFETs
- IGBTs
- Power modules
- Other discrete or module-level power semiconductor devices

## What This Skill Is Not For

This skill is not intended for:

- General power electronics theory
- Converter topology design
- Gate-driver ringing or EMI debugging
- PCB layout troubleshooting
- Heatsink selection
- Generic statistics questions not grounded in power-device lifetime data
- Generic machine-learning requests without reliability or prognostics context
- Literature summaries with no reliability-modeling objective

If the task is not about **power-device lifetime data, failure/suspension handling, EoL criteria, reliability modeling, or engineering lifetime interpretation**, this skill is probably not the right tool.

## Repository Structure

```text
power-device-reliability-modeling/
+-- SKILL.md
+-- agents/
|   +-- openai.yaml
+-- references/
    +-- analysis-checklist.md
    +-- censoring-and-eol.md
    +-- model-selection-guide.md
    +-- paper-output-template.md
    +-- reliability-quantities.md
```

`SKILL.md` is the main skill file. The `references/` directory contains focused reference material that an agent can load when more detail is needed.

## Installation

### Option 1: Install Into a Codex Skills Directory

If you use an agent environment that supports Agent Skills, copy or clone this folder into your local skills directory.

Windows PowerShell:

```powershell
mkdir $env:USERPROFILE\.codex\skills -Force
git clone https://github.com/<your-username>/power-device-reliability-modeling.git $env:USERPROFILE\.codex\skills\power-device-reliability-modeling
```

macOS / Linux:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/<your-username>/power-device-reliability-modeling.git ~/.codex/skills/power-device-reliability-modeling
```

Replace `<your-username>` with the actual GitHub user or organization name.

### Option 2: Manual Download

Download the repository as a ZIP file, extract it, and place the full `power-device-reliability-modeling` folder into the skills directory used by your agent.

Keep this structure intact:

```text
power-device-reliability-modeling/SKILL.md
power-device-reliability-modeling/references/
power-device-reliability-modeling/agents/
```

Do not copy only `SKILL.md`; the reference files are part of the skill.

## How to Use

After installation, ask your agent a reliability-analysis question involving power-device lifetime data. You usually do not need to mention the skill explicitly if your agent supports automatic skill triggering.

To force the skill to be used, write:

```text
Use the power-device-reliability-modeling skill to analyze my SiC MOSFET power-cycling lifetime data.
```

or:

```text
Use the power-device-reliability-modeling skill. I have lifetime data from an IGBT accelerated aging test with failed and censored samples.
```

## Recommended Input Format

The best input is a sample-level table. At minimum, include:

| Field | Meaning |
|---|---|
| `sample_id` | Sample or device identifier |
| `device_type` | Device type, such as SiC MOSFET, IGBT, or power module |
| `condition` | Stress condition or test group |
| `lifetime` | Failure time, cycle count, dose, or final observation time |
| `unit` | Unit of the lifetime axis, such as cycles, hours, or krad |
| `status` | `failed`, `censored`, `suspended`, or `ambiguous` |
| `eol_criterion` | End-of-life or failure criterion |
| `notes` | Optional notes on failure mode, interruption, measurement interval, or uncertainty |

Example:

```csv
sample_id,device_type,condition,lifetime,unit,status,eol_criterion
S1,SiC MOSFET,DeltaT=80C,18000,cycles,failed,Rds_on increase >20%
S2,SiC MOSFET,DeltaT=80C,22000,cycles,censored,Rds_on increase >20%
S3,SiC MOSFET,DeltaT=100C,9500,cycles,failed,Rds_on increase >20%
S4,SiC MOSFET,DeltaT=100C,12000,cycles,censored,Rds_on increase >20%
```

If you do not have a complete table, describe the dataset. The skill will first help audit whether the data are ready for reliability modeling.

## Prompt Examples

### Handling Non-Failed Samples

```text
I have SiC MOSFET power-cycling data. Eight samples failed, and four samples did not fail before the test ended. How should I handle the non-failed samples? Can I treat them as failures at the final cycle count?
```

### Weibull vs. Lognormal

```text
Use the power-device-reliability-modeling skill to decide whether Weibull or lognormal modeling is more appropriate for these IGBT cycles-to-failure data. The dataset contains both failed and censored samples. Do not treat censored samples as failures.
```

### Interpreting B10 Life and Characteristic Life

```text
I fitted a Weibull model and obtained shape = 2.1 and scale = 42000 cycles. Explain the meaning of the shape parameter, characteristic life, median life, and B10 life for power-module reliability. Also state the limitations.
```

### Critiquing an EoL Threshold

```text
My paper defines SiC MOSFET EoL as a 20% increase in Rds_on. Is this threshold reasonable for reliability modeling? How should I justify it, and what reviewer concerns should I anticipate?
```

### Comparing Multiple Stress Conditions

```text
I have two active power-cycling conditions: DeltaT = 80C and DeltaT = 100C. The groups have different sample sizes and both include censored samples. Design a reliability comparison plan and explain whether the data can be pooled.
```

### Writing a Paper Section

```text
Write a paper-ready reliability-analysis section for this study: 1200 V SiC MOSFETs, power cycling, EoL defined as Rds_on increase >20%, 12 samples total, 9 failed and 3 right-censored, Weibull model used, B10 life reported.
```

### Bridging to Prognostics

```text
I measured Rds_on, Vth, and leakage current every 1000 cycles and also have final failed/censored labels. Explain how to move from classical Weibull lifetime modeling toward degradation modeling and RUL prediction.
```

## Default Answer Structure

For reliability-analysis tasks, the skill instructs the agent to use this structure unless the user requests something else:

1. Task framing
2. Assumptions
3. Data status and suitability
4. Failure / censoring interpretation
5. Recommended reliability model(s)
6. Key quantities to estimate
7. Comparison or evaluation plan
8. Risks and limitations
9. Paper-ready summary

This structure is designed to prevent common reliability-analysis mistakes, especially around censored samples, EoL criteria, model assumptions, and uncertainty.

## Key Principles

- Non-failed samples should not be treated as failures by default.
- Multiple stress conditions should not be pooled without justification.
- A Weibull shape parameter alone does not prove a physical failure mechanism.
- The exponential model requires a defensible constant-failure-rate assumption.
- EoL thresholds should be justified by physics, application limits, standards, or measurement rationale.
- Small and heavily censored datasets should not be overinterpreted.
- B10 life, median life, characteristic life, and MTTF are different quantities.
- A transition to AI / PIML prognostics still requires clean failure, censoring, and EoL definitions.

## Common Misuse

Poor prompt:

```text
These five devices did not fail, so count them as failures at the last test cycle and fit Weibull.
```

Better prompt:

```text
These five devices did not reach EoL before the test stopped. Treat them as right-censored samples and design a Weibull or nonparametric reliability-analysis workflow.
```

Poor prompt:

```text
Can I mix all temperature conditions and fit one Weibull model?
```

Better prompt:

```text
I have lifetime data from multiple temperature stress conditions. Decide whether pooling is justified. If not, propose a grouped reliability-modeling and cross-condition comparison plan.
```

## Use in Paper Writing

This skill is especially useful for drafting or reviewing:

- Reliability-analysis methodology
- Lifetime-distribution fitting sections
- Failure and censoring treatment
- EoL criterion justification
- Weibull / lognormal model-selection discussion
- B10 life and confidence-interval interpretation
- Limitations and uncertainty discussion
- Future-work transitions toward prognostics or data-driven degradation modeling

Example:

```text
Convert the analysis above into a concise Methods and Results description for a journal paper. Use cautious technical language and do not claim that the fitted distribution proves the failure mechanism.
```

## License

MIT License.
