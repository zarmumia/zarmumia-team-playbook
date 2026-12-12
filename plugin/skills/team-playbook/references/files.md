# The team-playbook folder: files and fields

Everything Team Playbook keeps is in one folder, `team-playbook`, in the owner's working folder. Write only these files. Dates are year-month-day.

## The config file

A JSON file named config in the `team-playbook` folder. Written by the owner-interview step.

| Field | Meaning |
|---|---|
| `business` | The business name, as the owner says it. |
| `language` | `he` or `en`. The language of the playbook, the questions and every message. |
| `what` | One or two sentences: what the business does and for whom, in the owner's words. |
| `roles` | A list. Each role has `id`, `name` (the owner's word for it), `people` (first names only), `purpose` (one sentence: why the role exists). |
| `team` | A list of people: `name` (first name), `role` (role id), `answered` (true or false), `answeredOn`. |
| `goals` | The owner's goals for the coming months, in their words, each with `measure` if the owner gave one. |
| `answersSource` | `tally` or `jotform` (forms built through the connector), `form` (a Google Form made by hand, whose answers land in a sheet), `sheet` (a tab in the playbook sheet each person fills), or `owner` (the owner pastes or forwards answers). |
| `answersSheet` | The name of the sheet the answers land in, when there is one. |
| `forms` | For Tally or Jotform: one entry per role with the form's name and id, so later reads and changes use the same forms. |
| `docName` | The name of the playbook document in the owner's Google Drive. |
| `sheetName` | The name of the playbook sheet in the owner's Google Drive. |
| `output` | `google` (Docs and Sheets) or `file` (a document file in the folder, when there is no Google account). |
| `version` | The playbook version number, starting at 1. |
| `lastBuilt` | The date the playbook was last built. |

## The owner's interview

The owner's answers, in their own words, in a text file named owner-interview in the folder. Kept so later updates can be built from the same source.

## The team's answers

For each person, a text file in an `answers` folder inside `team-playbook`, named by the person's first name and role. It holds their answers exactly as written, without personal details (see rule 7 of the entry step). When an answer was forwarded or pasted by the owner, note "given by the owner".

## The findings

A text file named findings in the folder, written by the build-playbook step:
- **Differences:** the same task described differently by the owner and a team member, or by two team members.
- **Double owners:** a task two people each say they own.
- **No owner:** a task someone mentioned that nobody owns.
- **Open questions:** anything the playbook needs that nobody said.

Each item has an id (D1, O1, N1, Q1 and so on), what was said by whom (role and first name), and where it shows in the playbook. When the owner decides, write the decision and the date under the item.

## The playbook

The playbook document (Google Docs, or a document file in the folder) and the playbook sheet (Google Sheets, or a CSV file named responsibilities in the folder), as the structure reference of the build-playbook step describes.

## Versions

Each time the playbook is built, write a short line in a text file named changes in the folder: the version, the date, and what changed in one or two lines.
