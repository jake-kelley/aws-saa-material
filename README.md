# 🎓 Certification Study Materials

A personal, research-backed hub of exam study guides — each with a high-level overview, a thorough deep-dive, community-sourced study-material recommendations (Reddit consensus), and a dense one-page **"Cram Jam"** for the day of the exam.

👉 **View it:** https://jake-kelley.github.io/study-materials/

## Certifications covered

| Cert | Code | Guide | Cram |
|------|------|-------|------|
| AWS Cloud Practitioner | CLF-C02 | [guide](clf/index.html) | [cram](clf/cram.html) |
| AWS AI Practitioner | AIF-C01 | [guide](aif/index.html) | [cram](aif/cram.html) |
| AWS Solutions Architect – Associate | SAA-C03 | [guide](saa/index.html) | [cram](saa/cram.html) |
| AWS Security – Specialty | SCS-C03 | [guide](scs/index.html) | [cram](scs/cram.html) |
| NVIDIA AI Infrastructure and Operations | NCA-AIIO | [guide](nvidia-aiio/index.html) | [cram](nvidia-aiio/cram.html) |
| Claude Certified Associate | CCAO-F | [guide](claude-associate/index.html) | [cram](claude-associate/cram.html) |
| Claude Certified Developer | CCDV-F | [guide](claude-developer/index.html) | [cram](claude-developer/cram.html) |
| Claude Certified Architect | CCAR-F | [guide](claude-architect/index.html) | [cram](claude-architect/cram.html) |
| Splunk Core Certified Power User | SPLK-1002 | [guide](splunk-power-user/index.html) | [cram](splunk-power-user/cram.html) |
| Splunk Enterprise Certified Admin | SPLK-1003 | [guide](splunk-admin/index.html) | [cram](splunk-admin/cram.html) |
| CompTIA Security+ | SY0-701 | [guide](security-plus/index.html) | [cram](security-plus/cram.html) |
| Microsoft Azure — Designing Infrastructure Solutions | AZ-305 | [guide](az-305/index.html) | [cram](az-305/cram.html) |
| HashiCorp Terraform Associate | 004 | [guide](terraform-associate/index.html) | [cram](terraform-associate/cram.html) |
| Red Hat Certified System Administrator | RHCSA · EX200 | [guide](rhcsa/index.html) | [cram](rhcsa/cram.html) |

## What each guide contains

- **Fixed left-panel table of contents** with scrollspy (stays on screen and tracks your position as you scroll).
- **High-level overview** — exam-at-a-glance, domains/weightings, a service/concept snapshot, and a quick study plan. Overview items link straight into the deep-dive sections.
- **Thorough study guide** — every exam domain/objective, decision tables, and service/command references.
- **Study materials** — the most commonly recommended courses, practice exams, and free resources, synthesized from Reddit and community write-ups (with sources cited).
- **Retention-based study plan** — built on evidence-based learning (active recall, spaced repetition, interleaving, the Feynman technique, hands-on practice), not just "watch videos and cram."
- **⚡ Cram Jam** — a dense, print-friendly one-pager (`cram.html`) to speed-read right before the exam.

Depth is scaled to the exam. The foundational and associate guides stay at the "which service, and why" level. The deeper technical certs (**SCS-C03**, **SPLK-1003**) go further down: real IAM/KMS/S3 policy JSON and the condition keys that decide the answer, real `.conf` stanzas, config-file precedence, `btool` output, bucket lifecycle settings and CLI reference cards. **CCAO-F** is the one guide here written for a reader who does not program: it carries no code at all, and trades API surface for prompting technique and judgment.

## Structure

```
study-materials/
├── index.html              # hub landing page
├── assets/
│   ├── style.css           # shared guide styles (per-cert color themes)
│   ├── cram.css            # dense cram-sheet styles (print-friendly)
│   └── scrollspy.js        # shared TOC scrollspy
├── clf/                    # each cert: index.html (guide) + cram.html
├── aif/
├── saa/
├── scs/
├── nvidia-aiio/
├── claude-associate/
├── claude-developer/
├── claude-architect/
├── splunk-power-user/
├── splunk-admin/
├── security-plus/
├── az-305/
├── terraform-associate/
└── rhcsa/
```

## Sources & caveats

Guides are compiled from official exam guides/objectives and community consensus (r/AWSCertifications, r/Splunk, r/CompTIA, r/AzureCertification, r/Terraform + first-hand pass write-ups). A few notes:

