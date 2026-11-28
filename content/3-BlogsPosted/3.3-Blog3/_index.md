---
title: "Blog 3"
date: 2026-11-04
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Blog 3 – When AI Becomes a Cybersecurity "Investigator": Exploring Amazon GuardDuty Investigation Agent

## Introduction

During my research into Cloud Security and AI-driven security operations, I studied an insightful publication from the **AWS Security Blog** introducing the **Amazon GuardDuty Investigation Agent** (launched on July 20, 2026). Previously, I assumed that once a security service detected suspicious activity and generated an alert, verifying whether it was dangerous would be straightforward. In reality, a security finding is only the starting point—Security Analysts often spend hours digging through logs, correlating events, and identifying affected resources across multiple AWS accounts.

The goal of this blog post is to explore how AWS leverages an integrated AI Agent within GuardDuty to automate evidence collection, correlate related findings, and produce structured threat assessments—reducing investigation time from hours to minutes—and to share these practical SecOps insights with the AWS Study Group community.

## Process and Methodology

To synthesize this research, I carried out the following steps:

- Reviewed the official AWS Security Blog announcement and the Amazon GuardDuty User Guide regarding the Investigation Agent.
- Clarified foundational cloud threat detection concepts, including Amazon GuardDuty, Security Findings, AI Agents, Threat Investigation, and the MITRE ATT&CK framework.
- Analyzed the 4-step automated investigation workflow and examined how the agent evaluates both **Risk Level** and **Confidence** scores.
- Studied a sample investigation report involving a compromised Amazon EKS worker node to see how multi-signal correlation works in practice.
- Explored how to integrate the Investigation Agent into automated security workflows using Amazon EventBridge, AWS Lambda, and SIEM platforms, alongside key IAM and data-residency caveats.
- Organized and documented the findings from the perspective of a student learning Cloud Security on AWS.

## Key Contents of the Article

In this post, the primary technical concepts and workflows covered include:

- **The Core Challenge & Foundational Concepts:** A single GuardDuty finding (such as unusual IAM credential usage) does not automatically confirm a breach. Analysts must answer critical context questions across accounts. The Investigation Agent bridges this gap by autonomously gathering telemetry and mapping suspicious behaviors to the **MITRE ATT&CK** framework.
- **The 4-Step AI Investigation Workflow:**
  - *Step 1 – Defining the Investigation Scope:* Users can initiate investigations via the AWS Management Console, CLI, API, or SDK targeting a specific Finding ID, an entire AWS account, or all accessible accounts within an AWS Organization—even passing natural language context via `--trigger-prompt` (up to 2,048 characters).
  - *Step 2 – Collecting and Correlating Evidence:* Rather than inspecting alerts in isolation, the agent correlates related GuardDuty findings, API calls, and resource configurations to build a holistic view of the incident.
  - *Step 3 – Generating Threat Assessments:* The agent outputs a structured report containing **Risk Level** (`Info`, `Low`, `Medium`, `High`, `Critical`), **Confidence** (`Unknown`, `Low`, `Medium`, `High`), an executive **Summary**, **MITRE ATT&CK Mapping**, and **Resource Mapping**.
  - *Step 4 – Recommending Remediation Actions:* Beyond diagnosis, the agent provides prioritized remediation steps, including ready-to-use AWS CLI commands to help analysts act quickly.
- **Crucial Distinction – Risk Level vs. Confidence:** Understanding that **Risk Level** measures the potential severity of a threat, whereas **Confidence** reflects how strongly the available evidence supports that conclusion. For example, a `High Risk | Low Confidence` rating signals potentially severe impact but requires further analyst verification before taking disruptive action.
- **Real-World Scenario & 3-Step Hands-On Setup:** Reviewing an AWS sample case on Amazon EKS (detecting a root reverse shell, Docker socket access, and ~500 runtime signals rated `Critical Risk | High Confidence`), and walking through enabling Investigations in GuardDuty, initiating a run (~2–5 minutes for account scope; ~10–12 minutes for finding scope in preview), and reviewing the structured report.
- **Event-Driven Security Workflow Integration:** Automating triage via the architecture `GuardDuty -> EventBridge -> AWS Lambda -> Investigation Agent -> SIEM` to route high-priority incidents automatically.
- **Operational Guardrails & Limitations:** Keeping humans in the loop before locking accounts or isolating workloads, configuring least-privilege IAM permissions (`guardduty:CreateInvestigation`, `guardduty:GetInvestigation`, `guardduty:ListInvestigations`), accounting for Cross-Region Inference data processing, and noting Public Preview quotas (available in 10 Regions, free up to 10 investigations/account/day and 100 total during preview).

## Knowledge and Skills Acquired

Through this research and documentation, I have achieved:

- A clearer understanding that threat detection is only the first step; true incident response depends on rapid context correlation and impact analysis.
- Insight into how built-in AI Agents reduce repetitive alert-triage workloads so Security Analysts can focus on verifying findings and executing response decisions.
- The ability to properly interpret threat severity (`Risk Level`) alongside evidential certainty (`Confidence`) without jumping to false conclusions.
- Practical knowledge of designing automated, API-driven SecOps pipelines on AWS while maintaining proper IAM governance and human oversight.

## Results and Key Takeaways

The complete summary was shared with the **AWS Study Group** community to illustrate a practical application of AI in modern cybersecurity: moving beyond simple anomaly alerts to helping defenders understand what is actually happening and how to prioritize remediation.

Exploring Amazon GuardDuty Investigation Agent has strengthened my Cloud Security mindset, demonstrating how automation and AI augment—rather than replace—human judgment in cloud incident response and preparing me for future AWS security projects and certifications.

## Images
![Amazon GuardDuty Investigation Agent](/images/3-BlogsPosted/blog3.jpg)

## References
- AWS Security Blog (Introducing the Amazon GuardDuty investigation agent: on-demand AI-powered threat assessment):
  https://aws.amazon.com/blogs/security/introducing-the-amazon-guardduty-investigation-agent-on-demand-ai-powered-threat-assessment/

- Amazon GuardDuty User Guide:
  https://docs.aws.amazon.com/guardduty/