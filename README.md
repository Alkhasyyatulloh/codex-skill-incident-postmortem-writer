# Incident Postmortem Writer for ChatGPT/Codex

Write a blameless incident postmortem: timeline, impact, root causes, and tracked action items.

**Platform:** for ChatGPT/Codex  
**Tier:** Advanced (Tinggi)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## When to use

Production broke, it is fixed, and leadership wants the write-up.

## What it produces

A postmortem: summary, impact numbers, minute-level timeline, contributing factors, action items with owners.

## How to install / use

To use it: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Example

Prompt:

> Checkout down 47 minutes after deploy.

Output (shortened):

> Timeline, bad config factor, canary + alert actions.

See `examples.md` for three full worked examples.

## Guardrails

- Blameless: name systems and decisions, not culprits.
- Do not invent impact numbers; state what is unmeasured.

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
