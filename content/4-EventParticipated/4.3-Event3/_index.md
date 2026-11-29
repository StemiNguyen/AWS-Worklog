---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---


# EVENT RECAP: NAVIGATING THE FUTURE OF CLOUD & AI IN VIETNAM

### Event Purpose

The **"Navigating the Future of Cloud & AI in Vietnam"** session featuring **Dr. Werner Vogels** (Amazon's Chief Technology Officer) was held to:
* **Address the Future of Software Engineering in the AI Era:** Tackle the pressing question for students and developers alike—*"Will AI replace programmers?"*—with candid engineering perspective rather than hype.
* **Share Real-World Cloud Architecture & Operational Lessons:** Draw on Amazon's scaling history, database evolution, and resilience practices to illustrate how real-world workloads shape technology decisions.
* **Define the "Renaissance Developer":** Outline the human traits, systems thinking, and accountability required for software engineers to remain indispensable alongside AI coding tools.

## Event Overview

* **Date, Location, and Atmosphere:**
  * **Date:** October 2, 2026.
  * **Location:** AWS Vietnam Office, 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Sai Gon Ward, Ho Chi Minh City.
  * The auditorium was packed with students and engineers furiously taking notes. Whenever Dr. Werner Vogels addressed AI and the evolving role of programmers, the entire room grew noticeably quieter.

* **Core Discussion Themes:**
  * **The Peak-Shopping-Day Outage & Workload-Driven Design:** How an early holiday-rush outage forced Amazon to rethink its database choices based on real query patterns.
  * **Operational Discipline & System Resilience:** Why averages mislead engineers and how Amazon prepares for inevitable failures.
  * **The "Renaissance Developer" & AI as a Natural-Language Compiler:** The five traits that differentiate durable engineers from replaceable code typists.
  * **Challenging Legacy Habits:** Grace Hopper's warning against *"we've always done it this way"*.

## Key Takeaways

### The Peak-Shopping-Day Outage & Workload-Driven Architecture
* Dr. Werner Vogels recounted an early Amazon outage during the peak holiday shopping season when their relational database was overwhelmed, causing a day-long disruption and massive losses.
* When the software vendor pointed out that Amazon had pushed the database far beyond its design limits, Vogels candidly acknowledged they were right.
* Instead of applying band-aid fixes, Amazon's engineering team stepped back to measure how the system was actually being used. Discovering that most queries were simple key-value lookups—not complex relational joins—led directly to the creation of **Dynamo**, and eventually **Amazon DynamoDB**.

### Operational Discipline
* Relying on averages is an easy way to fool yourself, because averages mask the terrible experience of users at the extreme ends (tail latency).
* Engineers must embrace the mindset that **"everything fails all the time"**. Amazon reinforces this through proactive resilience drills—deliberately shutting down parts of live infrastructure to verify that systems recover gracefully.

### The "Renaissance Developer"
* Programmers will not become obsolete if they evolve around five core traits:
  * **Curiosity** to keep exploring how systems work underneath.
  * **Systems thinking** to understand end-to-end interactions rather than isolated components.
  * **Ownership** over the reliability, security, and correctness of shipped software.
  * **Broad knowledge paired with deep expertise** across the technology stack.
  * **Communication skills** to clarify ambiguous problems and explain technical trade-offs.
* He compared AI to a **"natural-language compiler"**—incredibly fast at generating code, yet prone to inaccuracies, meaning its output always requires rigorous human verification.

### Beware of "We've Always Done It This Way"
* Closing with Grace Hopper's famous warning about the most dangerous phrase in the language, Dr. Werner Vogels reminded engineers to periodically audit and refresh how they learn, design, and write code.

## Lessons Applied to My Work

Following the talk, I set five concrete commitments to improve my own engineering habits:
1. **AI Writes the Code, I Own the Responsibility:** Never commit a single line of AI-generated code I cannot explain. Before accepting it, I must check edge cases, security vulnerabilities, and performance bottlenecks.
2. **See the Whole System, Not Just Isolated Features:** Take a personal project, map out the complete data flow from the UI down to the database, and ask: *what happens if this single component fails?* Major outages almost always stem from unchecked assumptions.
3. **Understand the Real Workload Before Picking the Tech Stack:** Stop picking tools purely because they are trending. List the exact query patterns and data-processing needs of an application before selecting a database or framework.
4. **Take Communication Skills Seriously:** Treat communication as a core engineering skill—uncovering the real problem behind vague requirements, explaining technical trade-offs to non-technical stakeholders, writing concise documentation, and presenting more often in group projects.
5. **Audit Architecture and AI-Assisted Code Regularly:** Avoid falling into legacy routines by redrawing architecture diagrams and reviewing existing AI-assisted codebases with fresh eyes.

## Personal Experience

* **Mindset Shift:**
  * I walked out of the auditorium feeling far more relieved than anxious. The takeaway was not a hollow reassurance to *"stop worrying about AI,"* but a clear picture of what AI still cannot replace: sound judgment, systems thinking, accountability, and professional pride.
* **Immediate Next Steps:**
  * My first step this week is to redraw the architecture diagram for my current project and audit every piece of code I previously let AI write for me.

#### Event Photos
![Navigating the Future of Cloud & AI in Vietnam](/images/4-Event/event3.jpg)

> Overall, listening to Dr. Werner Vogels reframed how I view AI-assisted engineering: speed is helpful, but true engineering value comes from understanding the real workload, designing resilient systems, and taking full ownership of every line deployed.
