# Team Playbook by Zarmumia

For small business owners with a team: turn how your business really works into a written playbook. Claude interviews you, your team answers a short form each, and you get who owns what, step-by-step procedures, what to do when things go wrong, goals and measures, and a first-week page for new hires, in your own Google Docs and Sheets.

A team playbook generator for small businesses, built as a Claude plugin.

In a small business, how the work gets done lives in people's heads, mostly the owner's. It works until someone is away, someone leaves, or someone new starts and everyone explains things differently. Writing it down takes weeks nobody has, and a playbook the owner writes alone describes how they think the work happens, not how it really does.

## What the owner gets

- **Who owns what:** every task, its owner, a backup if there is one, and how often.
- **Procedures, step by step,** for each role, as the people doing them described them, with the tools and how they know it is done well.
- **When things go wrong:** the problems that keep coming back, what to do, and who to turn to.
- **Goals and measures** for each role, from the owner's goals and the team's own answers.
- **A first-week page** for new people.
- **What doesn't match.** Where the owner and the team describe a task differently, two people think they own it, or nobody does, the playbook shows it and the owner decides. Nothing is settled behind anyone's back.
- In the owner's own Google Docs and Sheets, so the whole team can open it without Claude. Hebrew and English.

## How it works

| Step | Skill | What happens |
|---|---|---|
| 1 | `owner-interview` | About 30 minutes with the owner, one question at a time: the business, the roles, how one customer flows through, what repeats, what goes wrong, the goals. |
| 2 | `team-interviews` | Ten open questions for each role, which each person answers in about 15 minutes from their phone. Claude builds the forms in Tally (free, Hebrew right to left) or Jotform when connected, or gives the owner the questions for a Google Form. The owner sends them. |
| 3 | `build-playbook` | Writes the playbook and its sheet from what everyone said, checks it against a worked example, and lists every difference and open question. |
| 4 | `update` | Takes the owner's decisions, adds new people and changed procedures, and rebuilds the playbook as a new version. |

`team-playbook` is the entry point: it checks what is done and takes the owner to the next step.

## What it needs

- Claude with this plugin added. Nothing else is needed.
- Optional: the Tally connector (free) or the Jotform connector, so Claude can build the team's forms for you; and a Google account, for the playbook in Google Docs and Sheets. Without them, the owner gets the questions to paste into a form, and the playbook is a document in the owner's folder.

## The owner's folder

All data lives in one folder, `team-playbook`, in the owner's working folder: the config file, the owner's interview, the team's answers, the findings, and the list of versions. The full contract is in the files reference.

## Privacy

- **Your data stays with you.** Everything the plugin keeps is in your own folder (team-playbook), your own Google Drive, and your own form account. There is no Zarmumia server.
- **Zarmumia receives nothing.** No data, no usage numbers, nothing.
- **Your team knows where their answers go.** Every set of questions says plainly that the answers go to the owner and into the playbook.
- **It describes the work, never judges people.** The playbook never rates, ranks or compares anyone, and never repeats what someone said about a colleague.
- **No personal details.** Only first names, roles and how the work is done. Phone numbers, ID numbers, where people live, health and family details are not kept.
- **It never sends or shares.** Questions to the team, reminders and updates are drafts, and you send them yourself. Outside your folder it creates only these, and only after a clear yes from you: the playbook document and sheet in your Google Drive, the team's forms in your Tally or Jotform account, and the team's answer sheet. You choose who to share them with.
- **No passwords.** Access goes through the connectors you connect, or the files you provide.
- **Not legal or employment advice.** It writes work procedures. Rules about pay, hours, leave or employment belong with your accountant, lawyer or labor adviser.
- **Deleting the folder deletes everything** the plugin kept. The playbook in your Google Drive and the forms in your form account are yours, and you delete them there.

## Limits

- The playbook is as good as the answers. A short answer gives a short procedure, and the gaps are listed as open questions.
- It writes how the work is done today, including differences. It does not decide how it should be done; the owner does.
- Without a form connector, the owner pastes the questions into a form, which takes a few minutes.

## License

See the license file.

---

Built by Zarmumia.
