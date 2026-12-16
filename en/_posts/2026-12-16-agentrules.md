---
tags: [ai,nozbe]
cover: "agentrules.jpg"
c: 1
---

# Rules of working with agents in Nozbe are just getting better!

When I started [vibe coding an iOS app](/vibe) around 2 months ago, I decided NOT to work exclusively in Claude's chat interface, but rather [invite an AI Agent to Nozbe](/agent) to [work together in tasks](/task). I've open-sourced my "rules of engagement" of working with AI Agent in a form of **[Agent Rules][a]**. Turns out working like this is great, but in the meantime I've improved these rules several times, here's how it went down:

<!--More-->

![{{ page.title }}](/img/{{ page.cover }})

* TOC
{:toc}

## Phase 1 — Foundation (28 Oct)

After I [vibe-coded](/vibe) the first versions of my app, I extracted the rules I created for the agent to work inside of [Nozbe][n] as a "person". I set up the first version of the [Agent Rules][a] repository that deals with:

- Establishing the Nozbe connection over MCP and making sure the signed-in account is the agent, not the director. Then it picks the team, director and project and writes them to AGENTS.md - **[setup.md](https://github.com/Nozbe/AgentRules/blob/main/setup.md)**. *Why:* the rules could now find the right Nozbe team and project in any repository.
- The first version of the rules, sections 1–5, arrives under its final name: **[nozbe.md](https://github.com/Nozbe/AgentRules/blob/main/nozbe.md)**.
- When working on its own, the agent posts its plan and starts without waiting for agreement, and it goes straight to the next delegated task. *Why:* this made unattended work possible at all. Changes can be reverted, so waiting for a yes nobody was there to give made no sense.

This was great, but I had to jump into chat to tell the agent there's work to be done. I fixed it quickly with…

## Phase 2 — Scheduled check (31 Oct)

- Setup step 8, a 15-minute scheduled task. Its prompt has a `running.lock`, loads the rules, looks for work, does it and hands it back. *Why:* delegated tasks now ran without me in the chat. Questions moved into Nozbe comments, as it should be!

This way I worked for the entire month of November, working on my 3 vibe-coded apps. However, as I wanted to introduce agents into my team's workflow, I started improving things even more:

## Phase 3 — the "Agent" task and token optimizations (1 Dec)

- An optional "Agent" task, delegated to the Agent in the Nozbe project. This way each project could have a personalized context for this particular agent. Now as the agent is working, it checks not only the rules of engagement stored on GitHub but also in this one task.
- The "Agent" task is delegated to the agent so that we know which agent is working in each project. I set up several agents for my team :-)
- ⁣Token-saving check, run 7:00–22:00. In order to save on tokens, I streamlined the prompt and made it work only during the day. The prompt checks Nozbe first, in one round of parallel calls, and a quiet run ends right away without git, the lock or a task list.

## Phase 4 — Cheaper runs and more optimizations (7 Dec)

- Checking for work in [Nozbe][n] still required lots of tokens, so I engineered a new structure. Rule 7.7 and setup step 11: a cheap model does the check and hands any work to a helper on a stronger model. The lock moved to .scheduled/` inside the repository, which git ignores. Setup now asks for shell allow rules. *Why:* checks are frequent and nearly always empty, so they can run on a cheap model. Unattended runs can't approve shell commands, so the commands have to be allowed in advance.
- A task moved to another project is no longer the agent's, and every plan links back to the repository's project so the task stays traceable. *Why:* the agent stops picking up tasks that aren't its own, or that are still waiting for an answer.
- The agent never reads or sends [Nozbe messages](/messages), and it ignores @all and group mentions. *Why:* tasks and comments are the only channel, and team-wide pings don't count as work.

## Phase 5 - even cheaper runs to optimize tokens (10 Dec)

`nozbe_quick_check.py` and rule 7.8. The quick check runs without a model and prints `NO WORK`, `WORK` or `NOZBE UNREACHABLE`. *Why:* a quiet run went from about 341K to 151K tokens, less than half. Now we could go back to running checks around the clock as they are so cheap to do!

It's all covered - if Python isn't available, setup falls back to the prompt without the script. One shared copy of the script serves every repository - this helps keep things up to date.

Further optimizations unattended runs follow the repository's rules in full, because cheaper models somehow injected limits on the scheduled run. This had to be investigated and fixed.

## Phase 6 — Due dates and a simpler hand-back (15 Dec, today)

- **Finally introduced support for due dates!** Before the agent would tackle every task delegated to them, now there's a new rule 5.6: *tasks due later wait*. Delegated tasks with a due date still ahead aren't work yet, but new mentions on them still count. Script 1.1.0 skips them. *Why:* the agent no longer starts on tasks that are scheduled for later.
- I simplified project structure, so no more "To be reviewed" section. *Why:* tasks no longer get moved between sections which could have complicated more complex projects.
- **Delegation rule is different for tasks with or without due date.** A finished task without a due date goes back to whoever delegated it, however a finished task with a due date stays with the agent, and its checklist comment mentions whoever delegated it. *Why:* a task's due date stays with the agent instead of landing on anyone else.

## Summary - better, cheaper, clearer… working with agents in Nozbe!

To summarize, my [Agent Rules][a] work now better than ever before and they evolved over the last two months:

1. **Everything's set up:** the agent was told who's who and where the work lives.
2. **Works in the background:** a scheduled check made the agent work on its own.
3. **Checks got cheaper:** the check moved Nozbe-first, then to a cheap model, then to a script with no model.
4. **Collaboration is excellent:** ownership became clear, a task is never worked on twice, and runs do everything the repository's rules ask, pushes and uploads included.
5. **We keep simplifying it:** sections were dropped, due dates are respected, and the check runs 24/7.

And the best part - [all of these rules][a] are open-source and you can start working with an AI agent in [Nozbe][n] for free (up to 3 people on the team and 3 projects!) today.

Make sure to check my [**video walkthrough** of how to set up an AI Agent in Nozbe](/agent).

[a]: https://github.com/Nozbe/AgentRules

[n]: https://michael.gratis/nozbe
[np]: https://michael.gratis/nozbepersonal