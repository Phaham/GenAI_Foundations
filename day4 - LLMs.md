# Day 4: How LLMs like ChatGPT Work Behind the Scenes

**Source:** [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI), Andrej Karpathy

## The big picture

| Stage | What goes in | What comes out | Like a student... |
|---|---|---|---|
| Pretraining | Internet text | Base model | reading textbooks |
| Supervised finetuning | Example conversations | Assistant | studying solved examples |
| Reinforcement learning | Problems with checkable results | Better problem solver | doing practice questions |

## 1. Preparing internet data

A public example is **FineWeb**: about 15 trillion tokens (44 TB). Raw crawled pages (Common Crawl) are cleaned in steps:

1. Block unwanted sites (spam, malware, adult content).
2. Extract the text from the HTML.
3. Filter by language.
4. Remove duplicates and personal information.

## 2. Tokenization

A network needs a sequence of symbols from a fixed set. Text is first stored as bytes (256 possible values). Frequent pairs are then merged into new symbols, again and again. This is **byte pair encoding**. GPT-4 has **100,277** tokens.

- More symbols means shorter sequences.
- Spaces and capital letters matter: `hello world`, `Hello world` and `helloworld` split differently.

I can see this on [Tiktokenizer](https://tiktokenizer.vercel.app).

## 3. Inside the neural network

The input tokens and billions of **parameters** (weights) go into one large mathematical expression. The output is a probability for every token in the vocabulary.

- Training starts with random weights and nudges them so the correct next token becomes more likely. The error measure is called the **loss**, and it should go down.
- The network is a fixed calculation with no memory between runs.
- **Inference** samples from the probabilities, like tossing a biased coin, so the same prompt can give different answers.

**GPT-2 (2019):** 1.6 billion parameters, context of 1,024 tokens, about 100 billion training tokens. It cost about $40,000 to train then, and Karpathy reproduced it for under $700. Better data, hardware (GPUs) and software made it cheaper.

## 4. Base models

A base model (such as Llama 3.1 405B base) is an **internet document simulator**, not an assistant.

| I type | It tends to do |
|---|---|
| "What is 2+2?" | Continue the text, perhaps with more questions |
| The first line of a well-known article | Recite it from memory (**regurgitation**) |
| Something after its cutoff | Invent a plausible continuation |

I can still make it useful with a prompt shaped like a document:

```text
English: Book
Hindi: किताब
English: Water
Hindi: पानी
English: School
Hindi:
```

## 5. Turning it into an assistant

The model trains on conversations written by human labelers following company instructions. Today much of this data is AI-generated and human-edited.

Conversations become tokens too, using special markers:

```text
<|im_start|>user<|im_sep|>What is 2+2?<|im_end|>
<|im_start|>assistant<|im_sep|>4<|im_end|>
```

**Key idea:** asking ChatGPT is like getting a statistical imitation of a skilled human labeler following those instructions. It is not a magical all-knowing mind.

## 6. LLM psychology

### Teaching a model to say "I don't know"
Ask the model questions about facts and check its answers. Where it keeps getting them wrong, add training examples where it says it does not know. With **search tools**, it can also emit a special token, run a search and read the result.

### Two kinds of memory

| Parameters | Context window |
|---|---|
| Vague recollection, like something read a month ago | Working memory, like a page open in front of me |

So pasting the chapter works better than asking the model to recall it.

### Knowledge of self
A model has no lasting identity. "Who are you?" is answered from training data or a hidden **system message**, so it can name the wrong company.

### Models need tokens to think
Each token gets a limited amount of computation.

> Emily buys 3 apples and 2 oranges. Each orange costs $2. The total is $13. What does an apple cost?

Answering "$3" immediately forces all the work into one token. Working is safer: oranges = $4, remaining = $9, one apple = **$3**. For exact arithmetic or counting, I can say **"use code"**.

### Spelling and counting
The model sees tokens, not letters, so tasks like counting the r's in "strawberry" can trip it up.

### Jagged intelligence
It can solve hard problems and still fail easy ones, such as saying 9.11 is bigger than 9.9. Models are like **Swiss cheese**: strong, with random holes.

## 7. Reinforcement learning

Human labelers do not know which solution path is easiest **for the model**. So the model tries many times, the answers are checked, and the paths that work are reinforced.

- **DeepSeek-R1** showed that reasoning habits emerge: re-checking, backtracking and trying another method. These are "thinking" models. They suit hard maths and code, while simple questions do not need them.
- **AlphaGo** shows the power of this. Copying humans hits a ceiling, but self-practice passed top players, including the surprising **move 37**.

### RL where there is no single right answer
For a joke or a poem, a **reward model** imitates human scores (the RLHF from Day 2). What is new to me is its limit: optimise against it too long and the model finds loopholes, such as nonsense like "the the the" getting a top score. So RLHF is stopped early.

## 8. What is coming and where to follow

- **Trends:** multimodal models (text, audio, images), agents doing longer tasks, AI built into tools, and research on learning after deployment.
- **Keep track:** LMArena leaderboard and the AI News newsletter.
- **Try models:** the provider's app, Together.ai for open models, Hyperbolic for base models, LM Studio to run locally.

## Quick revision

**Base model or assistant?**
A base model continues documents. An assistant has been trained on conversations.

**Why does a model miscount letters?**
It reads tokens, not characters.

**Why ask for step-by-step working?**
It spreads the computation over more tokens.

**SFT or RL?**
SFT imitates experts. RL discovers what works by trying and checking.

**How should I use it?**
As a tool: check its work, and keep responsibility for the result.