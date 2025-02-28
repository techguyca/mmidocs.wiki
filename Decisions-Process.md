# Decision Process
Why Decision Recording Matters:

Knowledge Preservation:
Projects evolve, and team members come and go. Without a record, the rationale behind critical choices is lost. This can lead to repeating mistakes or revisiting decisions unnecessarily.
It creates a historical context for the project, allowing newcomers to quickly grasp the "why" behind the "what."
Improved Communication and Collaboration:
Decision records serve as a central source of truth, reducing ambiguity and fostering transparency.
They facilitate constructive discussions and debates, as everyone can refer to the same information.
Enhanced Maintainability:
Understanding the reasoning behind code and design choices makes it easier to maintain and modify the project in the future.
It helps prevent unintended consequences when making changes.
Consistency and Pattern Adherence:
As you rightly pointed out, following existing project patterns is essential for code readability and maintainability. Decision records document those patterns and the reasons behind them, ensuring consistency.
It helps to make sure that new decisions are made in line with older decisions, and that the project remains consistent.
Onboarding new team members:
It greatly speeds up the time it takes for a new team member to become productive.
Key Aspects of Effective Decision Recording:

Clarity and Conciseness:
Records should be easy to understand and avoid jargon where possible.
Focus on the essential information: the decision, the alternatives considered, the rationale, and the outcome.
Accessibility:
Store records in a location that is easily accessible to all team members, such as a shared document repository, a wiki, or a version control system.
Standardized Format:
Use a consistent format to ensure that all records are organized and easy to navigate. This could include:
Decision Title
Date
Author(s)
Problem/Context
Alternatives Considered
Decision Made
Rationale
Outcome/Action Items
Regular Updates:
Keep records up-to-date as decisions are made and as the project evolves.
Rationale over Right/Wrong:
As you mentioned, it is important to understand that there is not always a correct answer. The important part is the rationale. The "why" behind the decision.
Connecting to "Code Is Read More Than Written":

The principle of "code is read more than written" emphasizes the importance of code readability and maintainability.
Decision records complement this principle by providing the context and rationale behind the code.
When developers understand the "why," they can more easily understand and modify the "what."
By maintaining consistency in the project, as mentioned in your input, the code becomes much easier to read, because the reader will already have an understanding of the patterns used in the project.
In essence, decision recording is a vital practice that promotes knowledge sharing, collaboration, and maintainability in software development and project management. It's an investment that pays off in the long run by reducing ambiguity, preventing rework, and ensuring project success.



There are 3 components: Decision Log (DL), Decision Record (DR) and Request For Comment "RFC".

1. The Decision Log is an "index" for the Decisions, all decisions made should have an entry here.
2. For larger impact or Architectural decisions please create an RFC, with a simple entry here for reference.
3. For smaller decisions, code related, or cases where an RFC is not applicable, please create a Decision Record in the 'decisionrecords' folder and link in the DL.


## When to follow this process

You should consider using this process if you intend to make "substantial" changes to any of the MMI Services or its documentation. Some examples that would benefit from an RFC are:
# Decision Log Entries

| Decision Number | Decision Date | Decision | Description | Made By | Decision Record, RFC, or Additional Details|
|-----------------|---------------|----------|-------------|---------|--------------------------------------|
| # | YYYY-MM-DD | A brief summary of the decision made | A summary or description of why the decision was made | Name or team | Link to the work item or additional documentation |

### Example Entry
| Decision Number | Decision Date | Decision | Description | Made By | Decision Record, RFC, or Additional Details|
|-----------------|---------------|----------|-------------|---------|--------------------------------------|
|1| 2025-02-27 | Decision to use a decision log | Allows for historical context and details for decisions | Dev team | [0001](0001-Use-decision-logging.md) |
## How to Use

1. **Decision Number**
2. **Decision Date**: The date the decision was made.
3. **Decision**: A one-sentence summary of the decision.
4. **Description/Reasoning**: A brief summary of why the decision was made.
5. **Made By**: The name or team who made the decision.
6. **Decision Record or RFC where used or Other details**: A link to the work item or additional documentation.
