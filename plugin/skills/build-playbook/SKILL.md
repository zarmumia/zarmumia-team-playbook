---
name: build-playbook
description: "Third step of Team Playbook. Use when the owner says 'build the playbook', 'write our procedures now', 'make the handbook', 'update the playbook with the new answers', or when enough team answers are in. Writes the playbook from the owner's interview and the team's answers by the written structure: who owns what, procedures step by step, what to do when things go wrong, goals and measures, and a first-week page. Lists every difference, double owner, task with no owner and open question for the owner to decide."
---

# Building the playbook

## How to write it

- **From what was said, only.** Read the owner-interview file and every file in the answers folder. Every step, owner, goal and measure in the playbook comes from them. Write it in plain, short sentences, in the owner's language, in the words the team uses.
- **Find the differences first.** Before writing, compare, task by task, what the owner said with what each person said. Write the findings file (the files reference): differences, double owners, tasks with no owner, open questions. Check it against the findings in the worked-example reference: for the worked example's answers, your findings must be exactly the ones written there.
- **Where they differ, show both.** In the procedure, write the way the team member described it (it is how the work really happens today), and mark the step with the finding's id, for example "(open: D1)". Never pick a side.
- **Run the checks** in the checks reference before showing anything. Never show a playbook that failed a check.

## Steps

1. Check that the config file exists and at least the owner's interview is in.
2. Write the findings.
3. Write the playbook as the structure reference describes.
4. Ask once before creating anything in the owner's Google Drive: "Shall I create the playbook as a Google Doc and a Google Sheet in your Drive, so your team can open it? Only people you share it with will see it." After a yes, create them (or update the same ones, by `docName` and `sheetName`). Never share them; tell the owner how to share with the team. With no Google account, write the playbook as a document file in the folder (`output` file).
5. Write a line in the changes file, and update `version` and `lastBuilt`.
6. Show the owner: where the playbook is, how many procedures and roles it covers, and the findings, the most important first, each in one line with a question. For example: "D1: You said invoices go out the same day; Noa said she sends them on Thursdays. Which should the playbook say?" Then the update step takes their decisions.

## Never

- Never send, share or publish the playbook. The owner shares it with their team.
- Never rate or compare people, and never write anything a person said about a colleague.
- Never add employment policy, legal terms or "best practices" nobody mentioned.
