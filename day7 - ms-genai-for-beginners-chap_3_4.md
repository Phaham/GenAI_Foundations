# Day 7: Responsible AI and Prompt Construction

**Source:** [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners), Lessons 3 and 4

## Part A: Using GenAI responsibly

### 1. Six principles (Microsoft)

| Principle | Question for a student-facing tool |
|---|---|
| Fairness | Does it treat all groups of students equally? |
| Inclusiveness | Can different kinds of learners use it? |
| Reliability and safety | Does it behave safely and consistently? |
| Privacy and security | Is student data protected? |
| Transparency | Do students know it is AI and what it cannot do? |
| Accountability | Which person answers for it? |

### 2. What can go wrong
- **Hallucination:** a confident but wrong history answer can be accepted by a beginner as fact.
- **Harmful content:** hateful, violent, sexual or self-harm related output.
- **Unfairness:** reinforcing stereotypes or excluding groups.

### 3. Measure, mitigate, evaluate, operate

**Measure:** test with the prompts real students are likely to type, including awkward ones.

**Mitigate in four layers:**

| Layer | Example |
|---|---|
| Model | Pick one suited to the narrow task |
| Safety system | Content filters, jailbreak and bot detection |
| Metaprompt and grounding | "Answer only from the course notes" (with RAG) |
| User experience | Limit inputs and state the limits clearly |

**Evaluate:** accuracy, relevance, similarity to expected answers and **groundedness** (is it supported by the sources?).

**Operate:** involve legal and security people, and plan for incidents and rollback.

### 4. Assigning accountability

For each risk, decide before launch:

| Item | Example: AI suggests homework grades |
|---|---|
| Accountable owner (a role) | Course coordinator |
| Approval point | Teacher approves every grade before students see it |
| Evidence kept | Test results, overrides, model and prompt versions |
| Stop condition | One unfair grade is confirmed |
| Rollback owner | Technical lead switches it off; teachers grade by hand |

"The team is responsible" is not enough. Someone must be able to say no.

## Part B: Prompt construction

Day 5 covers the main techniques. These are the additions.

### 5. Parts of a prompt

| Part | Role | Example |
|---|---|---|
| Instruction | What to do | "Summarise in 2 sentences" |
| Primary content | What to act on | The chapter text |
| Supporting content | Extra guidance | "Focus on these 3 keywords" |

### 6. Cues
A cue is the start of the answer, which nudges the format.

```text
<text>{CHAPTER}</text>
Summarise the text above.
Top 3 things to remember:
1.
```

This is written inside my own prompt. It is different from API prefilling, which newer Claude models reject.

### 7. Conversation history
The chat API does not remember earlier turns by itself, so they are sent again.

```text
user: Who won the 2011 Cricket World Cup?
assistant: India.
user: Where was the final played?
```

"The final" only makes sense because of the earlier turns.

### 8. More best practices
- **Double down:** repeat a key instruction before and after long content.
- **Order matters:** changing the order of content or examples can change the answer, so test it.

### 9. Fabrication
The course prefers **fabrication** to "hallucination", to avoid describing the model as human. Asked for a lesson plan on an invented event, such as "the Martian War of 2076", a model may write one that sounds real. A safer prompt:

```text
If this event is not real or you are unsure, say so before writing anything.
```

## Quick revision

**Name the six principles.**
Fairness, inclusiveness, reliability and safety, privacy and security, transparency, accountability.

**What are the four mitigation layers?**
Model, safety system, metaprompt and grounding, user experience.

**What is a stop condition?**
An agreed signal to pause the feature.

**Primary or supporting content?**
Primary is what the model works on. Supporting shapes how it does it.