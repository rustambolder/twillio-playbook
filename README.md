# Twilio Approval Playbook

This repository documents successful Twilio messaging approval applications and turns them into reusable guidance for future projects.

The goal is to keep each case grounded in the exact facts that were approved: opt-in flow, campaign description, sample messages, policy links, and public proof. Future applications should adapt the structure, not copy claims that are not true for the new product.

## Structure

- `cases/<project-name>/` - one approved application case per project.
- `AGENTS.md` - instructions for Codex or other coding agents adding new cases.

## Current Cases

- [TreeHouse](cases/treehouse/README.md) - OTP-only account registration verification campaign with two explicit in-app consent steps.

## What A Strong Case Captures

For each successful application, document:

- Product and campaign purpose.
- Exact opt-in flow before any SMS is sent.
- Exact consent copy shown to users.
- Whether checkboxes/buttons are disabled by default.
- Message frequency and message type.
- Whether marketing, links, phone numbers, lending, or age-gated content are present.
- Public terms, privacy policy, screenshots, and video evidence.
- Sample SMS messages.
- STOP, START, and HELP keyword behavior.

## Working Principles

- Be specific and factual.
- Keep public evidence links with the case that used them.
- Do not generalize an approved case into a promise for a future project.
- Prefer short, reviewable files over one large mixed document.
- Use Twilio's terminology consistently: campaign, opt-in, opt-out, help, sample message, terms and conditions, privacy policy.
