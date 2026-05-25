# recall

A skill that lets coding agents recall the reasoning behind past work,
by using git as the storage layer.

## The problem

When you do agentic development, the most important content of a session
is not the code — it's the reasoning. The decisions made, the alternatives
considered and rejected, the dead ends discovered, the constraints learned
along the way. All of that lives in the chat transcript and disappears
when the session closes.

The next agent to touch the code — a teammate, a future you, or just a
fresh session tomorrow — has to re-derive everything from scratch. They
re-consider the same alternatives, hit the same dead ends, and rediscover
the same constraints. The code shows *what* was done. The reasoning for
*why* is gone.

## The idea

Don't build new infrastructure to solve this. Use git.

Git is already a content-addressable, per-file, per-content, per-author
indexed history of every change ever made to a project. It is shared
across the team by default, it survives tool changes, and every coding
agent already knows how to query it.

What's missing is the *writing* side: commit messages today are written
for human skimming, not for agents reconstructing context. They're too
short, too terse, and they omit the reasoning that matters most.

This project is a skill that changes that. It instructs an agent to:

1. **Orient** on a task before touching code.
2. **Look up git history** when grounded enough to know what to look for,
   or when surprised by something in the code.
3. **Do the work**, staying aware of the decisions and dead ends along
   the way.
4. **Distill** the reasoning into a structured commit message when done.

Commit messages become long, structured, and complete — written for the
next agent who needs to reconstruct the *why*, not for a human glancing
at `git log --oneline`. The result is a project whose history is genuinely
queryable, because the rationale is co-located with the diff it explains
and indexed by everything git already indexes.

## What's in the repo

- `SKILL.md` — the skill itself. The instructions an agent follows.
- `.factory/sessions/` — early exploratory notes from the design process.
  Predates the skill and may be removed or restructured later. The
  bootstrap session in particular records the reasoning behind why this
  project landed on "skill + git" rather than the various
  infrastructure-heavy alternatives that were considered.

## Status

Early. The skill is a first draft. The next step is testing it against
real tasks, iterating on what works and what doesn't, and figuring out
whether the workflow actually changes agent behavior in the ways we
hope.
