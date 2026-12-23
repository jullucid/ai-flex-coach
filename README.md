# AI Flex Coach

A skill that finds out how good you really are with AI, then helps you decide what to learn, build or automate next.

It quizzes you about your real work before giving any advice, because explaining something well is not the same as having done it. Then it scores you, compares you with last time, and picks three or four steps with the best return on your time. You start only one.

## What you get

- A quiz in your own words, one question at a time. No multiple choice.
- A report that answers five questions:
  1. Where are you competent, and where only familiar?
  2. What do you still do that AI could reliably handle?
  3. Which capability should you develop next, given your goals?
  4. What should you build to learn it and benefit right away?
  5. What has changed in AI that affects what you already use?
- Check-ins that ask what you built, what went wrong and how many hours it really took.

## Install

**Claude Code**, typed in a session (version 2.1.337 or later):

```text
/plugin install jullucid/ai-flex-coach
```

Or from your terminal (version 2.1.292 or later):

```bash
claude plugin install ai-flex-coach --marketplace jullucid/ai-flex-coach
```

On an older version, run `claude update` first.

**Codex**, typed in a session:

```text
$skill-installer install https://github.com/jullucid/ai-flex-coach/tree/main/skills/ai-flex-coach
```

The skill is plain text plus one optional Python script, which needs Python 3.8 or later and nothing else. Other tools that support the [Agent Skills](https://agentskills.io) format may work too, but haven't been tried. For those, copy the `skills/ai-flex-coach` folder to wherever the tool keeps its skills.

## Use

The skill never starts by itself. Call it by name:

- Claude Code: `/ai-flex-coach`
- Codex: `$ai-flex-coach`

You can add a request:

- `/ai-flex-coach assess me`
- `/ai-flex-coach check-in`
- `/ai-flex-coach should I automate my weekly invoicing?`
- `/ai-flex-coach what changed since last time?`

A first assessment is usually 8 to 12 questions. You can stop and pick it up later. A full assessment searches the web and can use a lot of tokens.

## Your data

- **Your results stay on your computer**, as plain text in `~/.ai-flex-coach/`. They are kept outside the skill, so they aren't part of this repository. Delete that folder to start again.
- **The skill asks before reading your AI session logs.** You can say no and still take the quiz. The script reads local Claude Code, Claude Cowork and Codex logs. It changes nothing and sends nothing itself.
- **Its output does become part of your conversation.** That includes session titles, folder paths and short excerpts of your past prompts, so your AI provider processes them like anything else you type. The script hides common kinds of passwords, keys and email addresses, but it can't catch everything.

To see what the script would show, download this repository and run it yourself first. This version leaves out the text of your prompts:

```bash
python3 skills/ai-flex-coach/scripts/scan_usage.py --excerpts 0
```

## Update

**Claude Code**, from your terminal:

```bash
claude plugin marketplace update ai-flex-coach && claude plugin update ai-flex-coach@ai-flex-coach
```

Then restart Claude Code.

To get updates automatically, open `/plugin`, go to **Marketplaces**, choose `ai-flex-coach` and turn on auto-update.

**Codex:** delete `~/.codex/skills/ai-flex-coach`, then install it again.

Updating doesn't touch your results.

## Make it yours

Fork this repository and edit your copy, because an update replaces changes made to an installed one.

In `skills/ai-flex-coach/`:

- `SKILL.md`: how the coach works
- `references/competency-matrix.md`: the capabilities, the 0-5 scale and the default targets
- `references/sources.md`: starting points for reading

In `evals/` there are three test cases with invented people. One contains a planted instruction, to check that the coach ignores it.

The coach sets targets from your goals, so you don't need to edit the defaults.

## Limits

- Scores are an AI's judgment of your answers. Use them to decide what to do next, not as a certificate, and not to rate employees or job applicants.
- It has been tested in Claude Code on a small number of cases, and not yet in Codex.
- The capability list and reading sources were last reviewed on the dates shown in those files.

## License

[MIT](LICENSE)
