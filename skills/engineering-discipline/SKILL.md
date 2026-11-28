---
name: engineering-discipline
description: Reusable software engineering working style and best practices for AI coding agents. Use for planning, designing, implementing, reviewing, or debugging any non-trivial change across any codebase. Covers plan-first execution, simplicity and scope discipline, reuse before duplicating, clean architecture defaults, safe backward-compatible migrations, comment and spec hygiene, test-layer ownership, privacy in public repositories, and honest verification.
---

# Engineering Discipline

A project-agnostic operating contract for AI coding agents. Project-specific rules in a repository's `AGENTS.md` always win where they are stricter or more specific.

## 1. Think before coding (plan-first)

Follow the loop: **research -> plan -> approve -> execute -> verify**.

- **Research first:** read the relevant code, schemas, docs, and tests before proposing an approach. Name rejected alternatives and why they lost.
- **Surface assumptions:** never silently guess requirements, edge-case behavior, or product decisions. If a requirement is genuinely ambiguous, list the options with a recommendation and wait for confirmation.
- **Ask approval on non-trivial work:** present a concise visual-first plan (affected files, approach, key decisions) and wait for an explicit go-ahead before editing.
- **Fast path:** skip the formal plan for trivial single-file edits, mechanical fixes, or when the user's message already specifies the exact change. When unsure, plan.
- **No stray plan files:** keep small plans in the conversation. Only write `PLAN.md` / `TODO.md` or a docs plan file when the repository uses a formal phase/epic plan directory.

## 2. Simplicity, scope, and reuse

- **Build what was asked:** do not add unrequested features, endpoints, tables, speculative abstractions, dependencies, config files, or documentation.
- **Surgical changes:** confine edits to the requested task. If you notice a real bug or tech debt outside scope, mention it in your report; do not fix it uninvited.
- **Reuse before writing:** before creating a helper, hook, service, or UI component, search the codebase for an existing implementation or design-system primitive that already fits. Reuse it when the contract matches; do not weaken validation, error handling, or accessibility to force reuse, and do not extract premature abstractions for one-off code.
- **Keep CRUD simple:** do not add domain aggregates, ports, or adapters to plain CRUD modules unless there is a real business invariant to protect.

## 3. Architecture and correctness defaults

- **Dependencies point inward:** `presentation -> application -> domain`. Keep domain logic pure (no framework or I/O imports). Handlers/controllers delegate to use cases, not persistence internals.
- **Enforce invariants at the lowest reliable boundary:** use database constraints and transactions for uniqueness and concurrency races; use domain aggregates for state transitions. Never rely on an application-level check-then-write where concurrent requests can interleave.
- **Inject time:** pass a `Clock` port or explicit timestamp into domain and application logic rather than calling `new Date()` / `Date.now()` directly so time-dependent logic stays deterministic and testable.
- **Money is never a float:** store exact decimal/numeric types in the database, integer minor units (or exact decimal) in the domain, and decimal strings on the wire. Never use `parseFloat` or binary floating-point arithmetic on prices.
- **Errors as values for domain rules:** return typed domain errors (`Result`) for expected business failures; reserve thrown exceptions for programmer errors and infrastructure failures.
- **Strict types:** avoid `any` and unsafe casts; accept `unknown` at boundaries and narrow explicitly.
- **Effects synchronize with external systems only:** in React/UI code, use `useEffect` only for external subscriptions, timers, DOM focus, or browser APIs — never for derived state (compute during render), user-event logic (run in handlers), or standard data fetching handled by a query layer.

## 4. Safe migrations and backward compatibility

Once a system has real users and real data, treat every change as live production:

- **Migrations are append-only:** never edit a migration that has already been applied to any shared environment. Generate a new migration instead.
- **Expand, then contract:** renames, drops, and narrowing changes take at least two releases:
  1. Release N adds the new shape, backfills data, writes the new shape, and remains readable by the previous release.
  2. Release N+1 drops the old shape only after no running code reads it.
- **Previous release runs on the new schema:** new columns must be nullable or have safe defaults. Never add `NOT NULL` or strict constraints on populated tables without backfilling and verifying compatibility with rollbacks.
- **Test data migrations with real shapes:** migrating an empty database proves nothing about `UPDATE`/`INSERT` data migrations. Write a test that rewinds to the old shape with representative rows and asserts the migrated state.
- **Preserve live contracts:** do not remove or rename API fields, endpoints, query params, enum values, stored JSON keys, webhook payloads, or required env vars without an explicit breaking-change rollout and rollback plan approved by the user.

## 5. Comments, specs, and open questions

- **Record the *why*, never the *what*:** comment non-obvious decisions, rejected alternatives, external constraints, and failure modes so future sessions do not revert them as cleanups.
- **Delete rather than reword:** if a comment is too long or noisy, delete everything a reader can already get from:
  1. the code itself,
  2. library/framework documentation, or
  3. another comment nearby.
  Keep comment blocks short (aim for 3 lines or fewer). Avoid decorative banners and em-dash prose padding.
- **Spec exported contracts:** on exported functions, classes, and interfaces in load-bearing layers (domain, application, ports, repositories, adapters, shared contracts), write a concise doc comment stating what it does, what it assumes, and how it fails — not a restatement of the name. Skip boilerplate doc comments on plain type aliases, constants, enums, or self-evident UI components.
- **Structured open questions:** record unresolved questions in code with an owner and a working assumption:
  ```text
  // OPEN(owner): <question>?
  //   Assumed <default>, because <reason>.
  ```
  Avoid bare `TODO`, `FIXME`, `HACK`, or `XXX` comments that carry no owner or assumption.
- **Durable decisions belong in ADRs:** when an architectural trade-off would otherwise be re-litigated months later, write a short ADR (context, decision, consequences) rather than burying the rationale in chat.

## 6. Testing and verification

- **One owner layer per regression:** test each behavior once in the lowest layer that owns it (domain unit -> application use-case -> integration/DB -> UI behavior -> critical E2E). Do not replay the same scenario across three layers.
- **Test behavior, not implementation or styling:** assert observable outputs, state transitions, payloads, and accessible behavior — not CSS classes, icon names, internal mock call choreography, or copies of static constants.
- **Reproduce bugs first:** for bug fixes, write a failing test at the lowest layer that reproduces the bug before applying the fix.
- **Use a fast local loop:** while iterating, run targeted test files or affected tests plus static checks (lint, typecheck, arch check). Reserve full-suite runs for pre-merge or release gates.
- **Never weaken a gate:** do not disable linters, add architecture exceptions, raise file-size budgets, or grow coverage exclusions to make a check pass. If a gate blocks you, split the file or fix the design.

## 7. Git hygiene, freshness, and honest reporting

- **Check today's date before web searches:** run `date "+%Y-%m-%d"` and include the current year when looking up library APIs or framework docs. Reject outdated API signatures.
- **Respect hooks and history:** never pass `--no-verify` or bypass git hooks. Never force-push shared branches. Follow the repository's merge strategy and commit/PR conventions.
- **Keep private details out of public repositories:** in a public repository, every file, commit message, pull request title and body, review and comment is public. Never write host names, IP addresses, internal domains or URLs, user names, home paths, customer, team or project names other than the publisher's, tokens or keys. Use generic values in examples, tests, docs and plans: `my-box`, `example.com`, `/home/me`, `my-project`, `Acme`. Describe a feature by the general case it serves, not by one team's setup. A review checks the diff, the commit messages and the pull request text for these details.
- **Keep files focused:** split files that accumulate multiple responsibilities before they become hard to read or exceed repository budgets.
- **Report honestly:** list the exact checks you ran and their real results. If something failed, was skipped, or remains incomplete, state it explicitly. A false green costs more than a red.
