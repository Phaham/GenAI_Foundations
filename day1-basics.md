# Day 1: Introduction to Generative AI

**Date:** 24 December 2026 · **Course:** [Generative AI for Everyone](https://www.deeplearning.ai/courses/generative-ai-for-everyone/) by Andrew Ng, Week 1

## 1. What is Generative AI?

Generative AI is AI that **creates content**: text, images, audio and video. ChatGPT, Claude and Gemini are familiar examples.

The difference from older AI is easiest for me to see with one set of student feedback:

| Task | Type |
|---|---|
| Label each comment as positive or negative | Predicting a label |
| Write a reply to each comment | Generating new content |

**AI is a general purpose technology.** Like electricity or the internet, it has no single use. The same model can draft an email, explain a concept and summarise a report.

## 2. Where it comes from: supervised learning

Supervised learning means learning to go from an input **A** to an output **B**, using many solved examples.

| Input (A) | Output (B) | Use |
|---|---|---|
| Email | Spam or not | Spam filter |
| Ad and user details | Click or not | Online advertising |
| Audio | Text | Speech recognition |
| Review | Positive or negative | Reputation monitoring |

For years, the recipe was: collect labelled data, train a model, deploy it. Researchers found that **bigger models trained on more data kept getting better**, and this led to today's LLMs.

## 3. How a Large Language Model works

An LLM uses supervised learning to **predict the next word**, again and again.

One training sentence, "My favourite food is a bagel with cream cheese", gives many examples:

| Input (A) | Output (B) |
|---|---|
| My favourite food is a | bagel |
| My favourite food is a bagel | with |
| My favourite food is a bagel with | cream |
| My favourite food is a bagel with cream | cheese |

After training on hundreds of billions of words, the model can continue almost any text.

**Important point:** the model produces what is *likely* to come next. Likely is not the same as true. This one idea explains most of its mistakes.

Models actually work with **tokens**, which are words or pieces of words. A rough rule is that 100 tokens are about 75 English words.

## 4. LLMs as a thought partner

I can use an LLM like a colleague to think with:

- **Explain:** "Explain recursion to a first-year student using a daily-life example."
- **Brainstorm:** "Give me 10 project ideas on data handling."
- **Rewrite:** "Make this notice shorter and more polite."

**Web search or LLM?** For high-stakes facts, such as a medicine dose, I should go to a trusted website. For something with little good material online, or where I want ideas and back-and-forth, an LLM helps more.

## 5. What LLMs are used for

There are two ways to use them: through a **web interface** (I type and read the answer) or inside **software** (a program sends text to the model automatically).

### Writing
Brainstorming, drafting, translating.

A vague request gives generic text. "Write a notice about the lab" is weak. "Write a 60-word notice telling second-year students that Friday's lab moves to Room 12 at 2 pm" is usable.

### Reading
The input is long and the output is usually short.

- Proofreading a question paper
- Summarising a long discussion
- Sorting emails: "Is this a complaint? Which department should get it?"
- Tracking whether reviews are becoming more positive or negative

### Chatting
General chatbots, or special ones for IT help, travel or course doubts.

A bot can have different levels of independence:

1. A human answers, with no bot.
2. The bot suggests a reply and a human approves it (**human in the loop**).
3. The bot handles easy questions and passes hard ones to a human (**triage**).
4. The bot answers on its own.

A safe way to launch is to test inside the team first, keep a human checking, then let it answer users directly.

## 6. What LLMs can and cannot do

**My test:** could a smart fresh college graduate do this with only the instructions in my prompt, no internet and no background about my college?

| Request | Possible? | Why |
|---|---|---|
| Check an email for politeness | Yes | General language skill |
| Write about our college's new lab, given only its name | Not well | No details provided |
| Same request, with the lab's details pasted in | Yes | Context supplied |

### Limitations

| Limitation | What it means | What I can do |
|---|---|---|
| Knowledge cutoff | Training stops at a date | Use a tool with web search, or give it the information |
| Hallucination | Confidently invents facts, quotes or references | Verify against a reliable source |
| Context length | Limit on how much text fits in input and output | Split long documents |
| No memory of its own | The model does not learn from my chats by itself | Give the background again, or use a memory or project feature |
| Structured data | Weaker with large tables of numbers | Use spreadsheets, code or supervised learning |
| Bias and toxicity | Can repeat unfair patterns from training data | Review before using it with students |

Some apps add search, memory or code tools around the model, which reduces some of these limits.

## 7. Prompting tips

**1. Be detailed and specific**

- Before: `Make a quiz on loops.`
- After: `I teach first-year students who know basic C. Create 5 MCQs on for and while loops, 2 easy, 2 medium and 1 hard. Give the answer and a one-line explanation for each.`

The second prompt tells the model the audience, topic, number, difficulty and format.

**2. Guide the model through steps**

```text
Help me plan a lesson on stacks.
Step 1: List three daily-life examples of a stack.
Step 2: Pick the easiest one and explain push and pop with it.
Step 3: Write two questions to check understanding.
```

**3. Experiment and iterate**

There is no perfect first prompt. I start simple, read the answer, then fix what is missing: "Use simpler words", "Add an example", "Make question 3 harder".

**Caution:** never paste confidential data such as student records, and check the output before using it.

## 8. Image generation

Most image generators use a **diffusion model**.

- **Training:** take a picture, add noise to it step by step until it is pure noise, and teach the model to reverse one step at a time.
- **Generating:** start from random noise and a prompt such as "a red apple". The model removes noise repeatedly until a picture appears.

So it is still supervised learning: the input is a noisier image and the output is a slightly cleaner one.

## Quick revision

**Why can an LLM give a wrong answer confidently?**
It predicts likely text and does not automatically check facts.

**What are writing, reading and chatting?**
Creating text, understanding or processing text, and holding a conversation.

**How do I improve a weak prompt?**
Add context, state the task and format, break it into steps, and iterate.

**What is human in the loop?**
A person checks the AI's output before it is used.

**How does a diffusion model make an image?**
It starts with noise and removes it gradually, guided by the prompt.