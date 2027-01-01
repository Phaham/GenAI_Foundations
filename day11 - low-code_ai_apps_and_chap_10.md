# Day 11: Low-Code AI Applications

**Source:** [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners), Lesson 10

## 1. What is low-code?
Building apps by dragging components and describing needs, with little or no code. With GenAI, I can say in plain language what I want and get a first version to edit.

## 2. Microsoft Power Platform

| Product | Use | Education example |
|---|---|---|
| Power Apps | Build apps | Assignment tracker |
| Power Automate | Automate workflows | Email when work is submitted |
| Power BI | Dashboards | Submission trends |
| Power Pages | Websites | Course portal |
| Copilot Studio | Build agents | Course doubt helper |

**Copilot** builds from my description. **AI Builder** adds AI models to apps and flows. **Dataverse** stores the data in secure tables with role-based access.

## 3. An app from a description
Prompt: "Build an app to track and manage student assignments."

1. Copilot suggests a table and sample data.
2. I refine it: "Add a column for student email."
3. Create the app and add screens by prompting.
4. Check it, save and share.

The app should let me add, view, update and delete assignments, and separate graded from ungraded ones.

## 4. A workflow
A flow has a **trigger** (what starts it) and **actions** (what it does).

```mermaid
flowchart LR
    A[Email with invoice arrives] --> B[AI extracts details]
    B --> C[Add row to table, status Pending]
    C --> D[Person checks the details]
    D --> E[Notify finance team]
```

The person checking is a step I would keep, because extraction can be wrong.

## 5. AI Builder models

| Prebuilt | Custom |
|---|---|
| Ready to use, trained by Microsoft | Trained or brought by me |
| Sentiment, language detection, text recognition, invoice processing | For my own kind of data |

There is also a text generation action for things like drafting email replies.

## 6. Agents in Copilot Studio
- **Knowledge:** answers grounded in websites or uploaded files.
- **Actions:** connectors, flows and APIs, including **MCP** (Model Context Protocol) servers, a standard way to connect AI to tools and data.
- **Orchestration:** it decides which knowledge and actions to use.
- **Autonomous agents:** start from an event, such as a new file, without a chat.

## 7. Chatbot, workflow or agent?

| | Who decides the steps | Example |
|---|---|---|
| Chatbot | Responds turn by turn | Answers "When is the quiz?" |
| Workflow | Fixed in advance by me | On submission, send a receipt |
| Agent | The AI plans within its permissions | Checks deadlines, finds who is late, drafts reminders |

Agents need limited permissions and human approval for actions that affect people. Student emails and marks are private data.

## Quick revision

**Trigger or action?**
The trigger starts the flow; actions are the steps.

**When is a fixed workflow better than an agent?**
When the steps are always the same and must be predictable.

**What makes a system agentic?**
It chooses steps and uses tools to reach a goal.