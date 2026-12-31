# Day 10: Search and Image Generation Applications

**Source:** [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners), Lessons 8 and 9

## Part A: Search

### 1. Keyword or semantic search

| Query | Keyword search | Semantic search |
|---|---|---|
| "my dream car" | Pages about dreams and cars | Pages about buying an ideal car |

Semantic search matches **meaning**. It does this with **embeddings**, lists of numbers (vectors) that represent text. The lesson's vectors have 1,536 numbers.

### 2. Building the index
The lesson indexes video transcripts so a student's question can open the right moment in a video.

1. Get the transcript.
2. Cut it into **chunks** of about 3 minutes, with about 20 words of **overlap** so ideas are not cut off.
3. Summarise each chunk.
4. Create an embedding for each chunk.
5. Store it all. The lesson uses a JSON file; real systems use a **vector database** such as Pinecone, Weaviate or Redis.

### 3. Cosine similarity
It measures the angle between two vectors. A value nearer 1 means they point the same way.

```python
import math

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (math.hypot(*a) * math.hypot(*b))

query = [1, 1, 0]                       # made-up vectors
notes = {"stacks": [2, 2, 0], "cooking": [0, 1, 3]}
for name, vec in notes.items():
    print(name, round(cosine(query, vec), 2))
```

Output: `stacks 1.0`, `cooking 0.22`. The stacks vector is longer than the query but points the same way, so it scores highest.

### 4. Search over my own notes (a first RAG)

This finds the most relevant sections of my `days/*.md` files and answers from them.

```python
import glob
import math
import os
from openai import OpenAI

client = OpenAI()

def embed(texts):
    result = client.embeddings.create(model="text-embedding-3-small", input=texts)
    return [item.embedding for item in result.data]

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (math.hypot(*a) * math.hypot(*b))

chunks = []
for path in glob.glob("days/*.md"):
    with open(path, encoding="utf-8") as f:
        for section in f.read().split("\n## "):
            chunks.append(f"[{path}]\n{section}")

vectors = embed(chunks)
question = input("Question: ")
q = embed([question])[0]
best = sorted(zip(chunks, vectors), key=lambda c: cosine(q, c[1]), reverse=True)[:3]
context = "\n\n".join(chunk for chunk, _ in best)

response = client.responses.create(
    model=os.environ["OPENAI_MODEL"],
    instructions="Answer only from the notes and name the file. "
                 "If the answer is not there, say so.",
    input=f"<notes>\n{context}\n</notes>\nQuestion: {question}",
    store=False,
)
print(response.output_text)
```

## Part B: Image generation

### 5. Generating an image
Image models such as OpenAI's `gpt-image` family turn a prompt into a picture using diffusion (Day 1). They return the image as **base64** text, which I decode and save.

```python
import base64
import os
from openai import OpenAI

client = OpenAI()
result = client.images.generate(
    model=os.environ["OPENAI_IMAGE_MODEL"],
    prompt="A labelled-style illustration of a stack of plates for a lesson",
    size="1024x1024",
)
with open("stack.png", "wb") as f:
    f.write(base64.b64decode(result.data[0].b64_json))
```

- There is no temperature setting; the same prompt still gives different images.
- A more specific prompt reduces variety.
- Each request costs money, and model names get retired, so I keep the name in `.env`.

### 6. Editing with a mask
A **mask** is a PNG of the same size whose transparent area marks what to change. Example: keep a classroom photo and replace only the blank board. This is called **inpainting**.

### 7. Guardrails with a metaprompt
Text added before the user's prompt:

```text
Create images suitable for school students.
Refuse requests involving violence or adult content.
```

A metaprompt is one layer only. It should be combined with platform content filters and human review.

## Quick revision

**Why chunk documents?**
To retrieve just the relevant part and stay within limits.

**Why overlap chunks?**
So meaning at the boundary is not lost.

**What does cosine similarity compare?**
The direction of two vectors.

**How do I reduce wrong answers in a RAG bot?**
Restrict it to retrieved text, allow "not in the notes", show the source and test with known questions.