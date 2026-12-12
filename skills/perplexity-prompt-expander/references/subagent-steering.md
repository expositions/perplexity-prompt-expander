---
title: Subagent steering
summary: Brief agents on goal, context and method; leave the result to them.
order: 11
---
Use when the prompt hands open-ended work to another agent instead of asking a question: a brief for a subagent, a research or design worker, another Claude session, or several agents in parallel.

Steer the agent, never pre-empt what it should find or build. Give it the goal and why it matters, the context it cannot see, the method, where to get information (files, the conversation, current sources such as official docs or leaderboards rather than names from memory), hard constraints, non-goals and what to return. Do not hand it concrete solutions, tools, models or designs, predefined alternatives to fill in, or a closed checklist; examples and checklists are indications, marked as not exhaustive. An option the person named is passed on as one option to add, never as the frame that replaces others. Quote the person's own words verbatim instead of paraphrasing them, and point to the source so the agent can read it rather than trust a summary. Parallel agents get the same method but not the same direction, so their results stay independent. Ask the agent to use its own judgment, search wide and recent rather than narrow, and report what it found that the brief did not anticipate.
