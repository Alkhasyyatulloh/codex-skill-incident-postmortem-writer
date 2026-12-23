# Incident Postmortem Writer for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

Write a blameless incident postmortem: timeline, impact, root causes, and tracked action items.

Use it when: Production broke, it is fixed, and leadership wants the write-up.

It produces: A postmortem: summary, impact numbers, minute-level timeline, contributing factors, action items with owners.

## Agent instructions

When a request matches this skill, follow the Incident Postmortem Writer for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- Incident notes and timestamps
- Impact: users, duration, revenue if known
- What fixed it
- Detection: how you found out

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Summary in five lines

What broke, who felt it, how long, how it ended.

### 2. Timeline from evidence

Logs and messages with timestamps; mark estimates as estimates.

### 3. Contributing factors, plural

Technical, process, and tooling factors; rarely one root cause.

### 4. What went well and badly

Detection speed, communication, and the gaps, honestly.

### 5. Actions with owners and dates

Each action prevents recurrence or speeds detection; no vague 'be careful'.

## Output format

A postmortem: summary, impact numbers, minute-level timeline, contributing factors, action items with owners.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A postmortem: summary, impact numbers, minute-level timeline, contributing factors, action items with owners.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Blameless: name systems and decisions, not culprits.
- Do not invent impact numbers; state what is unmeasured.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
