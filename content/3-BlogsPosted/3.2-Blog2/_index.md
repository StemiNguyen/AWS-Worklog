---
title: "Blog 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Blog 2 – Automating Penetration Testing for Every CI/CD Deployment with AWS Continuum

## Introduction

During my research into DevSecOps and automated cloud security solutions, I examined the official documentation and technical publications from the **AWS Security Blog** regarding **AWS Continuum** (formerly AWS Security Agent). AWS Continuum is an innovative service that utilizes autonomous AI agents to simulate real-world attacks, discover security flaws, and validate whether vulnerabilities are truly exploitable on running web and generative AI applications.

The goal of this blog post is to explore how to shift from periodic, scheduled pentests to continuous security testing by embedding an automated penetration testing gate directly into CI/CD pipelines before code is promoted to Production, and to share these practical DevSecOps patterns with the AWS Study Group community.

## Process and Methodology

To synthesize this research, I completed the following technical tasks:

- Reviewed the official AWS Security Agent / AWS Continuum User Guide detailing how to configure and execute penetration tests.
- Analyzed the AWS Security Blog technical advisory: *"Penetration testing every deployment with AWS Continuum"*.
- Examined the change-scoped testing mechanism (testing commit diffs) versus traditional full-application scanning.
- Investigated keyless OIDC (OpenID Connect) authentication between CI/CD platforms (such as GitHub Actions and GitLab CI/CD) and AWS STS to eliminate long-lived credentials.
- Explored practical setup requirements: domain verification, IAM service roles, private VPC connectivity, AI-driven authentication prompts, and task-hour budgeting.
- Structured and documented the architecture and implementation patterns from the perspective of a cloud security practitioner.

## Key Contents of the Article

In this post, the primary technical concepts and workflows covered include:

- **From Periodic Pentesting to Continuous Verification:** While SAST, DAST, and SCA tools flag potential pattern-based vulnerabilities, AWS Continuum uses AI agents to autonomously plan, execute, and validate real-world exploitability in running environments.
- **Change-Scoped Testing:** Rather than re-testing the entire application on every commit, Continuum calculates the commit delta between the last passing baseline commit (`base`) and the incoming deployment commit (`head`). This keeps per-deployment testing rapid, cost-effective, and practical within continuous delivery pipelines.
- **The 5-Step Penetration Test Configuration Wizard:**
  - *Penetration Test Details:* Selecting the test scope (Web Application or Gen AI Application), defining verified target domain URLs, and setting custom HTTP headers/certificates.
  - *VPC Resources:* Providing secure access to non-public internal services via VPC ID, private Subnets, and Security Groups.
  - *Credentials & AI Login Prompts:* Supplying test user accounts and natural language instructions (prompts) enabling the AI agent to navigate logins and multi-step authentication workflows.
  - *Network Configuration Scope:* Explicitly classifying domains into `Target` (allowed to attack), `Accessible` (supporting services/CDNs/IDPs that may be navigated but not attacked), and `Out of scope` (restricted endpoints and destructive operations).
  - *Additional Configuration:* Attaching architectural diagrams, Swagger/OpenAPI specs, GitHub repositories (for automated code remediation PRs), and establishing max task-hour limits and best-effort resource cleanup.
- **Three-Job CI/CD Gate Architecture (GitHub Actions Example):** Deploying code to staging -> Triggering AWS Continuum via OIDC temporary credentials -> Conditionally blocking or promoting to production based on configurable `severity-threshold` (e.g., HIGH, CRITICAL).
- **Safe Rollout Strategy & Critical Caveats:** Starting with `report-only` mode (`severity-threshold: NONE`) to monitor findings without blocking pipelines, while being aware that passing runs advance the baseline marker, and enforcing `fail-on-infrastructure-error: true` for strict release gates.

## Knowledge and Skills Acquired

Through this research and practical evaluation, I have gained:

- A solid understanding of shifting offensive security left by embedding dynamic AI penetration testing into CI/CD pipelines.
- Mastery of keyless authentication design using IAM OIDC trust policies and AWS STS session management, eliminating hardcoded pipeline secrets.
- In-depth knowledge of scoping network boundaries and attack surfaces to protect production dependencies and sensitive paths during testing.
- Competence in setting performance and cost controls, including task-hour caps and automated test resource cleanup.
- Enhanced capabilities in translating advanced AWS documentation and cloud security architectures into actionable engineering guides.

## Results and Key Takeaways

The synthesized guide was shared with the **AWS Study Group** community to demonstrate modern approaches to automated security governance and agentic AI application testing on AWS.

Adopting continuous, change-scoped penetration testing bridges the gap between high-velocity deployment cycles and rigorous security compliance. This practical exploration has provided valuable experience in building secure cloud-native architectures, standardizing enterprise DevSecOps pipelines, and preparing for professional AWS Security certifications.

## Images
![AWS Continuum CI/CD Gate Architecture](/images/3-BlogsPosted/blog2.png)

## References
- AWS Documentation (Create a penetration test - AWS Continuum):
  https://docs.aws.amazon.com/securityagent/latest/userguide/perform-penetration-test.html

- AWS Security Blog (Penetration testing every deployment with AWS Continuum):
  https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum/