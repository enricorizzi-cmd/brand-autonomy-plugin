---
name: set-up-brand-autonomy
description: Guide a person through their first steps with Brand Autonomy, one at a time, starting from the real state of their company. Use when the person asks how to get started with Brand Autonomy ("da dove parto con Brand Autonomy?"), or how to set up channels, the Brand Kit, the calendar or the contact list of their Brand Autonomy company.
---

# First steps with Brand Autonomy

Answer in the person's language, in plain words. If they already have a precise task, do that first and offer this guide only afterwards.

## Start from the real state

1. Find the company with `brand_autonomy_workspaces`. If the person can use more than one and it is not clear which one they mean, ask.
2. Read `brand_autonomy_setup_status` for that company. It says what is ready, what is missing, the next step and what is available.
3. Suggest only the next step it returns, say in one sentence why it helps, and ask one question.
4. After each step, read the state again. Do not treat a step as done because it was discussed.

If something is not available, say so and give the reason returned by the service. Do not promise it.

## What happens on the website, not in the chat

Connecting Facebook, Instagram, LinkedIn, WhatsApp, Google or an ad account needs the person's own consent. Send them to the Connections page of their area on brandautonomy.it, wait for them to come back, then check the state again. Never ask for passwords, codes or tokens.

## Prepare the Brand Kit together

The Brand Kit holds the tone of voice, what to say and what not to say. Prices, opening hours and other facts are kept beside it as company information. Posts and replies use both.

1. Call `brand_autonomy_company_context` with `includeSchema: true` to read what is already approved, its current revision and the fields that exist.
2. Ask short questions only about what is missing. Never invent a price, an opening time or a claim.
3. Summarise in plain words. Save the proposal with `brand_autonomy_context_propose` only when the person asks you to save it, using the current revision.
4. Say clearly that a proposal is not in use yet: someone who is allowed to approve it must do so.

## A good first result

When at least one channel is connected, offer to prepare one post in the company's tone, as a draft. A saved draft is written in the Brand Autonomy calendar. Publishing needs a clear request from the person.
