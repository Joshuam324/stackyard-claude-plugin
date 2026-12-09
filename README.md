# Stackyard for Claude

Stackyard keeps a family's money in one place: the household, each business, rentals and the kids, each with its own budget and real books. This plugin brings that into Claude. It connects Claude to your Stackyard account and adds three skills that walk Claude through the jobs people do most.

## What you get

- **Weekly cleanup** (`weekly-cleanup`): Claude goes through the transactions waiting for review, groups them by merchant, uses the categories you picked for the same merchant before, shows you the plan, and saves only what you approve. It offers rules for merchants that keep coming back.
- **Month-end close** (`month-end-close`): for one business, rental or the household, Claude clears the month's review queue with your OK, then reports the month's profit and loss next to the month before, the biggest expenses and anything that looks off.
- **Money checkup** (`money-checkup`): a short summary across every entity: this month's income and spending, budget, bills due in the next two weeks, cash and debts, your money habits score and the next steps worth doing.

In Claude, some answers come with a Stackyard card: a review list where you pick categories and tap Save, plus spending, budget and debt payoff charts.

## Setup

1. You need a Stackyard account (any plan): https://stackyardapp.com
2. Add the plugin. The first time Claude uses Stackyard, sign in with your Stackyard email and password (and 2-step code if you use one) and tap **Allow**.
3. To let Claude sort transactions and add rules, turn on **Let connected apps make changes** in Stackyard → Settings → Connected apps. Reading works without it.

Try: “Do my weekly cleanup”, “Close November for the epoxy business”, or “How are we doing with money this month?”

## What it connects to and what it sends

The plugin declares one remote MCP server, `https://stackyardapp.com/api/mcp`, run by Stackyard. Sign-in is OAuth; the plugin holds no keys or passwords. It runs no local code, hooks or scripts.

- **Reading:** when you ask a question, the server sends Claude the data needed to answer it (for example totals, budget lines and matching transactions) from the entities your Stackyard login can see.
- **Changes:** only after you turn them on in Stackyard, and Claude asks before each one. It can set categories, mark transactions reviewed, add rules and undo those changes. It can never move money, pay bills or see bank logins or full account numbers. Every change is listed in Stackyard → Settings → Connected apps with an **Undo**.

Disconnect any time from Stackyard → Settings → Connected apps. See the [privacy policy](https://stackyardapp.com/privacy) and [details on every tool](https://stackyardapp.com/docs/ai-connector).

## Not advice

Stackyard is bookkeeping and budgeting software. These skills don't give tax, legal or investment advice.

## Support

[stackyardapp.com/support](https://stackyardapp.com/support)

## Install in Claude Code

```
/plugin install stackyard --marketplace Joshuam324/stackyard-claude-plugin
```
