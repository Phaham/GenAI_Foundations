# Day 2: Generative AI Projects

**Course:** [Generative AI for Everyone](https://www.deeplearning.ai/courses/generative-ai-for-everyone/) by Andrew Ng, Week 2

## 1. Using GenAI inside software

Yesterday I used LLMs by typing into a chat window. A software application sends the prompt **from code**, so it can repeat a task thousands of times.

| Type | Example |
|---|---|
| Writing | A bot that answers "Is there parking for staff?" |
| Reading | Marking restaurant reviews positive or negative |
| Chatting | A food ordering bot |

### Old way and new way

Task: monitor a restaurant's reputation from its reviews.

| Supervised learning | Prompt-based |
|---|---|
| Collect labelled reviews (about 1 month) | Write the prompt (minutes or hours) |
| Train a model (about 3 months) | |
| Deploy (about 3 months) | Deploy (hours or days) |

The big change is that I can **describe** the task instead of training a model for it.

## 2. Trying it in code

The idea is: build a prompt, send it, read the reply, then loop over many reviews.

```python
import os
from openai import OpenAI

client = OpenAI()  # reads OPENAI_API_KEY from the environment
MODEL = os.getenv("OPENAI_MODEL")  # set this to a current model name

def llm_response(prompt):
    response = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": prompt}],
    )
    return response.choices[0].message.content

reviews = [
    "The mochi is excellent!",
    "Not worth the 3 month wait for a reservation.",
    "The pasta was cold.",
]

counts = {"positive": 0, "negative": 0}
for review in reviews:
    prompt = f"""Classify the review as positive or negative.
Answer with one word in lowercase.
Review: {review}"""
    label = llm_response(prompt).strip().lower().rstrip(".")
    if label in counts:
        counts[label] += 1
    else:
        print("Unexpected answer:", label)

print(counts)
```

What I should remember:

- Asking for **one word** makes the output easy to count.
- A model may not follow the format, so the code checks for that.
- An API key is a password. It must never be pushed to GitHub.
- Older examples use `openai.ChatCompletion.create`, which no longer works in version 1.0 and later of the library.

## 3. Lifecycle of a GenAI project

```mermaid
flowchart LR
    A[Scope] --> B[Build or improve]
    B --> C[Internal evaluation]
    C --> D[Deploy and monitor]
    C -->|mistakes found| B
    D -->|mistakes found| B
```

Building with GenAI is **experimental**: build a prototype, find mistakes, fix them, repeat.

**Review classifier:** "The custard tart was amazing!" is marked positive, which is correct. "My pasta was cold" is also marked positive, which is wrong. Testing shows where to improve.

**Food order bot:**

| Stage | What happens | What it reveals |
|---|---|---|
| Team testing | Bot says there are no mushrooms (wrong) | Fix before customers see it |
| Live use | A customer asks for a cheeseburger's calories and the bot does not know | Give the bot the menu's nutrition data |

### Ways to improve, roughly from easiest to hardest

1. **Prompting:** clearer instructions.
2. **RAG:** give the model outside documents.
3. **Fine-tuning:** adapt the model to the task.
4. **Pretraining:** train a model from scratch.

## 4. Cost intuition

LLM APIs charge per **token**, for both input (my prompt) and output (the reply). Roughly 1 token = ¾ of a word.

**How much to keep one person reading for an hour?**

- Reading speed of 250 words per minute × 60 = 15,000 words of output
- Assume the prompts add another 15,000 words
- 30,000 words ≈ 40,000 tokens
- At $0.002 per 1,000 tokens: 40 × 0.002 = **$0.08**

The price is an old example from the course (2023). Current prices differ by model, so I should check the provider's pricing page. The method stays the same.

## 5. Retrieval Augmented Generation (RAG)

A general chatbot cannot answer "Is there parking for employees?" because it does not know my workplace. RAG fixes this in three steps:

1. **Retrieve:** search the documents for the relevant part (here, the parking policy).
2. **Augment:** paste that text into the prompt.
3. **Generate:** the model answers using it.

```text
Use the following context to answer the question.
Context: All employees may park on levels 1 and 2 of the office lot.
Question: Is there parking for employees?
```

It is like an **open-book exam**. Uses include chatting with a PDF, answering from a website's articles and AI web search.

**Big idea:** treat the LLM as a **reasoning engine** that reads what I give it, not as a store of all facts. RAG reduces wrong answers but does not remove them, so linking the source document helps.

## 6. Fine-tuning

Pretraining teaches a model from hundreds of billions of words. Fine-tuning continues training on a much smaller set, from thousands to tens of thousands of words or examples.

| Why fine-tune | Example |
|---|---|
| A style that is hard to describe in a prompt | Summarising support calls in a fixed format |
| Copying a voice | Writing the way a particular speaker talks |
| Special language | Medical notes, legal or financial documents |
| Using a smaller model | Cheaper and faster, can run on a laptop or phone |

A large model (100B+ parameters) can do review classification from a prompt alone. A small one (about 1B) can be fine-tuned with around 500 to 1,000 examples to do the same job.

**RAG or fine-tuning?** RAG is for giving *facts*, especially ones that change. Fine-tuning is for teaching a *style or skill*.

## 7. Pretraining an LLM

Training a general LLM from scratch can cost tens of millions of dollars, takes months and needs huge data. For one application it is the **last resort**, worth considering only for a very specialised field.

## 8. Choosing a model

| Size | Good at | Example use |
|---|---|---|
| About 1B parameters | Pattern matching, basic knowledge | Review sentiment |
| About 10B | More knowledge, basic instructions | Food order bot |
| 100B+ | Rich knowledge, complex reasoning | Brainstorming partner |

| Closed source (through the cloud) | Open source |
|---|---|
| Easy to use | Full control |
| Usually the most powerful | Can run on my own machines |
| Relatively cheap | Better control of private data |
| Risk of vendor lock-in | I manage the setup |

These sizes are rough guides. The practical method is to try a few models on my own examples.

## 9. How LLMs follow instructions (optional)

A model that only predicts the next word might answer "What is the capital of France?" with "What is the capital of Germany?", because it has seen lists of quiz questions.

- **Instruction tuning:** fine-tune on good question and answer pairs, so it learns to answer.
- **RLHF** (Reinforcement Learning from Human Feedback): aims for **Helpful, Honest, Harmless** answers.
  1. Humans score answers, and a *reward model* learns to predict those scores.
  2. The LLM is trained further to produce higher-scoring answers.

| Answer to "How do I apply for a job?" | Score |
|---|---|
| "I'm happy to help! Here are some steps..." | 5 |
| "Just try your best!" | 3 |
| "It's hopeless, why bother?" | 1 |

## 10. Tools and agents (optional)

**Tools** let an LLM ask other software to do things.

- *Ordering:* the model produces an order command for the restaurant system. The user should confirm before being charged.
- *Maths:* LLMs can get precise calculations wrong. For $100 at 5% for 8 years, the model writes `CALCULATOR(100 * 1.05^8)` and the calculator returns about **147.75**.

**Agents** use an LLM to plan and carry out several steps. To research competitors: search for them, visit each website, then summarise each one. The course calls this cutting-edge and not yet mature, and the field has moved quickly since it was recorded.

## Quick revision

**What are the three steps of RAG?**
Retrieve, augment the prompt, generate.

**When would I fine-tune?**
When the style or skill is hard to put in a prompt, or I want a smaller model to do the job.

**Why is pretraining a last resort?**
It is very costly and slow.

**What am I charged for?**
Input and output tokens.

**What is the difference between a tool and an agent?**
A tool does one action for the model. An agent plans and chains many actions.