# Contributing

Anyone can propose a change. Co-editors review and merge, so changes land without waiting on the chair.

## Roles

- **Chair:** @vocalise (Rob Kenley, Agent Paysafe). Owns the scope statement in the README and settles disputes co-editors can't resolve.
- **Co-editors:** review and merge pull requests. Listed in [EDITORS.md](EDITORS.md).
- **Contributors:** everyone else. Open issues and pull requests.

## How a change happens

1. **Discuss first (optional for small fixes).** Open an issue, one topic per issue, using the "Change proposal" template.
2. **Open a pull request** that edits `docs/index.md`. Keep each pull request to one topic. Say in the description what changes and why, and link the issue.
3. **Review period.** A pull request stays open for at least **5 working days**, so people in other time zones can comment. Typo and formatting fixes can merge after 1 working day.
4. **Approval.** A pull request needs approval from **2 co-editors**, at least one from a different company than the author.
5. **Merge.** If it has two approvals and no unresolved objection, any co-editor may merge it.
6. **Objections.** An objection must give a reason and, where possible, an alternative. If co-editors can't agree within 10 working days, the chair decides.

## What needs the chair

- Any change to the **Scope** section of the README.
- Moving a topic from "open questions" into scope, or out of scope.
- Changes to the extension identifier, licence or these rules.

Everything else, including new open questions, instrument profiles, test vectors and wording fixes, follows the normal process above.

## Writing rules

- Use the terms of the Poppy 1.0 specification and AP2 v0.2. Don't redefine what they already define; reference them.
- Normative words (MUST, SHOULD, MAY) follow RFC 2119.
- Test vectors must say how they were produced, and ideally come from two independent implementations.
- Name products and companies only where needed to explain a rail or instrument.

## Revisions

The chair tags a revision (for example `rev-5`) when a set of merged changes is ready to announce on [personal-agent-protocol#61](https://github.com/personal-agent-protocol/personal-agent-protocol/issues/61).

## Licence and sign-off

Contributions are made under the Apache License 2.0. By contributing you confirm you have the right to submit your contribution under that licence. Please sign off your commits (`git commit -s`), or tick the sign-off box when committing on github.com.
