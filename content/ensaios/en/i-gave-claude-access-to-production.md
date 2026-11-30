---
ptSlug: dei-ao-claude-acesso-a-producao
n: 20
title: "I gave Claude access to production. The barrier is in the database."
excerpt: "I gave Claude a path into the production database of one of my SaaS products, without leaking personal data. The barrier is in the database, not in the prompt. A real click on the consent screen, and the connection in claude.ai, have not been tested yet."
tags:
  - ai
  - tools
date: Nov 30, 2026
read: 6 min
cover: /images/ensaios/mcp-readonly-capa-en.png
---

I gave Claude a path into the production database of one of my SaaS products, without leaking personal data.

The usual way to do this is to ask the model to be careful, and hope the prompt holds. I did the opposite. The barrier is in the database, not in the prompt.

The intended use is this: root admins analyze production from claude.ai, through a read-only MCP server that can only see a set of safe views.

## Two pull requests, on purpose

This shipped in two pull requests, on purpose. The first one is database only: a schema of safe views, a permissions script, and tests for those views. No application code goes into that pull request. The second one is the MCP server, which reads through those views.

## The views

There are 29 views over the production tables. Each view lists its columns one by one, so a new column never leaks by itself. Password, CPF, email and phone were left out on purpose, along with other personal fields such as birth date, payment identifiers, last location and message content.

A dedicated database role, created by an idempotent script, gets usage on the views schema and SELECT on the views, and nothing in the public schema. The tests fail if any view exposes a forbidden column. They also check the exact set of views, that the role cannot read a public application table, and that it cannot write through a view.

I verified this locally, on Postgres: the migration applied, the permissions script ran twice, and the view tests passed 5/5. I repeated that on CockroachDB v26.2.5, the same version we run in production. The migration applied cleanly, the script ran twice, a SELECT on a view worked as the read-only role, and a SELECT on a public application table was denied.

![The flow: claude.ai, a read-only MCP server, safe views, and the production database](/images/ensaios/mcp-readonly-fluxo-en.png)

## The MCP server

Every tool reads through a dedicated database pool, as that read-only role, over the views from the first pull request. That is the only personal-data boundary. Every query runs in a READ ONLY transaction, with a 15 second limit, and at most 500 rows per response.

There are 16 tools, all marked read-only. One of them runs read-only SQL and returns columns, rows, a row count and a truncated flag. There is also a tool that describes the schema, so the model can see what it is allowed to ask.

Access is limited to root admins, and the person cannot be disabled. That check runs again on approval, on token issue and refresh, and on every MCP request. Redirects only go to claude.ai, claude.com and localhost. The consent page shows the destination host and sends anti-framing headers.

Tokens are signed with a separate JWT secret, which must differ from the app's secret, and that rule is enforced. The access token lasts one hour, the refresh token lasts 30 days.

I accepted some limits. Within 60 seconds, the authorization code can be used more than once. Refresh-token rotation does not invalidate the previous token. To revoke access, the path is to remove the person from the root admin list, disable the user, or rotate the secret.

## What was tested, and what was not

Typecheck of the API package was clean. The MCP test suite passed 99/99, on Postgres and on CockroachDB, the same version we run in production. The full API suite had 3 failures, all of them already present on master. This work did not make the whole monorepo suite green.

The end-to-end path, against the local web app, was checked with curl: registration, authorization, approval, token, refresh, initialize, the list of 16 tools, and a read-only SQL call. An unauthenticated POST to the MCP endpoint returned 401.

A review caught a missing field: the read-only SQL tool omitted the row count even when it returned a row. After the fix, it returns that count alongside the columns, the rows and the truncated flag. The MCP suite was 99/99 again.

What has not been tested yet: a real click on the consent screen, and adding the connector in claude.ai. The consent page also has no automated test, and there are still no tests for a token with the wrong issuer or audience. I have not used this live, in a real session on claude.ai. The intended path is written down, and the end-to-end path was checked with curl.

> The barrier is in the database, not in the prompt.
>
> — this issue's thesis

## What I take from this

If you are going to give an AI a path into production, do not ask the prompt to hold what the database can already refuse. Put the barrier in the database, with views that list columns one by one, a role that can only read those views, and tests that fail when that escapes.

The question I'll leave you with: if you were going to let an AI query your production database tomorrow, where would you put the barrier, in the prompt or in the database?
