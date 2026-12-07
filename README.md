# claude-skills-jobhunt

> ## ⚠️ Requires an email connector
> `jobhunt:vet-email` needs an **email connector** (for example Gmail or Microsoft Outlook) in Claude so it can read the suspicious email and search your mailbox for a matching application. Without one, you have to paste the whole email (sender address included) and the check is much weaker. It also uses web search.

Job-search safety skills for [Claude Code](https://code.claude.com). Installs as the `jobhunt` plugin, so skills show up as `jobhunt:<skill>`.

## Skills

| Skill | What it does |
|---|---|
| `jobhunt:vet-email` | **Requires an email connector.** Checks whether a job assessment, recruiter, offer or follow-up email is legitimate: is there an application on record, does the sender's domain match the real company, does the role exist, and are there scam red flags. Gives a verdict (verified, unverified, likely scam). Never opens links, enters data, or replies. |

## Install

In Claude Code:

```
/plugin marketplace add royalkitsune/claude-skills-jobhunt
/plugin install jobhunt@claude-skills-jobhunt
```

Or from a terminal:

```bash
claude plugin marketplace add royalkitsune/claude-skills-jobhunt
claude plugin install jobhunt@claude-skills-jobhunt
```

To pin a release (recommended: releases are immutable, so a pinned version can never change under you):

```
/plugin marketplace add royalkitsune/claude-skills-jobhunt#v1.0.0
```

Then run a skill by name, for example `/jobhunt:vet-email`, or just describe the task and Claude will pick it up.

To use a skill in Claude.ai instead of Claude Code, upload the skill's folder from `plugins/jobhunt/skills/` as a custom skill.

## Setup notes

If you keep an application tracker (a file, doc or spreadsheet), tell Claude where it is and the skill will check it first.

## Layout

```
.claude-plugin/marketplace.json   marketplace with one plugin
plugins/jobhunt/.claude-plugin/plugin.json
plugins/jobhunt/skills/<skill>/SKILL.md
```

## Related

Each skill group is its own repo so you install only what you want: [dev](https://github.com/royalkitsune/claude-skills-dev), [replit](https://github.com/royalkitsune/claude-skills-replit), [personal](https://github.com/royalkitsune/claude-skills-personal), [jobhunt](https://github.com/royalkitsune/claude-skills-jobhunt).

## Security

See [SECURITY.md](SECURITY.md). Report security problems privately through **Security > Report a vulnerability**, not in a public issue.

## License

[MIT](LICENSE)
