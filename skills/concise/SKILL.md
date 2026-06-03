---
name: concise
description: Appends a conciseness directive to a prompt and executes it. Use when user invokes /concise with a prompt and wants the response to be maximally terse.
---

Take the prompt from `$ARGUMENTS`, append the following sentence, then execute it as if the user had typed the full combined prompt:

> Be extremely concise. Sacrifice grammar for the sake of concision.

Example: `/concise What is TCP?` executes as:
> What is TCP? Be extremely concise. Sacrifice grammar for the sake of concision.

If no arguments are provided, ask the user for the prompt to run.
