---
title: How AI inference works
slug: how-ai-inference-works
author: ''
created: '2026-12-23T11:48:56Z'
updated: '2026-12-23T12:44:16Z'
tags: []
summary: ''
status: draft
---
**Inference is the moment an AI model is used to produce an answer.** It is not the moment the model is taught. Teaching happens once, beforehand. Inference happens every time you ask a question, type a prompt, or ask for an image, a summary, or a piece of code.

Think of it this way:

> Training is learning. Inference is using what was learned.

## What a model really is

A model is not a program that "knows" things. It is a large collection of numbers called *parameters* (also called *weights*). Each parameter is a single number that encodes a learned relationship between pieces of input and output.

During training, the model adjusts these numbers so that, given a piece of text, it can predict what comes next. After training, the numbers are frozen. The model is just that frozen collection of numbers plus the mathematical structure that says how they are arranged.

Analogy:

> A model is like a very large spreadsheet of numbers, plus a recipe for how to combine them. The spreadsheet does not think. It only holds the learned relationships.

A large language model might have billions of parameters. Each one is a small number, but together they encode the patterns the model learned.

## The inference engine

The model itself cannot run on its own. It is just data — a pile of numbers and a description of how they fit together. To use it, you need an *inference engine*: the software that loads the model, feeds it your input, runs the mathematics, and returns the output.

The engine does the actual work:

- It loads the model's parameters into memory (or onto a GPU).
- It tokenises your prompt into pieces the model understands.
- It runs the model's mathematics, step by step, to predict the next piece of output.
- It repeats until the answer is finished, then returns the text.

Analogy:

> The model is the recipe. The inference engine is the cook who follows the recipe. The recipe alone does not make a meal.

Different engines can run the same model. The model is the same collection of parameters; the engine is the software that uses it. This is why the same model can run in a cloud service, on your own laptop, or inside an app — the engine is what makes it usable.

## Training and inference are two different jobs

|  | Training | Inference |
|---|---|---|
| What happens | The model learns patterns from a huge amount of text and other data | The model uses those patterns to produce a new answer |
| When it happens | Once, before you ever use it | Every time you ask it something |
| Who does it | The company that built the model | You, through a chat box, an app, or a tool |
| What changes | The parameters are adjusted | The parameters stay fixed; only the input and output change |

Analogy:

> Training is like a chef learning to cook: years of practice, tasting, and learning what works. Inference is the chef actually cooking a meal for you today.

The chef does not learn a new recipe from scratch for every meal. They use what they already know.

## What happens when you ask a question?

When you type a question, several steps happen, very quickly:

1. **You send a prompt.** This is your question or instruction, for example: "Write a short poem about rain."
2. **The engine tokenises the prompt.** The text is split into *tokens* — small pieces of words, punctuation, or symbols. A token is not a whole word; it is a chunk the model can work with. The model also sees the conversation so far and any files or other information you have given it. This is called the *context*.
3. **The engine runs the model.** The model takes the tokens and predicts the next token, based on the patterns encoded in its parameters.
4. **It repeats.** The predicted token is added to the context, and the model predicts the next one, until the answer is finished.
5. **You see the result.** The finished answer appears on your screen.

Analogy:

> It is like autocomplete in your phone, but much smarter. Your phone guesses the next word as you type. An AI model guesses the next token, sentence by sentence, for a whole answer.

## The model predicts — it does not look things up

This is the most important thing to understand.

An AI model does not search a database of facts, and it does not "know" things the way a person does. It has learned patterns: which tokens usually follow which other tokens, how stories usually go, how code usually looks.

So when it answers, it is choosing what is *likely*, not what is *certain*.

Analogy:

> Imagine a very well-read person who has read millions of books and can guess what comes next in almost any sentence. That is close to what a model does. It is excellent at guessing. Guessing is not the same as knowing.

This is why an AI can sound confident and still be wrong. It may produce a sentence that *sounds* right, even if the fact in it is not true. This is often called a *hallucination* — a made-up answer delivered with confidence.

## Context: what the AI can see

The model can only work with what is in front of it right now.

Analogy:

> Context is the AI's desk. If it isn't on the desk, the AI can't see it.

If you ask about "my project" but have not told the AI anything about your project, it cannot know what you mean. It will guess from general patterns instead. Giving the AI the right information — your question, the relevant files, the background — usually matters more than clever wording.

## Cloud and local inference

Inference still needs a computer to run on. There are two common ways:

- **Cloud inference:** someone else's computer does the work. You send your question over the internet, their servers run the model, and the answer comes back to you. This is like using electricity from the grid: the power station is somewhere else.
- **Local inference:** the model runs on your own computer. This is like having your own cooker at home instead of ordering a takeaway. You need suitable hardware, and you are responsible for the setup, but your information stays on your machine.

In both cases, the model itself is the same kind of thing: a set of parameters that has learned patterns. The inference engine is what runs it, and the difference between cloud and local is only *where* the engine runs.

## Everyday examples

Inference is not only about chatbots. The same idea is at work in:

- **Autocomplete** — guessing the next token as you type.
- **Chat** — answering a question one token at a time.
- **Code completion** — suggesting the next line of code in an editor.
- **Image generation** — building a picture piece by piece from a description.
- **Summaries** — choosing the most likely short version of a long text.

## Key points to remember

1. **Training teaches the model. Inference uses it.**
2. **A model is a collection of parameters. It is not a program that thinks.**
3. **An inference engine is needed to use the model.** The engine loads the parameters, tokenises the input, runs the mathematics, and returns the output.
4. **The model predicts what is likely next. It does not look facts up.**
5. **It can only use the context you give it.**
6. **A confident answer is not always a correct answer.** Check important facts, especially dates, names, and numbers.
7. **Inference can run in the cloud or on your own computer.** The idea is the same either way.