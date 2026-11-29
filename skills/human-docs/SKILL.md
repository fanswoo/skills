---
name: human-docs
description: Write or rewrite a document a person follows to get something done — a setup guide, how-to, runbook, install or deploy steps, a README section. Use when writing or editing such a document, or when the user says a document is too long, wordy, or full of filler.
---

# Write a Document for People

A person opens the document to do a job. Give them the steps and nothing else.

ADRs, specs, tickets and code comments are not covered: they follow their own rules.

## Rules

- **Steps only.** Numbered actions in the order they are done. Each step is one action, with its exact command, value, screen path or file.
- **No explanations.** Leave out why it works, how the code does it, background, history and design. A reason stays only when the step goes wrong without it, as one clause: "use a Team Key; an individual key cannot notarize".
- **No citations.** No ADR, ticket, plan, class or test references. Link another document only when the reader must open it to do the step.
- **No filler.** No introduction that repeats the title, no summary, no closing remarks, no "note that". Cut every sentence the steps still work without.
- **One way.** Give the commands for the platform the reader uses. Add another platform only when the reader asks for it.
- **Exact values.** Copy names, labels, values and commands from the code and the product's screens. Write out a value the reader must check, such as a fingerprint or a price.
- **Run every command** before you write it, on the reader's platform where you can, and fix it until it gives the result the step says.
- **Tables for lists** of values: ids, prices, secrets.
- **Failures** go in one short table at the end, only those the reader will meet: what they see, what to do.

**Done when**: every sentence is a step, a value a step needs, or a fix for a failure the reader will meet, and every command in the document has been run.
