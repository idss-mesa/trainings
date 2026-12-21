---
type: Explainer
title: "From a language model to an agent: what changed, and what did not"
description: "In under ten years the systems built around language models went from continuing text to calling tools in a loop; each stage added something to check, and none removed the need to check."
tags: [explainer, ai-agents, p4]
status: draft
generated: { by: "claude-code/mythos-5.2", at: "2026-12-21T00:00:00Z" }
stale_after: "2027-06-21T00:00:00Z"
sources:
  - id: transformer
    resource: "https://arxiv.org/abs/1706.03762"
    title: "Attention Is All You Need (submitted 2017-06-12)"
    author: "human:vaswani-et-al"
  - id: gpt3
    resource: "https://arxiv.org/abs/2005.14165"
    title: "Language Models are Few-Shot Learners (submitted 2020-05-28)"
    author: "human:brown-et-al"
  - id: chat
    resource: "https://openai.com/index/chatgpt/"
    title: "Introducing ChatGPT (2022-11-30)"
    author: "team:openai"
  - id: react
    resource: "https://arxiv.org/abs/2210.03629"
    title: "ReAct: Synergizing Reasoning and Acting in Language Models (submitted 2022-10-06)"
    author: "human:yao-et-al"
  - id: functions
    resource: "https://openai.com/index/function-calling-and-other-api-updates/"
    title: "Function calling and other API updates (2023-06-13)"
    author: "team:openai"
  - id: mcp
    resource: "https://www.anthropic.com/news/model-context-protocol"
    title: "Introducing the Model Context Protocol (2024-11-25)"
    author: "team:anthropic"
  - id: metr
    resource: "https://arxiv.org/abs/2503.14499"
    title: "Measuring AI Ability to Complete Long Software Tasks (submitted 2025-03-18)"
    author: "team:metr"
  - id: metr-update
    resource: "https://metr.org/blog/2026-01-29-time-horizon-1-1/"
    title: "Time Horizon 1.1 (2026-01-29)"
    author: "team:metr"
  - id: metr-page
    resource: "https://metr.org/time-horizons/"
    title: "Task-Completion Time Horizons of Frontier AI Models (last updated 2026-09-08)"
    author: "team:metr"
  - id: owasp
    resource: "https://genai.owasp.org/llmrisk/llm01-prompt-injection/"
    title: "LLM01:2025 Prompt Injection"
    author: "team:owasp"
  - id: course
    resource: "https://unm-cs.github.io/aiaa-s27/modules/module-2/foundational-concepts/"
    title: "AI Automation and Agents, Module 2: Foundational Concepts (read 2026-12-21)"
    author: "team:unm-carc"
  - id: docs-agents
    resource: "https://idss-mesa.github.io/docs/apps/agents/"
    title: "AI agents in the MESA apps"
    author: "team:idss-mesa"
---

# From a language model to an agent: what changed, and what did not