- **Verify service limits, pricing, and the current exam version** against official vendor documentation before your exam — figures are study aids, not guarantees.
- **Terraform Associate 004** is built against Terraform 1.12.
- **Security+ SY0-701** domain weightings and objectives were verified verbatim against the official CompTIA objectives PDF.
- **AWS AI Practitioner (AIF-C01)** domain titles and weightings were verified verbatim against the official AWS exam guide (`docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/`): Fundamentals of AI and ML 20%, Fundamentals of GenAI 24%, Applications of Foundation Models 28%, Guidelines for Responsible AI 14%, Security/Compliance/Governance for AI Solutions 14%. 65 questions (50 scored + 15 unscored), 90 minutes, 700/1000 to pass, $100, valid 3 years, cross-checked against the AWS certification product page. The generative-AI service surface moves faster than any other area in this repo, so treat the Bedrock and SageMaker AI feature lists as a snapshot and re-check them against AWS docs before the exam.
- **NVIDIA NCA-AIIO** question count (50), duration (one hour), price ($125), two-year validity and the three topic weights (Essential AI Knowledge 38%, AI Infrastructure 40%, AI Operations 22%) come from NVIDIA's own certification page. **NVIDIA does not publish a passing score** and reports the result as pass/fail only; the ~70% figure circulating on training sites is a community estimate. Several of those sites also list a 90-minute limit, which contradicts NVIDIA's own "one hour" - trust NVIDIA.
- **The three Claude certifications (CCAO-F, CCDV-F, CCAR-F)** are built from Anthropic's own exam guide PDFs, which are linked publicly from the partner academy certifications page and need no login. All three share the same shape: **120 minutes, scaled score of 720 on a 100-1,000 scale, 12-month validity**, multiple-choice and multiple-response items, proctored online or at a test center, scheduled through Pearson VUE, with percent-correct by domain on the score report. Item counts and fees differ: Associate 60 items / $99, Developer 53 items / $125, Architect 60 items / $125. Official blueprints:
  - **CCAO-F**: Prompting and Task Execution 14%, Output Evaluation and Validation 21%, Product and Model Selection 12%, Workflow Integration and Solution Design 16%, Configuration and Knowledge Management 12%, Governance/Risk/Responsible Use 15%, Troubleshooting and Optimization 10%.
  - **CCDV-F**: Agents and Workflows 14.7%, Applications and Integration 33.1%, Claude Code 3.1%, Eval/Testing/Debugging 2.6%, Model Selection and Optimization 16.8%, Prompt and Context Engineering 11.0%, Security and Safety 8.1%, Tools and MCPs 10.6%.
  - **CCAR-F**: Agentic Architecture & Orchestration 27%, Tool Design & MCP Integration 18%, Claude Code Configuration & Workflows 20%, Prompt Engineering & Structured Output 20%, Context Management & Reliability 15%. It is scenario-based: **4 scenarios drawn from a published bank of 6**, all six of which are named in the guide.
  Two cautions. The **12-month validity is unusually short** for a certification, so time your booking. And these exams are new, so the third-party practice-question market around them is thin and unreliable; the exam guide PDFs themselves are the only source worth trusting, and they say they are subject to change without notice.
- **AWS Security – Specialty (SCS-C03)** domain titles and weightings were verified verbatim against the official AWS exam guide (`docs.aws.amazon.com/aws-certification/latest/security-specialty-03/`): Detection 16%, Incident Response 14%, Infrastructure Security 18%, Identity and Access Management 20%, Data Protection 18%, Security Foundations and Governance 14%. Question count, time, passing score and price were cross-checked against the AWS certification product page.
- **Splunk Enterprise Certified Admin (SPLK-1003)** is 56 questions in a 60-minute seat time, $130, and **Splunk Core Certified Power User is a hard prerequisite**, confirmed on splunk.com. Splunk does not publish a passing score. Topic weights come from Splunk's own test blueprint PDF; that PDF is the one figure here not independently reproducible from a plain web page, so re-check it before you rely on the weightings.
- **RHCSA EX200** moved to RHEL 10 in 2026 (containers dropped; Flatpak/systemd timers added) — the guide covers both RHEL 9 and 10; check which version you're booking.

> Not affiliated with or endorsed by AWS, Splunk, CompTIA, Microsoft, or HashiCorp.
