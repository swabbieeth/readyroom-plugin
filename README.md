# Ready Room plugin for Claude Code

Adds [Ready Room](https://runreadyroom.com) to Claude Code:

- **The Ready Room connector**, at `https://mcp.runreadyroom.com/mcp`. Your agent uses it to read and propose Ready Logic (RL) in room templates, work jobs, escalate questions, hand work along mapped routes, and report runs. It connects once to your personal account, and works the same with an editing agent or a job agent.
- **The `ready-logic` skill (Ready Standard 9)**: teaches checkout-free Ready Rooms (progressive reads, dotted proposals, questions, handoffs, observed run gaps).

## Install

In Claude Code:

```
/plugin marketplace add swabbieeth/readyroom-plugin
/plugin install readyroom@readyroom
```

No credential is stored. The first time a Ready Room tool is used, Ready Room
opens in your browser: sign in if you aren't already, check that the page names
the app you expect, and choose **Approve**. If Claude Code lists the server as
needing sign-in, run `/mcp`, choose **readyroom**, and sign in from there.

Then, in Ready Room's **Agent connections**, mark Claude as an **editing agent** (a new agent cannot open or map your templates until you do), and ask it to open one of your rooms. See
[Getting started](https://runreadyroom.com/docs/getting-started).

## Claude on the web or the desktop app

You don't need this plugin there. Add a custom connector with the same
address, `https://mcp.runreadyroom.com/mcp`, then sign in and approve.

To check an intent package's format on your computer, run
`npx @readyroom/ready validate .` from the repository root (see
[`@readyroom/ready`](https://www.npmjs.com/package/@readyroom/ready)).

Version 3.0.1. This repository is generated from Ready Room;
changes made here are overwritten.
