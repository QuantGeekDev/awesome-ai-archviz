# Contributing

Corrections matter as much as additions: a wrong license note or a dead project is worth a pull request.

## What belongs here

A project fits if its source is public and it does one of these for architectural visualization:

- turns photos, scans or drawings into geometry, plans or BIM;
- lets an AI agent operate a design tool (an MCP server, a CLI or a skill pack);
- generates or renders interiors, buildings, sites or walkthroughs;
- is a code-first library that the tools above depend on.

Not a fit: closed SaaS products, repositories that only link to a paid download, prompt collections with no code, and general AI tools with no architectural use.

## Entry format

```markdown
- [Name](https://github.com/owner/repo) - One sentence on what it does. `LICENSE`
```

- Say what the project does in one sentence that starts with a capital letter and ends with a period. Leave out words like "powerful" and "best".
- End with the license as an SPDX identifier (`MIT`, `GPL-3.0`, `Apache-2.0`). Use `non-commercial`, `custom license` or `no license` when that is what the repository says.
- If the tool needs commercial software to run, say so: "needs Revit", or put it under a host section that carries the note.
- Add `*(last push Mon YYYY)*` when the repository has had no pushes for 12 months.
- Place the entry next to similar tools in the section for its pipeline stage.

## Before you open a pull request

1. Open the link and confirm the repository contains source code. Some repositories in this space are bait for cracked copies of commercial software.
2. Read the license file yourself. GitHub's license badge is often blank or wrong for research code.
3. One project per pull request, with a line on why it belongs.
