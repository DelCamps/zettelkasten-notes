---
date: 2026-12-04
section: AI
importance: Med
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-continuous-pentest-ga/
status: unread
id: 2026-12-04-aws-continuum-pentest-ga
---
2026-12-04 07:16
Tags: #daily-knowledge #ai

---
# AWS Continuum continuous penetration testing and threat modeling are GA, at $50 per task-h

AWS Continuum for penetration testing (formerly AWS Security Agent) now runs AI penetration tests at deploy time from CI/CD pipelines and STRIDE threat models from design documents or source code, both generally available in 15 Regions. AWS prices both at $50 per task-hour; its own example is about $16.67 per 20-minute pipeline test.

## Details

**Availability and price**
Generally available in 15 AWS Regions; the new console is in US East (N. Virginia) and US West (Oregon) only. $50 per task-hour, metered per second, the same for continuous and on-demand pentests and threat modeling. AWS's example: 20 deployments a month at about 20 minutes each comes to about $333.33. New customers get two free months of up to 400 task-hours each.

**Caveats**
The announcement gives no figures on accuracy or false positives. Cost grows with run length.

**Client use cases**
- Adding an AI pentest step to every release of a client's AWS-hosted applications
- Threat models of new systems from design documents, before any code exists
- Re-testing fixes: the first three revalidations per finding are free

**How we could offer it**
- Fold it into our cyber and DevSecOps work, with human pentesters reviewing the agent's findings
- Set up the pipeline integration and a triage process for findings

**Pitch**
Every deployment gets an AI penetration test in about 20 minutes for about $17, so experts can spend their time on the findings that matter.

**What it is**
Two capabilities of AWS Continuum for penetration testing left preview on 1 December. Continuous penetration testing runs automated tests at deploy time from a CI/CD pipeline and reports findings with fixes in the pipeline output. Threat modeling analyses design documents or application source code with the STRIDE framework to find risks early in development.

**Concepts:** [[AWS]] · [[AI for security]]
**From:** [[2026-12-04]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-continuous-pentest-ga/)
