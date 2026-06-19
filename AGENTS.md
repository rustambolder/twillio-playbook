# Agent Instructions

This repository is a lean playbook for documenting Twilio approval applications. When adding or updating a case, keep the case factual, auditable, and easy to reuse as a reference for future projects.

## Add A New Case

1. Create a folder at `cases/<project-slug>/`.
2. Add a `README.md` inside that folder.
3. Use the approved application's real project name in the title.
4. Keep all project-specific content inside the case folder.
5. Preserve public evidence links exactly as supplied unless the user asks you to update or verify them.

## Case File Format

Each case README should include these sections when available:

- `Status`
- `Project Summary`
- `Campaign Description`
- `End-User Opt-In Flow`
- `Consent Copy`
- `Public Evidence`
- `Campaign Details`
- `Sample Messages`
- `Opt-In, Opt-Out, And Help`
- `Reusable Lessons`

If a field is unknown, write `Unknown` instead of inventing it.

## Writing Rules

- Do not claim a future project has the same opt-in flow unless the user confirms it.
- Do not imply Twilio or carriers approved language that was not part of the successful application.
- Keep application answers close to the exact wording submitted.
- Deduplicate repeated source content, but do not remove unique fields.
- Use bullet lists and tables where they make review easier.
- Keep sample messages verbatim.
- Keep compliance-sensitive terms clear: "unchecked checkbox", "disabled by default", "one-time passcode", "STOP", "HELP", "message and data rates may apply".

## Future Project Template

When drafting a new application from a successful case, first gather:

- Product name and legal sender name.
- Message purpose.
- Exact opt-in screen copy.
- Screens or video showing opt-in.
- SMS terms URL.
- SMS privacy policy URL.
- Message frequency.
- Whether messages include links.
- Whether messages include phone numbers.
- Whether messages include lending, financial, or age-gated content.
- Five sample messages.
- STOP, START, and HELP behavior.

Then write the application using facts from the new project, with the successful cases as structure only.
