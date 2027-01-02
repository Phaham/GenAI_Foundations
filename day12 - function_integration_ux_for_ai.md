# Day 12: Function Calling and UX for AI Apps

**Source:** [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners), Lessons 11 and 12

## Part A: Function calling

### 1. Why it is needed
Asked for JSON, a model may return a GPA as `"3.7"` for one student and `"3.8 GPA"` for another. It also cannot fetch live data by itself. **Function calling** lets the model fill in a defined set of fields that my code can use.

**The model does not run the function.** It returns the name and arguments; my code runs it.

A neat format is not the same as complete data: in the lesson, a student in two clubs has only one listed.

### 2. The three steps
1. Send the question with a list of tools (name, description, parameters).
2. Run the function the model asks for.
3. Send back the result so the model can answer.

### 3. Example

```python
import json
import os
from openai import OpenAI

client = OpenAI()
MODEL = os.environ["OPENAI_MODEL"]
COURSES = {"beginner": ["C Basics"], "intermediate": ["Data Structures"]}

tools = [{
    "type": "function",
    "name": "search_courses",
    "description": "Find courses for a learner's level",
    "parameters": {
        "type": "object",
        "properties": {
            "level": {"type": "string", "enum": ["beginner", "intermediate"]}
        },
        "required": ["level"],
        "additionalProperties": False,
    },
    "strict": True,
}]

messages = [{"role": "user", "content": "I am new to coding. What should I take?"}]
response = client.responses.create(model=MODEL, input=messages, tools=tools)
messages += response.output

for item in response.output:
    if item.type == "function_call" and item.name == "search_courses":
        args = json.loads(item.arguments)
        result = COURSES.get(args["level"], [])
        messages.append({
            "type": "function_call_output",
            "call_id": item.call_id,
            "output": json.dumps(result),
        })

final = client.responses.create(model=MODEL, input=messages, tools=tools)
print(final.output_text)
```

### 4. What to check
- The lesson's sample search for **beginner Azure** courses returns cryptography, TensorFlow and Rust modules. A successful call does not mean relevant results.
- Handle no results, missing values and API errors.
- Ask for confirmation before actions such as sending an email.
- Tool definitions use up tokens.

## Part B: UX for AI applications

### 5. A good AI app is

| Quality | Meaning |
|---|---|
| Useful | Does the job it is meant for |
| Reliable | Works consistently and handles errors |
| Accessible | Usable by people with different abilities |
| Pleasant | People want to come back |

Not every problem needs AI.

### 6. Trust

| Mistrust | Overtrust |
|---|---|
| Users reject the tool | Users stop checking it |
| "It is always wrong" | A teacher releases AI grades unread |

Two ways to build the right level of trust:
- **Explainability:** say it is AI, what it can and cannot do, and how it reached an answer, in simple words.
- **Control:** let users edit outputs, change tone or length, and choose which data is used.

### 7. Feedback and errors
- Add thumbs up and down.
- Explain errors without blaming the user.
- Say clearly when something is out of scope: "I can help with C and data structures, not geography."

## Quick revision

**Who executes a function call?**
My application.

**Does valid JSON mean a correct answer?**
No. The values still need checking.

**What is overtrust?**
Relying on AI more than its ability justifies.

**Name two ways to support trust.**
Explainability and control.