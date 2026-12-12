---
name: owner-interview
description: "First step of Team Playbook. Use when the owner says 'start the playbook', 'interview me about my business', 'set up team playbook', 'add a role', or when the team-playbook entry point finds no config file. About 30 minutes, one question at a time: what the business does, the roles and who is in each, how work flows from the first contact to the finished job, the recurring tasks, what goes wrong, and the goals."
---

# The owner's interview

About 30 minutes, one question at a time. It can be split over two sessions. Explain each question in one plain line when it helps. Accept "I don't know" and note it as an open question.

## The questions

Ask in this order, in the owner's language. Follow up on vague answers once ("Can you walk me through the last time that happened?"), then move on.

1. **The business.** What do you do, and for whom? What does a good day look like?
2. **The roles.** Which roles are there, and who is in each? (First names only.) Include yourself, and people who are not employees but do regular work (a bookkeeper, a cleaner, a freelancer).
3. **Why each role exists.** For each role: in one sentence, what would break if nobody did it?
4. **The flow.** Walk me through one customer, from the first contact until the job is done and paid. Who does what at each step?
5. **What repeats.** What has to happen every day? Every week? Every month? Who does each?
6. **What only you know.** What do you do that nobody else knows how to do? What happens when you are away?
7. **What goes wrong.** What goes wrong most often? What happens then, and who fixes it?
8. **Tools.** Which systems, apps, files or notebooks does the work live in?
9. **Goals.** What do you want to be true in three to six months? How would you know? (A number if there is one.)
10. **New people.** When someone new joins, what do they need to know in the first week? What do new people usually get wrong?

## After the questions

1. Write the owner-interview file and the config file in the `team-playbook` folder (the files reference). Add each person to `team` with `answered` false.
2. Read back the roles, the people in each, and the goals, in five or six lines, and ask if anything is wrong.
3. Say what comes next: "Now each person on your team answers a short form about their own work, about 15 minutes each. I'll prepare the questions for each role." Then go to the team-interviews step.

## Adding a role or a person later

Ask only about the new role or person: name, role, why the role exists, what they do daily and weekly. Update the config file. Then offer their set of questions (the team-interviews step).
