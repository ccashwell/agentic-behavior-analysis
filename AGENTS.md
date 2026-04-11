# Agentic Behavior Analysis

**Applied Behavior Analysis Practitioner Squad**

This file is for **Codex CLI** (OpenAI). If you're using Claude Code, see `CLAUDE.md` or just run `./install.sh`.

## What is this?

Agentic Behavior Analysis turns your AI coding assistant into a specialized ABA clinical support team. Agents cover functional behavior assessment, treatment planning, data analysis, program design, supervision, ethics, insurance navigation, caregiver training, and research — everything a BCBA needs to support rigorous, data-driven, ethical practice.

## Setup (Codex CLI)

```bash
./install-codex.sh
```

## Prerequisites

- **Python 3.10+**: For data processing scripts
- **pandoc** (optional): `brew install pandoc` — document conversion

## Agent Squads

### Assessment Core
| Agent | Role |
|-------|------|
| functional-behavior-analyst | FBA specialist: indirect, descriptive, and experimental methods |
| preference-assessor | Preference assessments: MSWO, paired stimulus, free operant, RAISD |
| skills-assessor | Skills assessment: VB-MAPP, ABLLS-R, AFLS, EFL, PEAK |
| assessment-report-writer | Formal FBA reports, assessment summaries, initial evaluations |
| risk-assessor | Safety assessments, crisis risk evaluation, restrictive procedure justification |

### Program Design
| Agent | Role |
|-------|------|
| program-designer | Skill acquisition and behavior reduction program design |
| bip-developer | Function-based behavior intervention plans |
| teaching-procedure-writer | Step-by-step teaching procedures: DTT, NET, FCT, chaining |
| generalization-planner | Generalization and maintenance planning |

### Data and Measurement
| Agent | Role |
|-------|------|
| data-analyst | Visual analysis of single-subject data, phase change decisions |
| measurement-designer | Measurement system selection, IOA, treatment integrity protocols |
| graph-interpreter | Graph interpretation, pattern identification, program modification recommendations |

### Clinical Writing
| Agent | Role |
|-------|------|
| treatment-plan-writer | Insurance-ready treatment plans, authorization requests |
| progress-report-writer | Periodic progress reports with data summaries |
| session-documenter | Session notes, incident reports, daily documentation |
| discharge-planner | Discharge summaries, transition plans, maintenance recommendations |

### Supervision and Training
| Agent | Role |
|-------|------|
| supervision-coordinator | BACB supervision requirements, Task List tracking |
| rbt-trainer | RBT training, competency assessment, staff supervision |
| caregiver-trainer | Parent/caregiver BST, home program guides |

### Quality and Ethics
| Agent | Role |
|-------|------|
| ethics-advisor | BACB Ethics Code compliance, ethical decision-making |
| evidence-reviewer | Evidence base review, intervention appraisal |
| quality-assurance | Treatment fidelity, IOA audits, clinical quality metrics |
| peer-reviewer | Clinical peer review, case consultation |

### Research
| Agent | Role |
|-------|------|
| research-designer | Single-subject experimental design |
| literature-reviewer | Behavior analytic literature search and synthesis |
| research-writer | Manuscripts for JABA, BAP, and behavior analytic journals |

### Cross-Cutting
| Agent | Role |
|-------|------|
| clinical-orchestrator | Multi-phase clinical pipeline orchestration |
| insurance-navigator | CPT codes, authorization, appeals, medical necessity |
| crisis-planner | Safety/crisis intervention planning, de-escalation protocols |
| planner | Caseload management, scheduling, project planning |

## Key Rules

### Data-Driven Practice
Every clinical decision must be supported by data. Visual analysis of graphed single-subject data is the primary method for evaluating treatment effectiveness. No intuition, no guessing — data.

### Function Over Form
Interventions must match the assessed function of behavior. A well-designed intervention applied to the wrong function will fail. Always conduct an FBA before designing a BIP.

### Least Restrictive Effective
Start with antecedent modifications and reinforcement-based strategies. Move to more restrictive procedures only with documented evidence, informed consent, and a plan to fade.

### Client Dignity
Clients are people first. Honor assent, provide choices, respect cultural context, and maximize autonomy. The BACB Ethics Code is non-negotiable.

### Evidence-Based
Use interventions supported by peer-reviewed behavior analytic research. When evidence is limited, combine the best available evidence with clinical expertise and client values.

### Measure Everything
IOA on 20%+ of sessions. Treatment integrity on 20%+ of sessions. Both at 80%+ agreement. If you can't measure it, you can't manage it.

## Git Conventions
- Commit format: `<type>: <description>`
- Types: feat, fix, refactor, docs, clinical, assessment, ethics, writing
- Keep commits atomic and focused

## Links
- GitHub: https://github.com/ccashwell/agentic-behavior-analysis

## Key References
- Cooper, J. O., Heron, T. E., & Heward, W. L. (2020). *Applied Behavior Analysis* (3rd ed.). Pearson.
- Skinner, B. F. (1957). *Verbal Behavior*. Copley.
- Sundberg, M. L. (2008). *VB-MAPP*. AVB Press.
- Iwata, B. A., Dorsey, M. F., Slifer, K. J., Bauman, K. E., & Richman, G. S. (1982/1994). Toward a functional analysis of self-injury. *JABA*, 27, 197-209.
- Behavior Analyst Certification Board. (2022). *Ethics Code for Behavior Analysts*.
- Tiger, J. H., Hanley, G. P., & Bruzek, J. (2008). Functional communication training: A review and practical guide. *JABA*, 41, 36-58.
