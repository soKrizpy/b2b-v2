---
name: bits2bytes-safety-guardrails
description: Mandatory safety rules for all Bits2Bytes work, especially Supabase data, student MPIN credentials, production changes, backups, and deployment verification. Load before investigating or changing the Bits2Bytes repository or connected Supabase/Vercel projects.
---

# Bits2Bytes Safety Guardrails

These rules are mandatory. They override convenience, optimization goals, and assumptions inferred from code.

## 1. Student MPIN is protected data — NEVER modify casually

The user's explicit product requirement:
- Student MPINs are six-digit numeric PINs (not four digits).
- MPIN remains visible/manageable in the Admin Dashboard only.
- Students/parents share one login; username is the parent's WhatsApp number and the MPIN is the six-digit credential.
- Do not expose actual MPIN values in chat, logs, screenshots, issue comments, or public artifacts.

**Never** hash, bcrypt, encrypt, salt, regenerate, randomize, normalize, truncate, hide, delete, move, or otherwise change MPIN values or MPIN handling unless the user explicitly approves that exact change after being told its consequences.

In particular:
- Never replace the six-digit MPIN with a bcrypt/hash value. A hash is not a reversible backup; the original PIN cannot be recovered from it.
- Never make an authentication/security “improvement” to MPIN storage without first explaining that it changes the existing login contract and obtaining explicit approval.
- Never run a bulk UPDATE, migration, reset, seed, import, or script that can touch `students.mpin` without explicit approval.
- Do not alter MPIN as a side effect of user CRUD, auth refactoring, schema migrations, dashboard optimization, or data cleanup.
- Keep the Admin Dashboard's existing MPIN visibility and behavior unchanged unless explicitly instructed otherwise.
- If MPIN values are already changed, stop all further writes. Search for an original source (old database, user-held export, backup, audit/history, local dump). Do not invent replacement PINs. Do not promise recovery until original values are verified.

## 2. Mandatory database preflight before ANY production data/schema change

Before a Supabase mutation, migration, RPC change, data cleanup, auth change, or production deploy that could affect database behavior:

1. Identify the exact Supabase project ref, environment, schema, tables, and affected rows.
2. Inspect the current schema, constraints, RLS policies, triggers, functions, and relevant application call sites.
3. Confirm a usable recovery source exists. Check backup availability and timestamp, or create/verify a logical export where supported. A Free-plan project may not have automatic daily backups; do not assume backups exist.
4. If no verified backup/export exists, **do not perform destructive or irreversible production changes**. Explain the risk and propose a non-destructive alternative.
5. Capture a before-state for the smallest affected dataset (row counts, IDs, and safe non-secret metadata). Never dump credentials into chat.
6. Prefer a read-only investigation first. For writes, use a narrowly scoped transaction, explicit WHERE clause, expected row-count checks, and post-write verification.
7. Confirm no unrelated data changed.
8. Record exactly what changed, where, and how it was verified.

A successful SQL response alone is not proof that the application behavior is correct.

## 3. Recovery and restore safety

- Never restore an entire production project/database just to recover one column or table unless the user explicitly approves the full restore after a clear downtime/data-loss warning.
- Prefer restoring a backup to a separate temporary/new project, then extract only the required rows keyed by stable primary IDs.
- Never overwrite current production rows until source data is verified, matched by stable IDs, and the user has approved the targeted recovery.
- Do not assume the old project is a backup; verify project ref, environment, row identity, and data freshness.
- If database access times out, report that as unverified. Do not infer that a table is empty or that the old values are absent.
- If no backup or source exists, state the limitation honestly. Do not fabricate credentials or claim a recovery.

## 4. Repository and deployment constraints

- Repository: `soKrizpy/b2b-v2`.
- Only use the user's established `main` and `preview` branches. Never create a new branch unless the user explicitly requests it.
- Preserve existing uncommitted work. Inspect status/diff before editing or committing.
- The user may explicitly authorize a direct change on `main`; otherwise follow their stated branch choice and ask before merging preview to main.
- Before edits, report the target branch and affected paths when practical. After edits, report commit SHA, branch, files changed, and whether a deployment was triggered.
- Never claim build, deploy, or production verification succeeded until the corresponding tool/browser result confirms it.
- A Vercel build marked READY only proves deployment build readiness; it does not prove login, Supabase queries, MPIN behavior, or end-to-end functionality.

## 5. Change discipline

- Do not bundle unrelated work into one change.
- For performance/UI work, avoid touching auth, student identity, MPIN, billing, attendance, progress, or curriculum data paths unless explicitly required and approved.
- Before changing a query, inspect its consumers, relation shape, filters, ordering, pagination, and data semantics.
- Use the smallest possible diff. Run relevant tests/build and verify affected behavior.
- For data-related changes, compare before/after row counts and invariants.
- If an unexpected data mutation is discovered, stop, disclose it plainly, preserve remaining evidence, and switch to recovery investigation. Do not continue feature work.

## 6. Required pre-change checklist

Before any production-impacting task, explicitly answer:
- [ ] What exact files, tables, columns, functions, or routes will change?
- [ ] Could this affect student MPIN or login? If yes, stop unless explicitly approved.
- [ ] Is there a verified backup/export and recovery point?
- [ ] Are there any destructive operations, bulk writes, or auth format changes?
- [ ] What is the rollback/recovery plan?
- [ ] How will the result be verified beyond “command succeeded”?

If any answer is unknown for a destructive operation, do not proceed.

## 7. Incident handling: MPIN values changed unexpectedly

- Freeze MPIN-related code and database writes immediately.
- Do not reset or generate new PINs without explicit approval.
- Search available original sources and backups; compare by student primary key.
- Never print PINs in chat. Verify only counts, six-digit format, and row-to-source matching.
- Restore only the MPIN column for verified matching student IDs, with a transaction and row-count guard, after user approval.
- If no source copy exists, explain that one-way hashes cannot reveal original PINs. Present safe options and their consequences; do not pretend the old PINs can be recovered.
