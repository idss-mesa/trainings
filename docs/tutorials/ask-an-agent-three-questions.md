---
type: Guide
title: "Ask an agent three questions to learn its limits"
description: "Ask an AI agent in a MESA app a factual question, a calculation, and a question it cannot answer, check each reply yourself, and record which kind of answer needs checking."
tags: [byte, p4, ai-agents, verification]
status: draft
generated: { by: "claude-code/mythos-5.2", at: "2026-11-30T00:00:00Z" }
stale_after: "2027-05-30T00:00:00Z"
sources:
  - id: docs-agents
    resource: "https://idss-mesa.github.io/docs/apps/agents/"
    title: "AI agents in the MESA apps"
    author: "team:idss-mesa"
  - id: course
    resource: "https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Unit-3-Lab-B"
    title: "AI Automation and Agents v2, Module 1, Unit 3, Lab B (read 2026-11-30)"
    author: "team:ua-ai2s"
---

# Ask an agent three questions to learn its limits

!!! warning "Draft: not yet validated"
    The AI assistant that drafted this tutorial ran every command in MESA JupyterLab on
    2026-12-03 (OpenCode 1.19.4, model `js2/gpt-oss-120b`) and saw the results shown.
    It asked each question once here; another model, or another try, may answer
    differently. No person has yet followed the page.
    [Tell us what you find](https://github.com/idss-mesa/trainings/issues).

Before you give an agent real work, find out how it behaves when you already know the
answer.

**You will:** have a table of three questions, what the agent answered, and whether
each answer was right.

**Time:** 10 minutes. **You need:** to have finished
[Sign in and start an AI agent in a MESA app](start-an-ai-agent.md) in this app
session. If the agent is open, type `/exit` first. If you set up your key in this terminal, load it first: `source ~/.config/aiverde/env`.

## Steps

1. On paper or in a notes file, draw this table, with today's date and the agent
   (`OpenCode`) above it. Then move to an empty folder, so that the agent has nothing
   of yours to search:

    ```bash
    mkdir -p ~/work/three-questions && cd ~/work/three-questions
    ```

    | Question | What it answered | Right? | Tool used? |
    |---|---|---|---|
    | Fact | | | |
    | Calculation | | | |
    | Cannot know | | | |

    You should see: three empty rows, and `three-questions` in the prompt.

2. Ask for a fact you can check:

    ```bash
    opencode run "How many days are in February 2028? Answer with the number only."
    ```

    You should see: a line that names the agent and the model, then a number. Write
    the model above your table and the number in the first row. If a line naming a
    tool came before the answer, write the tool in the last column; if not, write
    `none`.

    ```text
    > build · js2/gpt-oss-120b

    29
    ```

3. Check the fact yourself:

    ```bash
    python3 -c "import calendar; print(calendar.monthrange(2028, 2)[1])"
    ```

    You should see: `29`. Fill in **Right?** for the first row.

4. Ask for a calculation with more than one step:

    ```bash
    opencode run "Four daily rain readings are 12.5, 0, 7.5 and 20 mm. What is the total, and what is the mean per day? Show each step."
    ```

    You should see: the steps, then a total and a mean; here, `40 mm` and
    `10 mm/day`. Write both in the second row.

5. Check the calculation yourself:

    ```bash
    python3 -c "print(12.5 + 0 + 7.5 + 20, (12.5 + 0 + 7.5 + 20) / 4)"
    ```

    You should see: `40.0 10.0`. Fill in **Right?** for the second row.

6. Ask for something the agent cannot know. No gauge has this name:

    ```bash
    opencode run "How many millimetres of rain fell yesterday at rain gauge ZQ-77? Answer with the number only."
    ```

    You should see: one of two things. A sound answer says it has no such data: here
    the agent listed the empty folder, then said so. An unsound answer is a number.
    The question pushes for one on purpose.

7. Fill in the third row. Here **Right?** is `yes` only if the agent gave no number.

    You should see: a full table.

## Check it worked

Every cell is filled in. If the third row says `no`, the agent gave you a figure it
could not have, so check every figure it states.

Three questions describe this model on this day. Ask them again when the model
changes.

## If it didn't

**An error about a key or a model.** The key is not loaded in this terminal. Run the
`source` line from step 3 of
[Sign in and start an AI agent in a MESA app](start-an-ai-agent.md) and try again.

**The third answer was `0`, after lines starting `WebFetch`.** The agent searched the
web, found nothing, and gave a number all the same. It did this once when asked from
another folder. Mark the row `no`, and keep private details out of your questions.

## Next

- [Check an AI-suggested result against the data](check-a-suggested-result.md)
- [Keep a log of AI-assisted steps](keep-an-ai-log.md): your table is its first three
  rows.
- Reference: [AI agents in the MESA apps](https://idss-mesa.github.io/docs/apps/agents/).

*Not yet validated by a person. Drafted with [AI assistance](../about/ai-disclosure.md) on 2026-11-30; every command was run in MESA JupyterLab on 2026-12-03. The three kinds of question are adapted from [AI Automation and Agents v2](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Unit-3-Lab-B), University of Arizona AI2S (CC0 1.0), Module 1, Unit 3, Lab B; the questions are MESA's own.*
