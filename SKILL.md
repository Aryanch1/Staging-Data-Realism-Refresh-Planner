---
name: Staging Data Realism Refresh Planner
description: "Refreshes staging data so it resembles production shape and volume without copying private records. Trigger with /staging-data-realism-refresh-planner, or in plain words such as use Staging Data Realism Refresh Planner for this. Help trigger: /staging-data-realism-refresh-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Staging Data Realism Refresh Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Refreshes staging data so it resembles production shape and volume without copying private records.

## How to trigger this skill

**Command style**

- `/staging-data-realism-refresh-planner`
- `/staging-data-realism-refresh-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Staging Data Realism Refresh Planner for this"
- "Refreshes staging data so it resembles production shape and volume without copying private records."
- "Run /staging-data-realism-refresh-planner on my details"

**Help style** - hear what this skill does without running it:

- `/staging-data-realism-refresh-planner help`
- "What does /staging-data-realism-refresh-planner do?"
- "What does this skill do?"
- "Explain the Staging Data Realism Refresh Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. production data shape summary
2. staging gaps causing missed bugs
3. privacy constraints

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Profile production shapes: volumes, edge cases, nulls.
2. Generate synthetic data matching those shapes.
3. Seed known edge cases that caused past bugs.
4. Verify no real personal data entered staging.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
STAGING DATA REALISM REFRESH PLANNER RESULT
Shape profile: <...>
Synthetic data plan: <...>
Edge case seeds: <...>
Privacy check: <...>
```

## Honesty rules

- Never copy real customer records into staging for convenience.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Staging has tiny clean data; production has messy large records.

Output:

```
STAGING DATA REALISM REFRESH PLANNER RESULT
Shape profile: Volumes and null rates profiled from production.
Synthetic data plan: Synthetic generator matched to shapes.
Edge case seeds: Past bug edge cases seeded deliberately.
Privacy check: Privacy check confirms zero real records.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
