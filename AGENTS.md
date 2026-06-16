# FlexyPe Nexus — documentation instructions

## About this project

- **FlexyPe Nexus** is FlexyPe's internal knowledge base for the team.
- Pages are MDX files with YAML frontmatter.
- Site configuration and navigation live in `docs.json`.
- Audience is FlexyPe employees, not external customers. Write for internal readers.

## Structure

Content is organized into three tabs, each with its own top-level directory:

- `knowledge-base/` — product documentation, features, payment flows, FAQs
- `troubleshooting/` — common issues, error codes, known issues
- `playbooks/` — merchant onboarding, escalations, incident response, communication templates

Each tab has an `index.mdx` overview. Add new pages to both the directory and the matching `navigation.tabs` group in `docs.json`.

## Terminology

- The site is **FlexyPe Nexus** (or just "Nexus"). The company is **FlexyPe**.
- Say "teammate", "merchant", or "customer" — not "user" generically.
- The internal app is the **Core Dashboard** (`core.flexype.io`).

## Style preferences

- Use active voice and second person ("you").
- Keep sentences concise — one idea per sentence.
- Use sentence case for headings.
- Bold for UI elements: Click **Settings**.
- Code formatting for file names, commands, paths, error codes, and code references.

## Content boundaries

- Document internal processes and product knowledge for employees.
- Do not include secrets, credentials, or individual personal data — link to the relevant system or owner instead.
- Never expose internal escalation notes to merchants.
