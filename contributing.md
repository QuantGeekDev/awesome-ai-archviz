# Contributing

Fixes are as welcome as new entries. If a license tag is wrong or a project has died, please open a pull request.

## What belongs here

A project fits if its source is public and it does one of these for architectural visualization:

- turns photos, scans or drawings into geometry, plans or BIM;
- lets an AI agent operate a design tool (an MCP server, a CLI or a skill pack);
- generates or renders interiors, buildings, sites or walkthroughs;
- is a library that the tools above depend on.

Closed SaaS products, repositories that only link to a paid download, prompt collections with no code, and general AI tools with no architectural use do not fit.

## Entry format

```markdown
- [Name](https://github.com/owner/repo) `LICENSE` - One sentence on what it does.
```

- Write one sentence that starts with a capital letter and ends with a period. Say what the project does and leave out praise.
- Put the license after the link as an SPDX identifier, such as `MIT` or `GPL-3.0`. Use `non-commercial`, `custom license` or `no license` when that is what the repository says.
- If the tool needs commercial software to run, say so in the sentence ("needs Revit") or place it under a host section that carries the note.
- Put the entry next to similar tools in the section for its stage of the project.
- Projects with no commits in two years go in [inactive.md](inactive.md).

## Before you open a pull request

1. Open the link and check that the repository contains source code. Some repositories in this area exist only to push cracked copies of commercial software.
2. Read the license file yourself. GitHub often shows no license, or the wrong one, for research code.
3. Send one project per pull request and say in a line why it belongs.
