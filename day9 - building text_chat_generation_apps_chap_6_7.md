# Day 9: Text Generation and Chat Applications

**Source:** [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners), Lessons 6 and 7

## 1. What a text generation app changes

A normal app accepts fixed commands or buttons. A GenAI app accepts **natural language**, so users can ask in their own words.

I can call a model through the raw **API** (web requests) or a **library** such as `openai`, which wraps those requests. LangChain and Semantic Kernel work at a higher level.

## 2. A small study buddy

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install openai python-dotenv
```

Keep secrets in a `.env` file, and add `.env` to `.gitignore`:

```text
OPENAI_API_KEY=your-key
OPENAI_MODEL=a-current-model-name
```

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
client = OpenAI()
history = [{"role": "system", "content":
            "You are a study buddy. Explain simply, give one example, "
            "and say when you are not sure."}]

while True:
    question = input("You: ").strip()
    if question.lower() in ("exit", "quit"):
        break
    history.append({"role": "user", "content": question})
    response = client.responses.create(
        model=os.environ["OPENAI_MODEL"],
        input=history,
        max_output_tokens=800,
        store=False,
    )
    answer = response.output_text
    history.append({"role": "assistant", "content": answer})
    print("Buddy:", answer)
```

- The `history` list is what gives the chat its memory.
- It grows every turn, so cost rises. A long app should trim or summarise it.
- `max_output_tokens` limits length. Too low can cut off the answer, and reasoning tokens also count.

## 3. Lesson from the recipe generator

The app fills a prompt from user input (number, ingredients, filter), then feeds the result into a second prompt for a shopping list. That is chaining.

**What I noticed:** the sample output for the filter "no milk" still lists milk and cheese, and the "sugar" filter example still includes sugar. **A filter written in a prompt is not a guarantee.** For allergies, the code must check the result and a person must confirm it.

## 4. Chatbot or AI chat application?

| Chatbot | GenAI chat application |
|---|---|
| Rule-based, task-focused | Understands context |
| Fixed functions | Open-ended conversation |
| "Press 1 for fees" | "I missed the fee date, what now?" |

## 5. Good user experience
- Let users ask for clarification.
- Let them clear or control the context, and decide how long it is stored.
- Personalise, for example with custom instructions.
- **Accessibility:** resizable text and screen readers, captions, keyboard navigation, simple language.

## 6. Writing a system message

| Include | Study buddy example |
|---|---|
| Who it serves and its limits | "First-year students. Course topics only." |
| Output format | "Explanation, example, one question." |
| Example behaviour | One sample exchange |
| Guardrails | "Give hints for assignments, not full answers." |

## 7. Domain-specific models
A general model may be weak or out of date in a specialised field such as medicine. Options are a domain-specific model or fine-tuning. For recent facts, RAG also helps.

## 8. Metrics to watch

| Metric | Meaning |
|---|---|
| Uptime | How often the app is available |
| Response time | How long a reply takes |
| Error rate | How often it gets things wrong |
| User satisfaction | What users report |
| Perplexity | How well the model predicts text (lower is better) |

**Precision, recall and F1.** A bot marks 8 doubts as urgent and 6 really are. There were 12 urgent doubts in total.

- Precision = 6 / 8 = **0.75** (how many flags were right)
- Recall = 6 / 12 = **0.50** (how many urgent ones were found)
- F1 = 2 × 0.75 × 0.50 / (0.75 + 0.50) = **0.60**

## Quick revision

**How does a chat app remember?**
It sends the earlier messages again.

**Why use environment variables?**
To keep keys out of the code and GitHub.

**Precision or recall?**
Precision asks how many flags were correct. Recall asks how many real cases were caught.