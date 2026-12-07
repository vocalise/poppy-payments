# Poppy Payments Extension

A draft payments extension for the [Personal Agent Protocol](https://personalagentprotocol.org) (Poppy). It lets a personal agent pay a Company using a payment credential bound to one approved Operation, and it is a Poppy profile of the Agent Payments Protocol (AP2).

- **Read the spec:** [docs/index.md](docs/index.md)
- **Status:** draft proposal, revision 4. Not adopted by the Poppy maintainers.
- **Identifier:** `agentpaysafe.com/payments` until adopted; `payments` if adopted.
- **Where it started:** [personal-agent-protocol#61](https://github.com/personal-agent-protocol/personal-agent-protocol/issues/61)

Hosted by Agent Paysafe (APS) pending adoption. Developed in the open with contributions from Scelto, FaceSign, MONEI, Synchrony, Turnkey and others.

## Scope

This section is maintained by the chair. Changes to it need the chair's approval.

**In scope**

- A personal agent paying a Payee for an Operation that the User approved, or that the agent approved on the User's instruction, using a credential bound to that Operation.
- How Payees and Payment Providers advertise support, how credentials are requested and delivered, and how outcomes are reported.
- Approval evidence through AP2 mandates, profiled for Poppy.
- Payment instrument types: cards, network tokens, processor and issuer tokens, x402, and others proposed as instrument profiles.
- Operational rules: idempotency, budgets, recovery, the test matrix and test vectors.

**Open questions, not yet in scope**

- Recurring payments set up by an Operation, such as instalments, renewals and mandates that later charges reference. Proposals go in section 9 as open questions until the group agrees a shape.

**Out of scope**

- New payment rails or settlement schemes.
- Checkout itself (baskets, shipping, tax), which stays in the Payee's own interfaces or in UCP.
- Allocating liability between parties, which scheme rules and contracts decide.
- Payment flows for Payees that sell through UCP, beyond how a Payment Provider takes part as a UCP payment handler.

## How to contribute

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: open an issue to discuss a change, then a pull request with the proposed text. Co-editors review and merge.

## Licence

Apache License 2.0, matching the Personal Agent Protocol. Contributions are accepted under the same licence.
