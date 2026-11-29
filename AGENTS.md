<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Mandatory project safety instructions

Before doing ANY work in this repository or its connected Supabase/Vercel projects, read and follow:

`.agents/skills/bits2bytes-safety-guardrails/SKILL.md`

This is mandatory for every agent and every session, not optional. It contains protected-data rules for student MPINs, production database preflight and backup requirements, restore safety, branch constraints, and verification requirements.

Critical non-negotiable rule: student MPINs are existing six-digit numeric credentials displayed only in the Admin Dashboard. Never hash, regenerate, reset, hide, move, delete, or otherwise change MPIN values or handling without the user's explicit informed approval. Never let performance, authentication, schema, or cleanup work touch MPIN as a side effect.

If the skill cannot be read, stop before making repository, database, or deployment changes and ask the user to restore access to the instructions.
