# Day 3: AI Fluency

**Course:** [AI Fluency: Framework and Foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations/introduction-to-ai-fluency) (Claude Academy)

How GenAI works and its limits are in my Day 1 and Day 2 notes, so this page is about **how to work with AI well**.

## 1. What is AI Fluency?

It means working with AI in ways that are **effective, efficient, ethical and safe**. Knowing prompt tricks is only one part. The skill is judgement, which stays useful even when the tools change.

## 2. Three ways of working with AI

| Mode | Who does what | Example |
|---|---|---|
| Automation | AI does a specific task on my instruction | "Turn these marks into grade letters using this scale" |
| Augmentation | AI and I think and create together | Planning a lesson through back-and-forth discussion |
| Agency | I set up the AI's knowledge and behaviour, and it works on its own for me | A doubt-solving bot for students that gives hints first |

## 3. The 4D framework

| D | Question I ask |
|---|---|
| **Delegation** | Should AI do this, should I, or both? |
| **Description** | Have I explained what I want? |
| **Discernment** | Is what I got any good? |
| **Diligence** | Am I using it responsibly? |

## 4. Delegation

| Part | Meaning | Example: preparing a quiz |
|---|---|---|
| Problem awareness | Know the goal before opening the chat | Check whether students can *trace* a loop, not just define it |
| Platform awareness | Know what the tool can and cannot do | It drafts questions quickly, but answer keys need checking |
| Task delegation | Split the work | AI drafts, I verify and choose, I set the marks |

Good delegation needs both **subject knowledge** and **knowledge of AI**. The aim is not to hand over everything.

A delegation plan I can reuse:

| Task | Owner | Reason |
|---|---|---|
| Decide learning objectives | Me | I know my class |
| Draft 15 questions | AI | Fast at producing options |
| Pick the best 10 | Me with AI | It can compare, I decide |
| Verify answers | Me | I am accountable |

## 5. Description

AI cannot read my mind. There are three things to describe.

| Type | What it covers | Example line |
|---|---|---|
| Product | The output: format, audience, length, style | "10 MCQs for first-year students, one correct option each" |
| Process | How to approach it | "First list common mistakes, then build wrong options from them" |
| Performance | How to behave with me | "Be direct and tell me if a question is weak" |

## 6. Prompting techniques

The course gives six. Context and step-by-step tasks are already in my Day 1 notes, so these are the other four.

### Show examples
Giving no example is **zero-shot**. Giving one or more is **few-shot**.

```text
Write feedback in this style.
Example: "Your logic is right. Next, check what happens when the list is empty."
Now write feedback for code that loops one time too many.
```

Zero-shot suits simple, common tasks. Few-shot suits a particular style or format.

### Specify constraints
"Under 80 words, three bullet points, no jargon."

### Ask the AI to think first
```text
Before giving marks, work through the student's code line by line,
note any errors, and only then suggest a score out of 10.
```
This is often linked with **chain-of-thought** prompting: reasoning first, answer after.

### Define a role or tone
"Act as a patient tutor. Give hints and do not reveal the full answer."

### Bonus: ask AI to improve the prompt
```text
I want a rubric for a mini project. Ask me questions first,
then rewrite my request as a better prompt.
```

## 7. Discernment

Discernment is the other side of Description: I judge what comes back.

| Type | What I check | Warning sign |
|---|---|---|
| Product | Accuracy, relevance, level, coherence | A quiz with two correct options |
| Process | How it reached the answer | Skipped steps, faulty logic, ignored instruction |
| Performance | How it behaved with me | Too long, or agreeing without questioning |

**It depends on my expertise.** I can spot a weak explanation in my own subject far more easily than in an unfamiliar one, so unfamiliar topics need more checking.

## 8. The Description-Discernment loop

```mermaid
flowchart LR
    A[Describe] --> B[AI responds]
    B --> C[Discern]
    C -->|not good enough| D[Refine]
    D --> B
    C -->|good| E[Add my judgement and finalise]
```

| Turn | What happens |
|---|---|
| Describe | "Explain stacks to a beginner in 100 words." |
| Discern | The explanation uses "LIFO" without explaining it |
| Refine | "Explain LIFO using a pile of plates." |
| Finalise | I add an example from my own class |

Specific feedback works better than "make it better".

## 9. Diligence

| Type | Meaning | In a classroom |
|---|---|---|
| Creation | Choose tools and share data carefully | No student names or marks in a public chatbot |
| Transparency | Be honest about AI's role | Tell students when material was AI-assisted |
| Deployment | Own what I share | Check every answer key before using it |

Rules differ between personal, academic and workplace use, so I should check what applies to me.

### Diligence statement for this journal

> These notes were drafted with Claude, an AI assistant, from course material. I am responsible for checking them and for any errors that remain.

## Quick revision

**What are the 4Ds?**
Delegation, Description, Discernment, Diligence.

**Automation or augmentation?**
Automation is AI doing a task I specify. Augmentation is working it out together.

**Zero-shot or few-shot?**
Few-shot when style or format is easier to show than to explain.

**Who is responsible for AI-assisted work?**
The person who uses or shares it.