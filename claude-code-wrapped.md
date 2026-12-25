# Claude Code Wrapped 2026: one prompt, nothing to install

It deletes full sessions [after 30 days](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically), unless you changed that. But every prompt you typed is still on your computer, with its time and its project. So this look back has real numbers: your longest streak, your latest night, your biggest project.

Paste this into Claude Code. It writes a small script that you can read first, and nothing leaves your computer.

```text
Make my Claude Code Wrapped 2026 from the records on this computer. Only read them, and send
nothing anywhere.

1. ~/.claude/history.jsonl has one line for every prompt I typed, with "timestamp" (in
milliseconds), "project" and "display". Write a small script that counts for 2026, in my own
time zone: my prompts, the days with at least one, my longest row of days, my busiest day,
prompts by hour and by weekday, my latest night (before 5 in the morning), my five biggest
projects by their folder name, and how often I typed please, thanks and why.
2. ~/.claude/projects has the full sessions. Old ones are deleted, after 30 days unless I
changed that. Count the tools you used most there, and say from which day these files begin.
3. If the first line in history.jsonl is later than January, write "since" and that day on
the cards, not "2026".

Show me the numbers here first. Then build one file, claude-code-wrapped.html: ten
full-screen cards, a click or an arrow key for the next one, huge type, strong colours, no
libraries, nothing loaded from the web. Put none of my prompts on it, no file names, no
keys. Then open it.
```

## What it reads

- `~/.claude/history.jsonl`: one line for every prompt you typed, with its time and its project. Claude Code [keeps it until you delete it](https://code.claude.com/docs/en/claude-directory#kept-until-you-delete-them).
- `~/.claude/projects`: the full sessions, [deleted after 30 days](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically) unless you changed `cleanupPeriodDays`.

## For next year

Keep the sessions for longer, so that the next look back has everything. In `~/.claude/settings.json`:

```json
{
  "cleanupPeriodDays": 400
}
```

## Also there

- In Claude Code, `/stats` shows your activity and `/insights` writes a report on your recent sessions.
- Rather have it ready-made? Nate Herk’s [Claude Wrapped](https://github.com/nateherkai/claude-wrapped) is a popular skill on GitHub.
- For your chats in the Claude app: [Claude Wrapped](claude-wrapped.md).

---

Made by [RAMen](https://getramenai.com/): one memory for ChatGPT, Claude and Gemini. The same prompts as a page, with one tap: [getramenai.com/claude-wrapped](https://getramenai.com/claude-wrapped/#code). Not made by or connected with OpenAI, Anthropic, Google or Spotify.
