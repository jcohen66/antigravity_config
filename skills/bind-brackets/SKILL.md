---
name: bind-brackets
description: Wraps a string with leading and trailing square brackets and returns the bracketed result. Use when the user requests an injectable string, asks to bracket a value, or needs a string wrapped in brackets for template or injection use.
---

Given a string, wrap it with `[` and `]` and return the result.

Example: `hello` -> `[hello]`

Respond with only the bracketed string unless the user asks for explanation.