!!! warning "Draft: not yet reviewed"
    This explainer was drafted with an AI assistant, which read each source through a
    page-fetching tool on 2026-12-21. Nobody has yet read the page against those
    sources. The dates and the measurement are the parts to check first.
    [Tell us what you find](https://github.com/idss-mesa/trainings/issues).

## The idea in one sentence

In under ten years the systems built around language models went from continuing text
to calling tools in a loop, and each stage added something to check.

## Why it matters for your result

Advice about these systems dates fast. The part that changes is what surrounds the
model. The part that has not changed is that the model writes text, and the text can
be wrong.

## How it works

Each stage wrapped the same kind of model in more machinery.

| Stage | Described in | What was added | What you still check |
|---|---|---|---|
| Text | 2017 to 2020 | A model that continues text, and takes a task from examples in the prompt[^transformer][^gpt3] | The answer |
| Chat | 2022 | A dialogue with follow-up questions[^chat] | Answers that sound right and are not |
| Tool calls | 2022 to 2023 | The model picks a tool and writes its inputs; reasoning and actions alternate[^react][^functions] | Which tool ran, with which inputs |
| Shared tool servers | 2024 | MCP, an open standard for offering tools to an assistant[^mcp] | Which servers are connected |
| Long runs | 2025 on | Many steps before stopping | The record of the run, not its summary |

One group measures the last stage as the length of task, in a person's working time,
that agents finish half the time. It reported that this length doubled about every
seven months from 2019 to 2025[^metr], and faster in the most recent years[^metr-update].
Its own limits: the tasks are mostly software tasks, well specified and scored
automatically, and the figure is not how long an agent can run[^metr-page].

Two warnings are as old as the stages they came with:

- **Wrong but plausible.** The 2022 announcement of chat lists it as a limitation[^chat].
- **Instructions inside data.** The 2023 announcement of tool calls warns that text a
  tool returns can direct the model[^functions]. It heads a 2025 list of risks[^owasp].

## What it looks like in MESA

The agents in the MESA apps sit at the fourth row: every app registers tool servers
for them through MCP[^docs-agents].

## A common mistake

Reading growth as trust. "Half the time, on well-specified tasks" is not "right about
your data". The opposite mistake is judging today's agents by a chat from 2022.

## Check your understanding

A colleague says agents now finish tasks that take a person hours, so the query one
wrote for your table need not be read. What is the claim missing?

??? success "Answer"
    **What was measured.** The figure is success half the time, on software tasks with
    an automatic score. It says nothing about your table. Read the query, then
    [run it yourself](../tutorials/ask-for-a-query-then-run-it.md).

## Next

- [What an agent is, and is not](what-an-agent-is.md)
- [How an agent reaches data: tools and MCP](tools-and-mcp.md)
- [When to stop and ask](when-to-stop-and-ask.md)

*Drafted with [AI assistance](../about/ai-disclosure.md) on 2026-12-21. No person has yet reviewed this page.*

*The choice of the reasoning-and-acting paper and of the risk list follows [AI Automation and Agents](https://unm-cs.github.io/aiaa-s27/), Center for Advanced Research Computing, University of New Mexico, 2026 (developed at the Arizona Institute for Artificial Intelligence, University of Arizona), by Carlos Lizárraga-Celaya, Michelle Yung, Michele Cosi, and Tyson Swetnam: [Module 2](https://unm-cs.github.io/aiaa-s27/modules/module-2/foundational-concepts/) and [Module 5](https://unm-cs.github.io/aiaa-s27/modules/module-5/foundational-concepts/), Foundational Concepts. [Revision 520e489](https://github.com/unm-cs/aiaa-s27/tree/520e489), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: the stages, the table, and the wording are MESA's own; no text is copied.*

[^transformer]: Vaswani et al., Attention Is All You Need, 2017, <https://arxiv.org/abs/1706.03762>.
[^gpt3]: Brown et al., Language Models are Few-Shot Learners, 2020, <https://arxiv.org/abs/2005.14165>.
[^chat]: OpenAI, Introducing ChatGPT, 30 November 2022, <https://openai.com/index/chatgpt/>.
[^react]: Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models, 2022, <https://arxiv.org/abs/2210.03629>.
[^functions]: OpenAI, Function calling and other API updates, 13 June 2023, <https://openai.com/index/function-calling-and-other-api-updates/>.
[^mcp]: Anthropic, Introducing the Model Context Protocol, 25 November 2024, <https://www.anthropic.com/news/model-context-protocol>.
[^metr]: Kwa et al., Measuring AI Ability to Complete Long Software Tasks, 2025, <https://arxiv.org/abs/2503.14499>.
[^metr-update]: METR, Time Horizon 1.1, 29 January 2026, <https://metr.org/blog/2026-01-29-time-horizon-1-1/>.
[^metr-page]: METR, Task-Completion Time Horizons of Frontier AI Models, last updated 8 September 2026, <https://metr.org/time-horizons/>.
[^owasp]: OWASP Gen AI Security Project, LLM01:2025 Prompt Injection, <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>.
[^docs-agents]: AI agents in the MESA apps, <https://idss-mesa.github.io/docs/apps/agents/>.
