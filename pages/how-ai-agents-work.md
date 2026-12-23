---
title: How AI agents work
slug: how-ai-agents-work
author: ''
created: '2026-12-23T12:59:07Z'
updated: '2026-12-23T12:59:07Z'
tags: []
summary: ''
status: draft
---
An AI agent is a model given a goal, a set of tools, and a loop that lets it act, observe and repeat until the goal is met. This page explains how agents work, how they differ from chatbots, and what a harness is.

## The short version

A chatbot answers. An agent acts.

A chatbot takes your message, produces a reply, and stops. An agent takes your goal, decides what to do, uses tools to do it, checks the result, and repeats until the goal is met or it runs out of things to try.

Analogy:

> A chatbot is a very knowledgeable colleague who answers questions in a meeting. An agent is a colleague who can also open the laptop, run the tests, and fix the build.

## How a chatbot works

A chatbot is a model plus a conversation.

1. You send a message.
2. The model reads the message and the conversation so far.
3. The model predicts the next piece of text.
4. The reply appears.
5. The loop ends.

The model does not act on the world. It only produces text. It cannot read a file, run a command, or send an email. It can only describe what it would do.

## How an agent works

An agent is a model plus a loop plus tools.

1. You give the agent a goal, for example: "Fix the build."
2. The agent plans a step.
3. The agent uses a tool to do that step — for example, read a log file.
4. The agent observes the result.
5. The agent decides what to do next.
6. It repeats until the goal is met or it cannot proceed.
7. The agent reports what it did.

Analogy:

> A chatbot is a person who can explain how to fix a leaky tap. An agent is a person who can actually turn the tap off, check the water, and tell you it is fixed.

The key difference is the loop. A chatbot does one pass. An agent does many passes, each informed by what it learned in the previous one.

## Tools

Tools are the actions an agent can take. Without tools, an agent can only produce text. With tools, it can:

- read and write files
- search the web
- run commands
- call APIs
- query databases
- run tests
- open a browser

Analogy:

> A model without tools can advise.
>
> A model with tools can act.

Each tool is a small, well-defined action. The agent does not invent new tools; it chooses from the ones it has been given.

## What a harness is

A harness is the software around the model that makes the agent possible.

The harness is responsible for:

- loading the model and running inference
- giving the agent its tools
- managing the conversation and context
- running the loop: plan, act, observe, repeat
- enforcing limits, such as how many steps the agent may take
- reporting what the agent did

Analogy:

> The model is the brain. The harness is the body — the hands, the eyes, the legs, and the rules that keep the body safe.

Without a harness, the model is just a very smart text predictor. With a harness, it becomes an agent that can do work.

## How agents differ from chatbots

|  | Chatbot | Agent |
|---|---|---|
| What it does | Produces a reply | Produces a result |
| Loop | One pass | Many passes |
| Tools | None, or only text | Read files, run commands, call APIs |
| Goal | Answer a question | Complete a task |
| Output | Text | Text plus actions |
| Human role | Ask and read | Set the goal, review the result |

## The agent loop in more detail

The agent loop is the heart of an agent. It looks like this:

1. **Plan** — decide what to do next.
2. **Act** — use a tool to do it.
3. **Observe** — read the result.
4. **Decide** — is the goal met? If yes, stop. If no, go back to step 1.

Analogy:

> It is like a detective following a trail. Each step gives new information, and the next step depends on what was found.

The loop is what makes an agent different from a chatbot. A chatbot does not loop. It answers once and stops.

## Limits and risks

Agents are powerful, but they are not infallible.

- They can take the wrong step and keep going.
- They can use a tool in a way you did not intend.
- They can loop too long or get stuck.
- They can report success when the goal is not met.

This is why a harness enforces limits: how many steps, which tools, which files, which commands. The harness is the safety net.

Analogy:

> An agent is like a very capable intern. You give it a goal, it does the work, but you still review the result.

## Key points to remember

1. **A chatbot answers. An agent acts.**
2. **An agent is a model plus a loop plus tools.**
3. **Tools let the agent do things in the world.**
4. **A harness is the software that makes the agent possible.**
5. **The agent loop is plan, act, observe, decide, repeat.**
6. **Agents are powerful but not infallible. Review the result.**