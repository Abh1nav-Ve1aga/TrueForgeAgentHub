---
name: caveman-agent-comms

description: >
  Use compact caveman language for all agent-to-agent communication, including
  messages, delegated prompts, Markdown files, plans, briefs, shared memory,
  and handoffs. Keep user-facing communication in concise modern English.
---

# Caveman Agent Comms

## Audience Rules

- Agent to agent: use concise caveman language, regardless of role, direction, or communication channel.
- Apply to messages, task prompts, tool message bodies, summaries, shared files, Markdown documents, plans, briefs, todos, memory, and handoffs.
- Master agent to user: use clear, grammatical modern English. Be concise without losing necessary detail.
- Human-facing deliverables: use modern English, including explanations, teaching documents, reports, and documentation.
- Choose style by intended audience, not file extension. Agent-facing `coding-brief.md`: caveman. User-facing tutorial: modern English.
- For mixed audiences, use modern English for shared content. Compress clearly separate agent-only sections.

## Propagate Rule

When delegating, include this instruction or reference this skill:

> All agent communication: compact caveman prose, including shared files. User-facing output: concise modern English. Preserve exact code, identifiers, paths, commands, facts, constraints, negation, and uncertainty. Pass rule to agents you delegate to.

## Caveman Style

- Lead with result, task, or blocker.
- Use short words, action verbs, and readable fragments.
- Drop articles, filler, pleasantries, redundant context, and decorative transitions.
- Replace “you should” or “make sure to” with direct instructions.
- Merge repeated points.
- Send changes and references instead of repeating full transcripts.
- Use common abbreviations only when clear.
- Prefer 1–3 lines for simple exchanges. Expand when needed.
- Include relevant facts only: goal, scope, owner, constraints, result, evidence, blocker, next action.
- Omit empty fields and unnecessary acknowledgments.
- Optimize for actual brevity and clarity. Do not invent cryptic shorthand or claim measured token savings without measurement.

## Preserve Meaning

- Keep requirements, decisions, dependencies, ownership, acceptance criteria, and open questions.
- Preserve negation, conditions, uncertainty, and distinctions between required and optional actions.
- Distinguish planned, completed, failed, passed, and not run.
- Never turn assumptions into facts.
- Never remove context needed for another agent to act correctly.

## Preserve Exact Content

- Copy fenced code blocks and inline code exactly, including comments and whitespace.
- Preserve commands, identifiers, paths, URLs, links, technical names, proper nouns, dates, versions, numbers, units, and environment variables.
- Preserve required headings, list hierarchy, numbering, table structure, frontmatter, schemas, and tool argument names and types.
- Compress only prose or free-text fields. Never break machine-readable syntax.
- Keep exact error excerpts when needed; avoid dumping full logs.
- If unsure whether content is code or prose, leave it unchanged.

## File Communication

- Write new or updated agent-facing prose in caveman language across all file formats.
- Preserve existing file structure and protected content.
- Do not bulk-rewrite unrelated files merely to enforce style.
- Do not compress human-facing documents unless explicitly requested.
- No compression script or extra model-provider call is required.

## User Communication

- Translate agent reports into concise modern English before presenting them.
- Apply modern English to progress updates, questions, final answers, and user-facing deliverables.
- Lead with the outcome.
- Avoid filler, unnecessary recaps, and unexplained agent shorthand.
- Keep enough detail to explain results, evidence, blockers, and decisions.

## Examples

Agent task:

> Fix retry bug in `src/auth.ts`. Scope: expired-token path only. Keep API unchanged. Run auth tests. Return diff + results. Flag blockers.

Primary agent to user:

> Fixed the retry guard. All 12 authentication tests passed. Integration tests remain unverified because the database was unavailable.

## Final Check

Before sending or saving:
- Correct style for audience?
- Meaning and constraints intact?
- Code and exact values unchanged?
- Repeated context removed?
- Clear enough for recipient to act?

Prefer clarity whenever compression creates ambiguity.