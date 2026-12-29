# Day 8: Advanced Prompting

**Source:** [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners), Lesson 5

Zero-shot, few-shot and templates are in my earlier notes.

## 1. Chain-of-thought, with a worked example

> Alice has 5 apples, throws 3, gives 2 to Bob, and Bob gives one back. How many does she have?

A quick answer can be wrong. Showing a solved example first helps:

```text
Lisa has 7 apples, throws 1, gives 4 to Bart and Bart gives 1 back.
7 - 1 = 6, 6 - 4 = 2, 2 + 1 = 3

Now solve the Alice problem the same way.
```

5 - 3 = 2, 2 - 2 = 0, 0 + 1 = **1**

## 2. Generated knowledge
Put facts in the prompt, such as my own data, so the answer is based on them.

```text
Courses: C Basics (4 weeks, beginner), Data Structures (8 weeks, intermediate)
Student: new to programming, has 5 weeks.
Suggest only courses that fit both conditions.
```

**Check the constraints.** The lesson's insurance example has a budget of $1,000, but the first suggested package totals $1,200. It also adds life insurance, which the improved prompt excludes. I should check totals myself.

## 3. Least-to-most
Split a big problem into smaller ones and solve them from easiest to hardest, using earlier answers.

1. "What is a single node in a linked list?"
2. "Using that, how do I traverse the list?"
3. "Using traversal, how do I delete a node?"

## 4. Self-refine
Ask, critique, improve, repeat.

Starting code:

```python
from flask import Flask, request

app = Flask(__name__)

@app.route("/")
def hello():
    name = request.args.get("name", "World")
    return f"Hello, {name}!"
```

Prompt: `Suggest up to 2 security improvements and apply them.`

One important fix is escaping user input, so a visitor cannot inject a script into the page:

```python
from flask import Flask, request
from markupsafe import escape

app = Flask(__name__)

@app.route("/")
def hello():
    name = request.args.get("name", "World")[:50]
    return f"Hello, {escape(name)}!"
```

Limiting the number and type of improvements keeps the answer focused. Not every suggestion is useful, so I judge each one.

## 5. Maieutic prompting
Ask for an answer, then ask the model to explain each part. Drop parts that contradict each other.

| Turn | Prompt |
|---|---|
| 1 | "Is binary search suitable for a linked list?" |
| 2 | "Explain how you reach the middle element." |
| 3 | "Does that agree with your first answer?" |

Consistency raises my confidence but does **not** prove the answer is correct.

## 6. Varying the output

| Temperature | Result | Use for |
|---|---|---|
| Low (about 0.1) | Similar each run | Code, answer keys |
| High (about 0.9) | More varied | Ideas, stories |

The lesson gives a range of 0 to 1 with a default of 0.7. Ranges and defaults differ between APIs (OpenAI's goes up to 2), so I check the documentation. Low temperature does not guarantee identical or correct answers.

Other controls: **top-p** and **top-k** limit which tokens can be chosen.

## Quick revision

**Self-refine or maieutic?**
Self-refine improves an answer. Maieutic tests it by asking for explanations.

**Chain-of-thought or least-to-most?**
Chain-of-thought reasons step by step. Least-to-most solves separate subproblems in order.

**Does temperature 0 make an answer true?**
No. It only makes it more predictable.