---
name: team-interviews
description: "Second step of Team Playbook. Use when the owner says 'prepare the questions for my team', 'make a form for my employees', 'who hasn't answered yet', 'here are Noa's answers', or after the owner's interview. Prepares a short set of questions for each role, builds the forms (Tally by default, Jotform, or Google Forms by hand), drafts the message to the team for the owner to send, and reads the answers as they come in."
---

# The team's answers

Each person answers about their own work, in their own time, without Claude. About 15 minutes each.

## The questions

Start from the role questions reference. Adjust the wording to the role, the business and the owner's language. Show the owner the full set for each role and ask if they want to change any wording. Do not prepare anything to send before a clear yes.

Every set opens with the same short note, in the owner's language:

"[Business] is writing down how we work, so things are clear for everyone and easier for new people. Your answers go to [owner's first name] and help write the procedures. They describe the work, not you. There are no right or wrong answers; write it the way it really happens. About 15 minutes."

## How the answers come in

Explain the choices in plain words, and let the owner choose (`answersSource` in the config file):

1. **Tally** (the default). Free, with no limit on forms or answers, and it supports Hebrew right to left. If the Tally connector is connected, create one form per role in the owner's Tally workspace after the owner says yes, in the owner's language and direction, and give the owner each form's share line to send. If it is not connected, tell the owner in one line that connecting Tally (free) lets you build the forms for them, and offer the other choices meanwhile.
2. **Jotform**, for owners who already use it. If the Jotform connector is connected, create the forms the same way. Its free plan has a limit on active forms and monthly answers, which is usually enough for a small team; say so in one line.
3. **Google Forms, by hand.** Give the owner the questions ready to paste into a new blank form, one paragraph question per line, in order, and say in one line how to send the answers to a new sheet from the answers tab.
4. **A tab in the playbook sheet** with one row per question and a column for each person, after the owner says yes to creating the sheet.
5. **The owner forwards answers** (a message, a voice note's transcript, a conversation they had). Save each in the answers folder, marked "given by the owner".

For Tally and Jotform, read the answers through the connector when it can read them. When it cannot, ask the owner to send the form's answers to a Google Sheet (both offer it) or to give you the answers as a file, and read them from there. Write `answersSource` as `tally`, `jotform`, `form`, `sheet` or `owner`.

Then give the owner a short draft message to send to the team with the form. **The owner sends it.**

## Reading the answers

When the owner says answers are in, read the answer sheet (or what the owner gave). For each person:
- Save the answers in the answers folder (the files reference), leaving out personal details and opinions about colleagues. If an answer holds those, keep only the part about the work.
- Mark `answered` true and `answeredOn` in the config file.
- Tell the owner who answered and who hasn't, in one short list. Offer a reminder **draft** for anyone who hasn't. Never send it.

When at least one person from each role has answered (or the owner wants to start), offer to build the playbook (the build-playbook step). Roles with no answers yet are built from the owner's interview alone, and marked so in the playbook.
