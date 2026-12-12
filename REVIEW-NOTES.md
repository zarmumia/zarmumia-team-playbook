# Review notes: what the Claude directory did not accept, and how Team Playbook avoids it

These notes come from the No Surprises submission (Dec 11, 2026), which was refused automatically twice before 1.0.2 passed, and from First Leads. They are rules for every file inside the `plugin` folder. This file lives outside the plugin folder on purpose.

Source of each rule: the No Surprises commit history (what was changed between the refused versions and the one that passed) and the scan used before resubmitting. The exact wording of the refusals was not saved, so the reasons below are what the changes show, not quotes.

## 1. No bundled code

- Refused: a plugin that shipped code (an engine with its own program) from a non-verified organization.
- Rule: the plugin folder holds text and one icon only. No scripts, no programs, no MCP server, no hooks.
- If numbers must be computed, the skill says "compute them in code you write during the run, check them against the worked example", and nothing is saved in the plugin.

## 2. No commands and no web addresses in plugin text (fixed in 1.0.1)

- No shell commands, no code blocks, no install steps.
- No URLs, no domains, no email addresses inside skills, references or the plugin README. Contact and links belong only in the manifest fields (homepage, repository, documentation, support, privacy, terms).

## 3. Plain names instead of file names (fixed in 1.0.2)

- Do not write file names or paths in the text: no `config.json`, no `references/rules.md`, no `history.csv`, nothing with a dot and an extension.
- Write "the config file in the price-guard folder", "the rules reference", "the history file".
- Folder names and field names in backticks are fine (`price-guard`, `threshold`).

## 4. No flagged words (fixed in 1.0.2)

These words were removed from No Surprises and must not appear in the plugin folder:

- install / installed / installing (write "add", or "nothing else is needed")
- download, fetch, URL, address (as web address), link, http, www, web, network
- npm, node
- the dollar sign, `&#`, the at sign, triple backticks

Replacements used in No Surprises: "do not install anything, and do not use the network" became "add nothing to the computer, and send nothing anywhere"; "through the browser's print dialog" was dropped; "publish an artifact" became "save it as a private page".

Before every submission, scan the plugin folder for all of the above (and for any word with a dot followed by letters, which catches file names and domains). The scan must come back empty.

## 5. The plugin starts nothing by itself (fixed in 1.0.2)

- The plugin never creates scheduled tasks. It explains that the owner can say the trigger phrase each week, or set a scheduled task in their own Claude.
- Anything the plugin creates outside the owner's folder is listed in the README privacy section and created only after a clear yes.

## 6. Manifest complete (added before 1.0.1)

plugin.json must have: name, version, description, author (name, email), homepage, repository, keywords, license, displayName, icon, documentationUrl, supportUrl, privacyPolicyUrl, termsOfServiceUrl.

## 7. Description that explains the product (1.0.3)

The live description of No Surprises did not explain what the plugin is. The directory description must say, in one or two sentences: who it is for, what they get, from what, and that it never sends or changes anything. It must match the first line of the plugin README.

## 8. Updates after the first version wait for a person

The first version published automatically after the checks. Later versions waited for an Anthropic reviewer. So the first submission should be the complete version: everything in v1, checked, with the final description.

## 9. The icon is reviewed separately

The icon stayed "Waiting for review" for a while after publishing, and a generic icon showed meanwhile.
