---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---


# EVENT RECAP: FIRST CLOUD AI JOURNEY MEETUP

### Event Purpose

The **First Cloud AI Journey** meetup on Saturday morning, October 24, 2026, was organized to:
* **Share Production Engineering Insights:** Bring together practicing Tech Leads and engineers to discuss how Cloud and AI Agent architectures operate in real-world production environments.
* **Demonstrate Practical AWS & AI Workflows:** Showcase live applications ranging from low-latency Vietnamese Voice AI call centers and shift-left infrastructure security to **Amazon Bedrock AgentCore** and continuous AI Agents (**Kiro Crew**).
* **Connect the Builder Community:** Create an open space for students and cloud learners to interact with practitioners, ask candid technical questions during Q&A, and strengthen production-oriented engineering habits.

## Event Overview

* **Time, Location, and Atmosphere:**
  * **Date & Time:** 09:00 AM – 12:00 PM, Saturday, October 24, 2026.
  * **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Sai Gon Ward, Ho Chi Minh City.
  * The meetup maintained a relaxed, approachable atmosphere, yet the room fell completely focused—with everyone taking rapid notes—whenever a live demo or practical Q&A exchange began.

* **Program Structure (Five Back-to-Back Sessions in Three Hours):**
  * **Session 1 – Vietnamese Voice AI Call Center on AWS:** Focused on minimizing conversational latency and featured a live demo where an AI placed a real phone call in Vietnamese to conduct an initial screening interview for a cloud engineer role.
  * **Sessions 2 & 3 – Cloud & Infrastructure Security:**
    * *Cross-Account Governance:* Managing resource sharing across an AWS Organization with strict permission boundaries so no user exceeds their intended scope.
    * *Shifting Infrastructure Security Left:* Scanning Infrastructure-as-Code (IaC) directly at the pull request stage and deploying an adversarial user-persona agent to probe staging environments prior to release.
  * **Session 4 – Taking Agents to Production (Amazon Bedrock AgentCore):** Addressed production agent execution and memory architecture, specifically separating short-term and long-term memory to retain relevant user context.
  * **Session 5 – Kiro Crew & Closing Q&A:** Explored running continuous AI Agents for automated code reviews and system checks, followed by a candid Q&A on context limits, token cost tracking, memory pruning, and safety guardrails.

## Key Takeaways

### Voice AI Has Moved Beyond Slide Decks
* In real-time voice applications, even a split-second latency spike breaks the natural flow of conversation.
* Hearing a Vietnamese voice agent handle a live screening call smoothly proved that modern Voice AI architectures on AWS are mature enough for practical production workflows.

### Shift Security Left and Enforce Strict Boundaries
* Both security talks converged on one core principle: **the earlier you catch a risk, the cheaper it is to fix**.
* Combining AWS Organization permission boundaries, pull-request IaC scanning, and automated adversarial probing in staging reduces the chance of misconfigurations reaching production.

### Memory Separation in Production Agents
* Using **Amazon Bedrock AgentCore**, production agents require clear separation between **short-term memory** (active session state) and **long-term memory** (persistent user context) rather than stuffing every interaction into a single unbounded prompt.

### Cost, Context, and Guardrails in Continuous AI Agents
* In the **Kiro Crew** session and closing Q&A, practitioners emphasized operational discipline:
  * **Context & Token Control:** Handling full context windows, tracking token consumption per component, and pruning stale memory to prevent costs from ballooning.
  * **Strict Safety Guardrails:** Ensuring autonomous agents can never accidentally delete infrastructure or leak sensitive data.

## Actionable Habits Applied to My Work

After the meetup, I identified five concrete engineering habits to apply immediately to my projects:
1. **Stronger Guardrails for Autonomous Agents:** Always ask *"What if it goes wrong?"* before *"What can it do?"*. I will audit all access keys in my coding-assistant project, ensure zero secrets sit inside the repository, and enforce least-privilege tool permissions.
2. **Treat Context and Memory as Expensive Resources:** Avoid pasting massive dumps of data into AI prompts. Instead, break tasks into smaller pieces, open fresh sessions per task, and supply only strictly relevant context so costs stay low and model focus stays sharp.
3. **Move Security Checks to the Start of the Workflow:** Stop treating security as an afterthought after features work; review infrastructure configurations and permission lists before every deployment—even test builds.
4. **Learn from People Building in Production:** Bridge the gap between classroom assignments and production systems by building a lightweight agent with proper logging and documenting practical lessons along the way.
5. **Be More Proactive About Networking:** Step out of my comfort zone at community events by asking at least one question during Q&A and introducing myself to two new peers.

## Personal Experience

* **Knowledge & Mindset:**
  * What stayed with me after leaving Bitexco was not a single tool, but an engineering mindset: getting an AI prototype to work is only step one—keeping it secure, cost-effective, and controllable in production is the real job.
* **Immediate Next Steps:**
  * Starting this week, I am taking two concrete actions: auditing permissions and secrets in my current project, and practicing leaner context management in my daily AI-assisted workflows.

#### Event Photos
![First Cloud AI Journey Meetup](/images/4-Event/event3.jpg)

> Overall, those three hours on a Saturday morning on the 26th floor of Bitexco were worth far more than expected—sharpening my awareness of production security, context economics, and practical Agentic AI engineering on AWS.
