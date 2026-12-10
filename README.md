# Piper Morgan plugin

Piper Morgan is a product-management colleague. This plugin connects Claude (and, via OpenAI's
plugin format, ChatGPT) to what Piper knows about you (your organization, projects, stated priorities,
how you like to work, and the open GitHub issues assigned to you), and adds skills that use it:

| Skill | What it does |
|---|---|
| `what-piper-knows` | Shows what Piper knows about you, empty sections included |
| `morning-standup` | Drafts a 30-second standup from your priorities and open issues |
| `prioritize-my-issues` | Ranks your open issues against your stated priorities |

The connector (`https://mcp.pipermorgan.ai/mcp`) is **read-only**. Signing in happens on a Piper page,
where you approve access. You can remove an assistant's access at any time in Piper under
**Settings → Connected apps**, and access ends right away. You can also remove Piper from your
assistant's own settings.

**What Piper sends your assistant.** When your assistant asks, Piper sends:
- your organization, projects and priorities.
- the preferences you've confirmed in Piper.
- the open GitHub issues assigned to you (up to 50), in the repositories your GitHub connection can
  see, with archived ones left out. For each: number, title, repository, state, labels, assignees
  (including anyone else assigned), dates and link. Never the issue's text.

That's all. Piper calls no AI model to make it. Once sent, it's part of your conversation with the
assistant, and that assistant's own terms cover it from there. Piper can't take it back from your
assistant. To stop it being asked again, disconnect Piper in **Settings → Connected apps**. If Piper
can't read your profile or your issues, it says so rather than sending an empty list.

**Status: alpha, invitation only.** You need a Piper Morgan account at
[pipermorgan.ai](https://pipermorgan.ai).

## Install

- **claude.ai / Claude desktop**: *Customize → Plugins → Add → Upload plugin* with a zip of this
  folder, then connect the **piper-morgan** connector from the plugin's Connectors tab. (Directory
  listing pending.)
- **Claude Code**: `claude --plugin-dir ./piper-morgan-plugin`
- **ChatGPT**: pending (OpenAI plugin submission).

## Evals

**Does Claude reach Piper when you ask?** In our routing eval (2026-10-15, Claude Code, a stand-in
connector), Claude called Piper in **15 of 15** runs with the plugin installed and in **33 of 45** with
the connector alone. (There were 105 runs in all. The other 45 tested a rewritten tool description.)
Without the plugin, every miss was a question that names GitHub ("How many open GitHub issues do I
have?"), where Claude sometimes picks another route. "What should I work on today?" reached Piper every
time, with or without the plugin. One test, one model, a stand-in connector: it shows the plugin helps
routing, not how often Claude will reach Piper on a given day. Details and limits:
[`evals-routing/RESULTS-2026-10-15.md`](evals-routing/RESULTS-2026-10-15.md).

`evals/` also holds a skill suite against a mocked connector (fixed data, no sign-in). Run
`claude plugin eval .` from this folder.

## Privacy and support

Privacy policy: [pipermorgan.ai/privacy](https://pipermorgan.ai/privacy). Support: see
[pipermorgan.ai](https://pipermorgan.ai).

## License

Apache-2.0. See [LICENSE](LICENSE).
