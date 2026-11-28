---
title: "Event 1"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---


# EVENT RECAP: AWS CLOUD AND AI DAY HANOI 2026 (HCMC WATCH PARTY)

### Event Purpose

When **AWS Cloud and AI Day Hanoi 2026** took place in Hanoi, I could not fly up to attend in person. Instead, I joined the **Ho Chi Minh City Watch Party** at the AWS office (26th/36th Floor, Bitexco Financial Tower), hosted by the **AWS Study Group** community, to:
* **Follow Technological Advances Live:** Catch the latest AWS cloud infrastructure announcements and breakthroughs in Generative AI and Agentic AI alongside the local builder community.
* **Learn How Enterprises Move from PoC to Production:** Understand practical roadmaps, cost optimization strategies, and operational lessons for running AI workloads reliably at scale.
* **Connect & Discuss with Local Builders:** Turn passive livestream viewing into active peer discussions and candid roundtable conversations with Solutions Architects and fellow developers.

## Event Overview

* **Venue, Scale, and Atmosphere:**
  * **Location:** AWS Office, 26th/36th Floor, Bitexco Financial Tower, Ho Chi Minh City.
  * The room was packed with **over 300 builders** who had set aside their daily work for the full day.
  * The vibe was warm and energetic—every time the livestream cut to an intermission, everyone immediately turned to discuss what they had just heard. At first I just wanted to watch the broadcast and soak in the atmosphere, yet the most valuable moments ended up coming from those casual break-time conversations and roundtable exchanges.

* **Program Agenda (Livestream from Hanoi & Local Watch Party Discussions):**
  * **Morning Keynote Session:**
    * AWS Vietnam leadership (Mr. Eric Yeo) and international experts reviewed the digital transformation landscape and shared market surveys on AI adoption readiness in Vietnam.
    * Representative enterprise and startup case studies were presented by **Techcombank** (AI-First strategy) and **Diaflow** (orchestrating AI Agents on AWS).
  * **Afternoon Breakout Tracks & Local Roundtables:**
    * *Track 1 – AI & Data Innovation:* Amazon Bedrock, Vector Databases, advanced RAG workflows, and Agentic AI.
    * *Track 2 – Cloud Architecture & Modern Infrastructure:* Infrastructure optimization, FinOps, Platform Engineering, and Serverless.
    * *Track 3 – Security & Governance:* Risk mitigation, IAM governance for Agentic AI, and enterprise data protection.
    * *HCMC Watch Party Roundtable Discussions:* Solutions Architects and developers on-site spoke candidly about the real-world roadblocks of taking an AI Agent from PoC into production and practical ways to keep cloud costs under control.

## Key Takeaways

### The Rise of Agentic AI
* Moving beyond basic LLM text generation or standard Q&A chatbots, the primary focus was **Agentic AI**—autonomous agents capable of analyzing goals, invoking APIs, querying internal databases, and executing multi-agent orchestration to complete complex workflows.
* Identity and Access Management (IAM) boundaries for these agents have become critical to prevent unintended actions and sensitive data leakage.

### Transitioning from PoC to Production (Operational Maturity)
* Many teams get stuck at the Proof of Concept (PoC) stage because they lack a Day-2 Operations strategy.
* Safely running AI in production requires:
  * **FinOps for AI:** Tracking and forecasting token usage and GPU compute expenses.
  * **Observability:** Monitoring latency, accuracy drift, and hallucinations in real time.
  * **AI Guardrails:** Comprehensive input and output safety filters.

### Data as the Decisive Launchpad (Data Foundation)
* AI models are only as capable as the data behind them. A clean, modern data foundation (Data Lakehouse, distributed connectors, integrated Vector Search) is an essential prerequisite before scaling AI capabilities.

### The Role of Platform Engineering
* Infrastructure teams are shifting toward Internal Developer Platforms (IDPs), giving product teams self-service access to cloud resources and AI runtimes while enforcing consistent engineering guardrails.

### The Reality in Vietnam
* AI adoption among Vietnamese enterprises sits at roughly 26% (with banking leading at over 40%). While early adopters see promising revenue and efficiency gains, the biggest bottlenecks remain **the lack of standardized ROI measurement frameworks** and **a shortage of specialized Data/AI talent**.

## 4 Lessons I'm Applying to My Own Work

Hearing practitioners break down real-world roadblocks at the Watch Party roundtables hit much harder than reading slides alone, leading me to four immediate changes for my own projects:
1. **A Working Demo Is Just the Starting Line:** Listening to real deployment stories highlighted how wide the gap is between an AI Agent running smoothly on a local machine and operating reliably in production. For my side project, I plan to add what I previously overlooked: logging to trace every agent action, tightened access permissions (least privilege), and monitoring to detect when the agent makes a mistake.
2. **Data Defines the Ceiling of What AI Can Do:** The keynote's emphasis on data foundations made me take an honest look at my current project—my data is scattered with inconsistent naming conventions. Before upgrading models or trying to make the agent "smarter," I will consolidate and standardize my dataset first.
3. **Cost Is an Architectural Concern, Not an Afterthought:** Previously, I only cared about getting features to work. The discussions showed me that serious engineers factor costs directly into architecture diagrams rather than getting surprised by the monthly bill. I will start estimating costs for every project—even learning ones—and comparing estimates against actual 30-day usage.
4. **Don't Hesitate to Start a Conversation at Events:** Although I am naturally hesitant to strike up conversations with strangers, I pushed myself to ask a few builders sitting nearby about their work. Those chats gave me far more practical perspective than grinding through documentation alone at home. My goal for upcoming events is to meet at least two new people and follow up afterward.

## Personal Experience

* **Community vs. Watching Alone:**
  * I walked away caught up on where the industry is heading, yet my biggest takeaway was about *how* we learn: watching the exact same keynote alone at home versus watching it in a room full of over 300 peers yields two completely different experiences.
* **Immediate Next Steps:**
  * My first step this week is to audit my personal AI Agent project against those three production pillars: **logging, data standardization, and cost estimation**.

#### Event Photos
![AWS Cloud & AI Day 2026 HCMC Watch Party](/images/4-Event/event1.jpg)

> Overall, attending the HCMC Watch Party at Bitexco showed me that real learning happens not just from the main-stage keynote, but from candid roundtable discussions and peer conversations—reminding me to design for production, data quality, and cost right from day one.
