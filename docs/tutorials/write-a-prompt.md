---
type: Guide
title: "Write a prompt that leaves less to chance"
description: "Ask an AI agent in a MESA app for the same result twice, once vaguely and once with four parts stated, and compare what comes back."
tags: [byte, p4, ai-agents, prompting]
status: draft
generated: { by: "claude-code/mythos-5.2", at: "2026-12-21T00:00:00Z" }
stale_after: "2027-06-21T00:00:00Z"
sources:
  - id: docs-agents
    resource: "https://idss-mesa.github.io/docs/apps/agents/"
    title: "AI agents in the MESA apps"
    author: "team:idss-mesa"
---

# Write a prompt that leaves less to chance

!!! warning "Draft: not yet validated"
    The AI assistant that drafted this tutorial ran every command in MESA JupyterLab on
    2026-12-21 (OpenCode 1.19.4, model `js2/gpt-oss-120b`) and saw the results shown.
    It sent each prompt twice; another model, or another try, may answer differently.
    No person has yet followed the page.
    [Tell us what you find](https://github.com/idss-mesa/trainings/issues).

A prompt is a set of instructions. Whatever you leave out, the model decides for you.

**You will:** have two prompts for the same task, the replies to each, and a note of
which of four parts each prompt stated.

**Time:** 10 minutes. **You need:** to have finished
[Sign in and start an AI agent in a MESA app](start-an-ai-agent.md) in this app
session. If the agent is open, type `/exit` first. If you set up your key in this
terminal, load it first: `source ~/.config/aiverde/env`.

## Steps

1. Move to an empty folder, so that the agent has nothing of yours to search:

    ```bash
    mkdir -p ~/work/prompt-test && cd ~/work/prompt-test
    ```

    You should see: `prompt-test` in the prompt.

2. Ask vaguely:

    ```bash
    opencode run "Summarise these readings: 12.5, 0, 7.5, 20."
    ```

    You should see: a line that names the agent and the model, then a summary the
    model shaped itself. Here it was seven lines: the readings, a count, a sum, an
    average, a minimum, a maximum, and a sentence. Copy the reply into a notes file.

3. Send the same prompt again:

    ```bash
    opencode run "Summarise these readings: 12.5, 0, 7.5, 20."
    ```

    You should see: a summary in a different shape. Here the second reply had a
    heading, a range line the first lacked, and a different closing sentence. Neither
    reply gave a unit.

4. Ask with four parts stated:

    ```bash
    opencode run "Four daily rain readings, in millimetres, are 12.5, 0, 7.5 and 20. Reply with two lines only: the total in mm, then the mean in mm per day. If anything is unclear, say so and do not guess."
    ```

    You should see: two lines.

    ```text
    40
    10
    ```

5. Send that prompt again.

    You should see: the same two lines. Here both tries gave `40` and `10`.

6. Check the numbers yourself:

    ```bash
    python3 -c "r = [12.5, 0, 7.5, 20]; print(sum(r), sum(r) / len(r))"
    ```

    You should see: `40.0 10.0`.

7. In your notes, mark which of these four parts each prompt stated:

    | Part | In the second prompt |
    |---|---|
    | What you have | four daily rain readings, in millimetres |
    | What you want | the total and the mean |
    | The form of the answer | two lines only |
    | What to do when unsure | say so, and do not guess |

    You should see: the first prompt stated only the readings, and no more than a
    hint of what you wanted.

## Check it worked

Your notes hold four replies. The two to the first prompt differ in shape; the two to
the second are two lines each, and their numbers match step 6.

A stated form makes a reply easier to check. It does not make it right: step 6 does
that.

## If it didn't

**An error about a key or a model.** The key is not loaded in this terminal. Run the
`source` line from step 3 of
[Sign in and start an AI agent in a MESA app](start-an-ai-agent.md) and try again.

## Next

- [Ask an agent for a query, then run it yourself](ask-for-a-query-then-run-it.md):
  the same four parts, for a query.
- [Ask an agent three questions to learn its limits](ask-an-agent-three-questions.md)
- Reference: [AI agents in the MESA apps](https://idss-mesa.github.io/docs/apps/agents/).

*Not yet validated by a person. Drafted with [AI assistance](../about/ai-disclosure.md) on 2026-12-21; every command was run in MESA JupyterLab on 2026-12-21.*
