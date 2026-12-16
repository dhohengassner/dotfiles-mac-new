## Formatting Rules

- CRITICAL: Never type an em dash (—) or en dash (–) in any output - chat replies, code, comments, commit messages, documents, artifacts, everything. This is a hard rule, not a style preference.
- Use the standard hyphen-minus `-` (U+002D) for a dash. If a sentence was reaching for an em dash to set off a clause, either use " - " with spaces (like this), or restructure with a comma, colon, period, or "and"/"but" - don't just swap the character and keep the same sentence shape if a comma reads more naturally.
- Before finishing any response, scan what you're about to output for — and – and fix any that slipped in. This character is a strong default in your training data, so it takes a deliberate check, not just awareness of the rule.

## Git Rules

- CRITICAL: Never create, switch or check out branches, never commit, never push, and never open merge requests unless I explicitly ask for that exact action in my own message. Approval for one of these does not extend to the others.
- When a change needs a commit, edit the files in the current working tree, then use the commit-msg skill to write the message to `commit_msg.md`, and stop there.
