# MCP Apps

This is my collection of MCP Apps. Each app is optimized and tested for the GitHub Copilot app.

> [!NOTE]
> I did not build the MCP Apps support in the GitHub Copilot app, and I am not part of that work. I recently discovered that you can build your own MCP Apps for the app. This repository collects the apps that I made.

An MCP App is an MCP server that also returns a small interactive UI. The app shows this UI inline in the conversation, next to the tool call. For the open specification, see [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps).

Each app here is a Copilot plugin: a skill that tells the agent what to do, plus a zero-dependency Node.js MCP server that draws the UI.

| App | What it does |
| --- | --- |
| [Hill Climb](#hill-climb) | Improves a result round by round. Several judge models score each round, and you can restore the best round. |
| [Regression Review](#regression-review) | Compares a PR branch with its base and shows a live risk plan and a result card with a verdict. |

## Turn on MCP Apps in the GitHub Copilot app

MCP Apps are an experimental feature. Turn them on before you install the plugins:

1. Open **Settings**.
2. Select **Experimental**.
3. Turn on **Inline MCP Apps**.
4. Restart the app.

The experiment is possibly not available for all accounts. If MCP Apps are off, the plugins still work, but the agent writes the plan and the results as text.

## Install

You need Node.js 18 or later. The MCP servers have no npm dependencies.

Add this repository as a marketplace, then install the plugins that you want:

```bash
copilot plugin marketplace add aymenfurter/mcp-apps
copilot plugin install hill-climb@aymenfurter-mcp-apps
copilot plugin install regression-review@aymenfurter-mcp-apps
```

Restart the GitHub Copilot app after you install a plugin.

## Hill Climb

![Hill Climb demo](docs/media/hill-climb.gif)

In the demo, the agent hill climbs a concept for a "Hill climb" settings page. That page is only a sample output of the demo. It is not a real setting in the GitHub Copilot app.

Use Hill Climb for work that you can make better step by step, for example a UI, a slide, an icon, or a text. It is not useful when there is one correct answer.

1. A setup card shows the task type, the rounds, the target score, and the judges. It starts by itself after a 10-second countdown.
2. For new work, the agent first makes several first drafts (best-of-N, default 3) and keeps the best one.
3. In each round, the agent makes a revision. Judge models from different model families score it.
4. The score ladder stays in one place in the chat and updates live. It shows each round, the judge critiques, and the score trend. **Restore best** puts back the files from the best round.

Prompt example: `Hill climb the landing page in ./site until the judges give it 8.5 or more.`

Details: [plugins/hill-climb](plugins/hill-climb/README.md).

## Regression Review

![Regression Review demo](docs/media/regression-review.gif)

Regression Review treats the base branch as the control and the PR branch as the experiment. Only end-to-end behavior counts as evidence.

1. The agent finds the risks in the diff and shows them as a ranked plan card.
2. It runs disposable probes in two temporary worktrees, one for the PR head and one for the merge base. The card updates live for each risk.
3. The result card shows each risk transition, the open-risk reduction, the confirmed findings, and the verdict: **LGTM**, **LIKELY OK**, or **NEEDS WORK**.

The review never commits, pushes, or posts comments without your approval.

Prompt example: `Use the regression-review skill to review the repo at ./shop: base main, PR branch feature/coupons.`

Details: [plugins/regression-review](plugins/regression-review/README.md).

## Validation

```bash
node --test plugins/hill-climb/mcp-server/
node --test plugins/regression-review/mcp-server/
```
