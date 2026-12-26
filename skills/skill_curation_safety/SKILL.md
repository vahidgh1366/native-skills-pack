# Skill Curation Safety

A skill is instructions an agent will follow; treat it as code.

## Pipeline
1. Acquire read-only. Never run installers, bootstrap scripts or package commands from the source to 'try' a skill.
2. Read the full text of every candidate before keeping it; index descriptions are marketing, not evidence.
3. Audit license and original source per skill. Imported/aggregated collections keep each author's license; unknown license means do not redistribute.
4. Scan for credential requests, exfiltration endpoints, auto-publish/pay/delete instructions, and prompt-injection style directives that override the user.
5. Dedupe against skills already owned; a duplicate with a new name adds token cost, not capability.
6. Adapt into native wording with local rules overriding unsafe defaults; keep an audit log of source, license, verdict and reason.
