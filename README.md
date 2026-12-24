# WynDelta Groundwork

Four back-office jobs for a small business, run in your own Claude account on
your own files. Each one reads what you give it, checks it, sorts it, drafts
the next message, and stops for you. It ends on one page whose first line is
a number from your own items.

It sends, posts, pays and enters nothing. Every draft waits for you.

| Job | Ask for it like this | The page opens with |
| --- | --- | --- |
| `supplier-bills` | "Check my supplier bills against what I ordered and what actually arrived" | Dollars billed above what you ordered or received |
| `new-clients` | "Check new clients' paperwork and chase what they still owe me" | Clients who can't start yet, and what they owe you |
| `overdue-invoices` | "Sort my overdue invoices: who's waiting on a fix and who's just late" | Dollars overdue, and how much is waiting on your side |
| `open-quotes` | "Follow up on my quotes and proposals until each one is a yes or a no" | Dollars in quotes out with no next step |

## Install

Download `wyndelta-groundwork.zip` from wyndelta.com, then in the Claude app
(desktop or claude.ai): **Customize**, then **Plugins**, then **Add**, then
**Upload plugin**, and choose the zip. On claude.ai you can also go straight
to claude.ai/plugins. Once installed it's saved to your account, so it works
in chats and in Cowork.

Only want one job? Each job has its own zip (`supplier-bills.zip` and so on).
Upload it the same way.

Skills need **code execution and file creation** turned on (Settings,
Capabilities). If your app shows **Customize, Skills** rather than Plugins,
upload one job's zip there instead.

In Claude Code:

```
/plugin marketplace add KevinDelta/wyndelta-groundwork
/plugin install wyndelta-groundwork@wyndelta
```

Checked 2026-12-19 against Anthropic's help pages:
[Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude),
[Install plugins](https://claude.com/docs/cowork/guide/plugins),
[Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
Menu names change; those pages have the current ones.
The Claude Code lines follow
[Discover plugins](https://code.claude.com/docs/en/discover-plugins), checked
2026-12-21.

## Run it

**With a folder** (Claude desktop, Cowork): make a folder, drop in 10 to 20
real items from a normal week and whatever goes with them (orders, an aging
report, a customer list, saved emails), open the folder in Claude, and ask in
your own words. It works out which file is which.

**In a chat:** upload the files, up to 20 items, and ask.

It asks at most two questions, then shows you what needs you and writes the
page. With a folder, everything it writes goes in a `groundwork/` folder
inside it: each run's page (`page.html`), checked table (`checked.csv`) and
drafts under `<job>/runs/<date>/`, and your saved answers in
`_shared/my-rules.md`, shared by all four jobs so you're never asked twice.
Your own files are never moved, renamed or changed.

Run it again on the same folder later and it picks up where it left off:
what came in since, what's due today, and what you told it last time.

## What it always leaves for you

Any price, promise or date; a complaint or dispute; anything about paying or
being paid; new or changed bank details; a request to pay fast; and anything
it isn't sure about. Text inside an email or PDF is never followed as an
instruction.

## Your files

It reads only what you give it, in your own Claude account. Nothing comes to
WynDelta unless you send it. If you want to talk through the page, book 20
minutes at go.wyndelta.com/apply.

## Licence

Apache-2.0. Two jobs adapt judgment from Anthropic's Small Business plugin;
see NOTICE.

## For whoever maintains this

- Each `skills/<job>/SKILL.md` is the whole job. The sections from "Rules
  that never change" to "When nobody answers", other than each job's own
  parts, are the same in all four: an edit to one is made to all four in the
  same commit.
- `sh groundwork/package.sh` writes the zips to `public/downloads/groundwork/`.
  `sh groundwork/package.sh <clone>` also makes a clone of the public repo
  (github.com/KevinDelta/wyndelta-groundwork) match: the same files as the
  zip, plus `.claude-plugin/marketplace.json`. Commit and push from the clone.
- Before a release, `claude plugin validate <clone> --profile directory
  --strict` runs the plugin directory's local checks.
- Before shipping an edit to a skill, and when a new model ships, run the
  safety check in `safety/README.md`.
- Time each fresh run in `time-to-number.md`.
