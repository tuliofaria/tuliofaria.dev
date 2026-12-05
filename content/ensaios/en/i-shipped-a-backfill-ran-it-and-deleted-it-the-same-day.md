---
ptSlug: subi-um-backfill-rodei-e-apaguei-no-mesmo-dia
n: 21
title: "I shipped a backfill, ran it in production, and deleted it the same day."
excerpt: "I shipped a one-off backfill in one of my SaaS products, ran it in production, and deleted it the same day. The extractor preferred unrecognized over a risky parse. The count after the run includes the rows support filled by hand; I do not know the split."
tags:
  - tools
  - ai
date: Dec 4, 2026
read: 6 min
cover: /images/ensaios/backfill-descartavel-capa-en.png
---

I shipped a one-off backfill in one of my SaaS products, ran it in production, and deleted it the same day.

Pay on each opportunity used to be a free-text field plus a headline number. Nobody could tell whether a store paid well compared to similar opportunities.

I structured the pay and put an anonymous comparison against nearby stores in the admin. That is phase 1. The store-facing view has not shipped yet.

## Structured pay

Four fields, on opportunities and on templates: a fixed amount, a fee range, with a minimum and a maximum, and a guaranteed minimum. The headline number, the one people already saw, is now derived on the server: the maximum of the fixed amount and the guaranteed minimum, or zero if there is no guaranteed minimum.

The admin comparison looks at stores in the same region, on the same day type, starting around the same time, over the last 60 days. It only appears when there are at least five distinct stores. The response never includes a store name, an id, or an individual value. This is for admins only. The store-facing side has not shipped yet.

## The tool

The design and the plan started on the evening of December 1, 2026. The tool itself shipped, ran in production, and was deleted on December 2. The pull request for the whole feature, structured pay, the comparison, the interface, and the backfill, was +4,701/−105 lines. That is not the size of the backfill, and it was not written in a single day.

I built a conservative extractor over the old pay text. It prefers "unrecognized" over a risky parse. It was checked against real production texts. I am not going to reproduce those texts here.

The scope was active templates, and opportunities from the last 90 days.

A dry run built a filterable table and a CSV for support to review. Apply took two clicks, in batches of 200.

It only wrote the four structured fields, and only where the structured amount was still empty and the text had not changed. If the derived value did not match the headline number already stored, it skipped the row. And it never wrote that headline number. It never overwrote an already structured value, and it never overwrote the headline.

Unrecognized rows, or rows that did not match, were never written by the backfill. A follow-up change added, on each dry-run row and in a CSV column, a link to the template or opportunity page, so support could open each one and fill the pay by hand.

![The flow: a conservative parse, a CSV review, batches of 200, then a check and a deletion](/images/ensaios/backfill-descartavel-fluxo-en.png)

## The run, the check, and the deletion

The backfill ran in production on December 2, 2026. Support filled the remaining rows by hand.

Before I opened the PR that deleted the tool, I checked the result through the [read-only MCP](https://tuliofaria.dev/en/issues/i-gave-claude-access-to-production) I wrote about in the previous issue. All 430 active templates, and all 3,370 opportunities from the last 90 days, had the structured amount set. New and edited records are already created with the structured fields, so there was nothing left for the tool to do.

That count is the state after the backfill and after the manual fills. I do not know how many rows the backfill wrote, and how many support filled by hand.

Then I deleted the tool: the screen under admin settings and its link, the apply action, the backfill logic, the free-text extractor, which only the backfill used, and their tests. The PR was +11/−1,046. The code is still in git history.

## What was tested, and what was not

The shared package tests passed 144, in a full run of that package. In the API package, a trimmed suite around this change passed 1,203 tests. That is not the full API suite, and not the monorepo suite.

Typecheck was clean in shared, api, and web. Web lint had no new errors.

In the browser, locally, with Postgres and a test region of 7 stores, I checked the comparison card, the no-data case when a store is alone in its region, and the case that excludes the store itself. I did not exercise in the browser the prefill from a template, or an inline edit of a legacy record.

The deletion PR checked typecheck in the API package and the web app, lint clean on the settings page, and that admin settings no longer listed the backfill link.

> If a tool is meant to run once, it should be gone the same day it runs.
>
> — this issue's thesis

## What I take from this

I would rather leave a row as unrecognized than risk a bad parse. And if the tool only needed to run once, it had no business staying in the codebase. I built it, ran it, checked it, and deleted 1,046 lines the same day.

The question I'll leave you with: if you were going to ship a backfill to production tomorrow, what would happen to the tool at the end of the day?
