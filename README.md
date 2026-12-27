# ReconLoop for coding agents

Pin what is wrong on any page with the [ReconLoop](https://reconloop.com) browser extension. Your agent reads the pins, fixes them and marks them as fixed. It all stays on your computer.

Needs Node 20 or newer.

**Claude Code**

    claude plugin marketplace add reconloop/agents
    claude plugin install reconloop@reconloop

**Codex**

    codex plugin marketplace add reconloop/agents
    codex plugin add reconloop@reconloop

Start your agent, click Settings in the ReconLoop bar on any page and press **Allow**. That is once, for all your projects.

Then ask:

- Fix my ReconLoop pins
- Watch for new pins and fix them
- Audit this page and pin what is wrong

## What it can reach

The program listens on 127.0.0.1 only and sends nothing anywhere else. It talks only to the ReconLoop extension you allowed. Your agent's own service sees the pins it reads.

`local-agent.mjs` is built from ReconLoop's source and is not minified, so you can read it.
