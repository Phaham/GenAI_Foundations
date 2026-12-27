# Day 6: Generative AI for Beginners, Lessons 1 and 2

**Source:** [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)

The course follows a fictional education startup that wants to make learning accessible and personalised for every learner.

## 1. How we got to Generative AI

| Stage | How it worked | Limit |
|---|---|---|
| Rule-based chatbots (from the 1960s) | Keywords triggered answers from an expert knowledge base | Did not scale |
| Machine learning (1990s) | Learned from text and label pairs, e.g. finding a message's intent | Mostly classified text |
| Neural networks (RNNs) | Used the context of a word in a sentence; powered virtual assistants | Struggled with long text |
| Transformers | Attention over much longer text | Basis of today's LLMs |

**Attention** means giving more weight to the relevant parts of the input, wherever they are. In "The student gave the teacher her notebook because **it** was full", attention helps link "it" to "notebook".

## 2. Text to numbers

The tokenizer splits text into tokens and maps each to a number called a **token index**. The model works with these numbers.

```text
"Students learn quickly" → ["Students", " learn", " quickly"] → [id1, id2, id3]
```

(The split is only illustrative.)

The input is a **prompt** and the output is a **completion**, because the model completes the text. If a reply stops mid-sentence, it may have hit the length limit.

**Temperature** sets how random the choice of the next token is. For an answer key I want it low; for story ideas, higher. Some newer models do not let me change it.

## 3. Types of models

| Type | What it does | Education example |
|---|---|---|
| Text and code | Writes, summarises, fixes code | Feedback on a program |
| Embeddings | Turns text into numbers that capture meaning | Finding notes similar to a doubt |
| Image generation | Creates or edits images | A diagram-style illustration |
| Speech to text | Converts audio to text | Lecture transcripts |
| Multimodal | Accepts more than text, such as images or audio | Explaining a photo of a circuit |

With embeddings, "How do I reverse a list?" and "Flip the order of an array" end up close together, although the words differ.

## 4. Foundation models

A **foundation model** is a very large model trained on unlabeled data (self-supervised) that other models are built on. Early ChatGPT was a chat-tuned version built on GPT-3.5.

## 5. Encoder and decoder

| Architecture | Like... | Good at | Examples |
|---|---|---|---|
| Decoder-only | A quiz writer | Generating text | GPT, Llama |
| Encoder-only | A reviewer | Understanding, classifying | BERT |
| Encoder-decoder | Someone who does both | Reading input, then producing output | T5, BART |

## 6. Service and model

A **model** is the network itself (weights, architecture, tokenizer). A **service** is a product built around models with hosting, security and billing, such as Azure OpenAI.

**Open-weight is not always open-source.** I may be able to download the weights but still face licence restrictions, so I should read the licence.

## 7. Choosing and testing a model

1. List two or three candidate models (Microsoft Foundry has a catalogue).
2. Read each **model card**: intended use, inputs, limits.
3. Check benchmarks, then test on **my own** examples.
4. Compare quality, speed, cost, context window and safety.

The newest or most expensive model is not automatically the right one.

## 8. Which approach to improve results?

Start with prompting, then RAG for private or changing facts, then fine-tuning. Training from scratch comes last.

Besides style (Day 2), fine-tuning also makes sense when I need **faster replies**, or my examples are too many to fit in a prompt. With prompts, **one-shot** means exactly one example.

## Quick revision

**What did transformers improve over RNNs?**
They handle much longer text using attention.

**Why can the same prompt give different replies?**
The next token is sampled with some randomness.

**What are embeddings for?**
Comparing text by meaning.

**Model or service?**
The model is the engine; the service is the product around it.