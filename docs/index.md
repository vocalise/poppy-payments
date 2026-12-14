---
title: Poppy Payments Extension
---

# Poppy Payments Extension Proposal: Revision 4

2 December 2026 · Rob Kenley, Agent Paysafe

> **Draft proposal.** Hosted by Agent Paysafe (APS) pending adoption by the Personal Agent Protocol maintainers. Identifier: `agentpaysafe.com/payments`. Licensed under Apache 2.0. Propose changes on [GitHub](https://github.com/vocalise/poppy-payments).

*Revision 4 is written against Poppy 1.0 (14 November 2026) and the Operations extension version 3. It aligns the whole extension with AP2 v0.2 and reorganises it into conformance levels, with a quick start for implementers. Revision history and credits are in the GitHub thread.*

## 1. Overview

This `payments` extension lets a Personal Agent pay a Company with a credential issued by a third party, the **Payment Provider**. It addresses two open topics on Poppy's Path to 1.0: **Payments** and **Signed approvals**.

The extension is a **Poppy profile of the Agent Payments Protocol (AP2) v0.2**, now under the FIDO Alliance, built on Poppy 1.0. AP2's roles, mandates, constraints, receipts and dispute evidence are used as AP2 defines them. This extension adds only what is specific to Poppy, and the operational rules AP2 does not yet cover.

**Payees that use UCP.** For a Payee that lists Poppy's `ucp` extension, UCP checkout is its payment mechanism and carries its own approval. This extension does not replace that: a Payment Provider reaches those Payees as a UCP payment handler (section 8.1). The Operation-based flow in sections 3 and 4 is for Payees that take paid actions through their APIs, MCP servers or conversations.

**Name.** Until the Poppy maintainers adopt it, the extension is identified as `agentpaysafe.com/payments`, because Poppy reserves plain names for its own extensions. If adopted, it becomes `payments`.

### Roles

| Poppy role | AP2 role | In this extension |
| --- | --- | --- |
| User | User | Approves payments or signs mandates on the Payment Provider's approval surface |
| Personal Agent | Shopping Agent | Takes the Payee's Operation to the Payment Provider, and the credential to the Payee |
| Payee | Merchant | A Company that sells something; returns Operations and accepts credentials |
| Payee's processor | Merchant Payment Processor | Charges the credential for the Payee, and may verify it on the Payee's behalf |
| Payment Provider | Credential Provider | Issues bound credentials; runs the approval surface (AP2's Trusted Surface) |

### What a Payment Provider is

A Payment Provider is a Poppy Company that plays AP2's Credential Provider role and:

1. Holds, or can issue credentials against, the User's payment instruments (cards it issues, cards the User has enrolled, bank accounts, stablecoin wallets).
2. Runs a non-agentic approval surface where the User approves payments or signs mandates.
3. Issues credentials limited to one Payee, one Operation revision, one amount and one expiry, enforced by itself or by the card network.
4. Is not the Payee: it makes payment possible but never performs the Payee's action.

Examples include card issuers (including private-label issuers), banks, digital wallets and agent-payment providers. A processor, which acts for the Payee, is not a Payment Provider.

### Conformance levels

Implement the level you need. Each level includes the one before.

| Level | What you implement | Suits |
| --- | --- | --- |
| **1. Pay** | Discovery, the Operation, a bound credential, the result (section 3) | Any Payee or Personal Agent; the starting point |
| **2. Verified approval** | AP2 human-present mandates behind a `user` approval, and the Payee's checks (section 4) | Payees that want evidence of what the User approved |
| **3. Delegated** | AP2 autonomous mandates behind an `agent` approval, `delegated_max`, budget reservation (sections 4 and 6) | Purchases without a live prompt, within User-set limits |

**Out of scope:** a new payment rail or settlement scheme; checkout itself (baskets, shipping and tax stay in the Payee's own interfaces); and allocating liability, which scheme and contract rules decide.

## 2. Quick start: Level 1

Level 1 is a store accepting a bound credential from an agent. It needs no mandates, keys or signing. The steps below are the minimum; section 3 has the detail.

**For a Payee**

1. Add the extension to your `poppy.json` as an entry for version 1: the payment methods you accept (start with `virtual_card`) and the Payment Providers you trust, or `"*"`. List `operations` version 3 too.
2. Return an Operation for each paid action, with the full total including tax and shipping, and the amount, currency and payee inside `terms`. Write `expires_at` in whole seconds.
3. When the request comes back with the credential, charge it through your existing processor, using its hosted fields or tokenisation.
4. Perform the action at most once, and return the `payment` result with payment and action outcomes reported separately.
5. If you cannot take payment this way yet, set `payment_required: false` and collect payment on your own checkout after the action. If you sell through UCP, payment goes through UCP checkout instead (section 8.1).

**For a Personal Agent**

1. Declare the extension in your `Poppy-Extensions` header, beside `operations` version 3, and connect the User to a Payment Provider.
2. Read the Payee's `poppy.json` to see which methods and providers it accepts.
3. When the Payee returns an Operation, send it to the Payment Provider in a payment request.
4. Send the Payee the same request again with your approval and the credential you received.
5. Forward the Payee's `payment` result to the Payment Provider for reconciliation.

## 3. Level 1: Pay

At Level 1, a Personal Agent pays a Payee with a credential bound to one Operation revision, and the Payee reports what happened. The extension builds on Poppy 1.0 and the `operations` extension version 3.

### 3.1 Discovery

Following spec 3.3 and 3.4, a Company lists the extension under `extensions` in its `poppy.json`, with an entry for each version it supports, and a Personal Agent declares the version it uses in the `Poppy-Extensions` header of its requests. The extension is used only when the Payee lists version 1 and the request declares it, together with `operations` version 3.

**Payee** (`poppy.json`): the methods it accepts and the Payment Providers it trusts.

```json
"extensions": {
  "operations": [{ "version": "3" }],
  "agentpaysafe.com/payments": [{
    "version": "1",
    "methods": ["virtual_card", { "type": "processor_token", "processor": "stripe" }],
    "providers": [
      { "domain": "agentpaysafe.com" },
      { "domain": "issuer.example", "programs": ["acme-store-card"] }
    ]
  }]
}
```

`providers` is `"*"` or a list of provider domains, each optionally naming the card programmes accepted from it. A Payee's commerce platform or store-agent app MAY supply this list on its behalf.

**Payment Provider** (`poppy.json`): where agents ask for credentials, the methods it issues and the card programmes it covers.

```json
"agentpaysafe.com/payments": [{
  "version": "1",
  "role": "provider",
  "credential_endpoint": "https://api.agentpaysafe.com/poppy/payments",
  "methods": ["virtual_card", "card_network_token", "x402"],
  "programs": []
}]
```

**Personal Agent** (request headers): `Poppy-Version: 1.0` and `Poppy-Extensions: "operations";v="3", "agentpaysafe.com/payments";v="1"`.

A Payee that needs payment for an action, but sees no matching support, refuses with `extension_required` as spec 3.3 describes.

### 3.2 The Operation

A paid action is an Operation, as in `operations` version 3, with these additional rules:

- **Full total.** The amount MUST be the full amount the User will be charged, including tax and shipping. There is no checkout page left to add them once the agent pays.
- **Payment details in `terms`.** The amount, currency and payee MUST sit inside `terms`, so the Operation reference binds them.
- **Whole seconds.** `expires_at` MUST be in whole seconds. A fractional second is refused, not rounded.
- **Changes.** Any change to the total is a new revision, which needs a new credential. Amount ceilings are used only for tips and pre-authorisation holds.

**Operation reference.** `operation_ref` is the Operation reference defined in #74 (also adopted by #71). Implementers MUST normalise `expires_at` to UTC whole seconds before hashing: an offset or milliseconds gives a different hash for the same moment. Test vectors are in Appendix B.

### 3.3 Payment request: Personal Agent to Payment Provider

Sent in the Personal Agent's Session at the Payment Provider, carrying the Operation exactly as received:

```json
{
  "payee": { "name": "Manzanita Supply", "domain": "manzanitasupply.example" },
  "operation": {
    "operation_id": "exc_5Rt2",
    "revision": "1791487200-k3Jd9Qx2mW8v",
    "summary": "Exchange the Stormline Jacket (M) ... for 70.00 USD more",
    "terms": { "total": "70.00", "currency": "USD", "payee": "manzanitasupply.example" },
    "expires_at": "2026-10-08T19:20:00Z"
  },
  "operation_ref": "<computed as in #74>",
  "methods": ["virtual_card"]
}
```

The Payment Provider MUST check that the payee domain is one the agent discovered and matches the payee in `terms`, and that `operation_ref` recomputes to the same value. It takes the amount and currency from `terms`. It MAY return its own Operation to get the User's approval on its own page.

### 3.4 Payment credential: Payment Provider to Personal Agent

```json
{
  "credential_id": "pc_8Lm3",
  "method": "virtual_card",
  "payload": { "number": "…", "expiry": "…", "cvc": "…" },
  "bound_to": {
    "payee_domain": "manzanitasupply.example",
    "operation_ref": "…",
    "amount": { "amount": "70.00", "currency": "USD" }
  },
  "expires_at": "2026-10-08T19:20:00Z"
}
```

`payload` is defined by the instrument type (section 5). The credential MUST NOT be usable above `amount` or after `expires_at`, and where the instrument type allows, it MUST be limited to the payee. At Levels 2 and 3 the credential also carries AP2 mandates and may carry an `offer` (section 4).

### 3.5 Delivering the credential

The Personal Agent sends the request again with its approval, as in operations section 6, and adds the credential:

- **APIs:** a `Poppy-Payment` header holding a reference, with the credential in the body at a path the Payee's API defines, or the whole object in the header as base64url JSON, beside `Poppy-Approval`.
- **MCP:** a `_meta` entry `agentpaysafe.com/payment` beside `personalagentprotocol.org/approval`.
- **Conversations:** the credential in `extensions["agentpaysafe.com/payments"].payment`, in the message that carries `extensions.operations.approval` (spec 8.4).
- **Websites:** out of scope for version 1. Where an agent pays through a store's normal web checkout, the credential is entered as the store's checkout expects (section 5.1).

The credential is a secret under spec 10.2: the Personal Agent keeps it out of model context.

### 3.6 Payment result

The Payee responds as it would without the extension, and adds:

```json
"payment": {
  "credential_id": "pc_8Lm3",
  "status": "captured",
  "action_status": "completed",
  "settlement_status": "not_reported",
  "payee_reference": "pay_19Xc",
  "rail_reference": "auth_7Qp2",
  "financing_reference": null
}
```

| Field | Values | Meaning |
| --- | --- | --- |
| `status` | `authorised`, `captured`, `voided`, `refunded`, `declined`, `pending` | The payment outcome; `pending` means unknown, not unpaid |
| `action_status` | `not_started`, `completed`, `failed`, `unknown` | The Payee's action, reported separately; `not_started` when payment was declined or pending |
| `settlement_status` | `not_reported`, `settled` | `settled` only with settlement evidence from the rail; capture is not settlement |
| `rail_reference` | optional | The authorisation, hold or escrow ID, for reading state from the rail |
| `financing_reference` | optional | The financing plan, when the payment was booked on an offer |

A captured payment with a failed action requires a void, refund or compensation under the rules of the rail used. Where AP2 mandates were used, the Payee also returns AP2's Checkout Receipt and the processor's Payment Receipt.

**Five separate facts.** No single signature or hash establishes all of these, so each has its own authority:

| Fact | Authoritative party | Checkable reference |
| --- | --- | --- |
| A key the User holds signed these terms | The User's key, through the mandate (Levels 2–3) | The mandate and `operation_ref` |
| What the approval shows about the person and their answer | The Payment Provider | `claims` and `record` in its link (section 4.3) |
| A credential was issued within that authority | The Payment Provider | `credential_id` |
| Money moved | The rail | `rail_reference` |
| The Payee did what was approved | The Payee | `payee_reference`, `action_status` |

A valid mandate or payment witness without settlement evidence MUST NOT be reported as settled.

### 3.7 Operations without payment

An Operation that takes no payment through this extension is valid without a credential or mandate. For example, the Payee creates a pending, unpaid order and the shopper pays later on the Payee's own checkout. The Payee announces this so the agent can tell the User, before approval, that nothing will be charged yet:

```json
"agentpaysafe.com/payments": [{
  "version": "1",
  "payment_required": false,
  "without_payment": "collected_by_payee_after_action"
}]
```

The Payee reports such an Operation with `action_status: completed` and no `payment` object. This is the default for a store until one of the instrument types in section 5 is open to it.

## 4. Levels 2 and 3: AP2 mandates

At Levels 2 and 3, the Payee receives evidence of what the User authorised, using AP2 v0.2 mandates (with Verifiable Intent for delegation). Operations version 3 already lets an approval come from the User (`approver: "user"`) or from the Personal Agent on the User's instruction (`approver: "agent"`), but either way the approval is the Personal Agent's statement (operations 8.1). The mandate makes it verifiable. This section defines only how a Poppy Operation maps onto AP2 and the few fields Poppy adds; everything else is as AP2 specifies.

### 4.1 Discovery

A Payee that takes mandates adds to its `poppy.json` entry:

```json
"accepts_mandate": ["human_present", "delegated"],
"delegated_max": { "amount": "50.00", "currency": "GBP" },
"requires_mandate": true
```

The Payment Provider adds `"mandate_formats": ["ap2"]` and `"provider_jwks_uri"`, where it publishes the keys for its own link in the mandate chain.

- `requires_mandate` applies only to paid Operations. When `true`, a paid request whose mandate is missing, stripped or fails verification is refused with `extension_required`; it never falls back to an unsigned approval.
- `delegated_max` is the Payee's ceiling for delegated purchases without a live prompt. Above it, the Payee requires `human_present`. It applies on top of the User's AP2 constraints.

### 4.2 Mapping to AP2

- **Checkout Mandate.** The Payee's merchant-signed checkout, as AP2 requires, carries the Operation (`operation_id`, `revision`, `summary`, `terms`, `expires_at`) and its `operation_ref`. When the Session is signed in, `terms` includes the payer subject the Payee sees in its Session, as `payer`. The signing key MAY be held by the service that runs the Payee's agent and published from the Payee's `poppy.json`.
- **Payment Mandate.** As AP2 specifies, bound to the checkout by AP2's `transaction_id`.
- **One record per purchase.** AP2's checkout hash binds the AP2 mandates. The Payee's record and any approval evidence key on `operation_ref`.
- **Amounts.** AP2 uses integer minor units; Operations use decimal strings. Conversion MUST be exact ("34.90" USD is 3490), and an amount with more decimals than the currency allows is refused.

### 4.3 Level 2: human-present approval

This is AP2's Direct mode, behind a Poppy `user` approval. Signed user approvals are on Poppy's roadmap, which anticipates a signature over the terms with a key the User registered with the Company. This level provides that evidence through the Payment Provider instead, so the Payee does not have to register every User's key. Before the User approves, the Payment Provider's Trusted Surface MUST display:

- The Payee's name and domain.
- The Operation's `summary`, with no links, images or HTML rendered.
- Any disclosure text the Payment Provider must show, such as credit disclosures required by law.
- The terms of any offer the User selected.

Poppy adds three fields to the checkout content the User signs:

```json
"poppy": {
  "client_id": "https://atlas.example/agent.json",
  "display_hash": "<SHA-256 of exactly what the User was shown>",
  "offer": { "offer_id": "…", "terms_hash": "…" }
}
```

`display_hash` covers the exact rendered content, so disclosures and offer terms are part of what is signed. The Payment Provider keeps the displayed content for disputes. `offer` is null when no offer was selected; when present, the purchase MUST be booked on that offer. How agents discover offers is proposed in #65.

In its own link (section 4.5), the Payment Provider MAY also say how the User authenticated for this approval. This is the Payment Provider's statement and not part of the content the User signs, because the method is known only once the User has authenticated:

```json
"authentication": {
  "amr": ["fpt", "hwk"],
  "channel": "out_of_band"
}
```

| Field | Meaning |
| --- | --- |
| `amr` | The authentication methods the User completed, as values from the Authentication Method Reference Values registry (RFC 8176) |
| `channel` | `out_of_band` when the Payment Provider believes the User approved on a device or app the Personal Agent does not control, such as a bank or wallet app; otherwise `in_session` |

`authentication` applies in every market, because an agent that holds a password and can read a texted code can complete an approval anywhere.

- **The method carries the weight.** A password and a texted code (`["pwd", "sms"]`) can be completed by an agent holding both. A fingerprint or a face (`fpt`, `face`) is what an agent cannot supply.
- **The channel only supports it.** `out_of_band` is the Payment Provider's belief, not something it can check: an agent that controls the User's phone or desktop can reach the bank's app too. A Payee SHOULD NOT rely on `channel` alone.
- **The Payee decides what the evidence is worth.** A Payee MAY require particular methods above an amount it sets. The Personal Agent cannot set or change `authentication`, because it sits in the link the Payment Provider signs.

`authentication` says how the User got in. It does not say what the approval shows about the person or their answer. In its own link, the Payment Provider MAY also list what it checked:

```json
"claims": ["person", "holder", "intent"],
"record": { "kind": "display", "held_by": "provider" }
```

| Claim | What the Payment Provider checked |
| --- | --- |
| `person` | A live person took part, not the Personal Agent and not a replay |
| `holder` | That person is the one this payment needs: the holder of the account or instrument it charges |
| `intent` | That person was asked about these terms and gave their own answer |
| `free` | No sign of coercion, coaching or deception was found |

- **Only what was checked.** The Payment Provider lists a claim only when it checked it by a means the Personal Agent could not have completed. A click on a web page, a typed code and a solved puzzle support none of the four, because an agent driving a browser or reading an inbox produces the same result.
- **Authentication answers who, and no more.** A biometric method in `amr` supports `person` and `holder`. It supports neither `intent` nor `free`. In an authorised push payment scam, the customer's own fingerprint approves the payment.
- **No warranty.** A claim reports what was checked and found when the User approved. It is not an assurance about the payment, and it allocates no liability.
- **The record.** `record` says what exists for a person to review later. `kind` is `display`, the content as shown, or `recording`, a recording of the User answering. `held_by` is `provider` or `payee`, and `until` MAY give the date it is kept to. The record stays with its holder and is never sent in the protocol. A Payment Provider that lists `intent` or `free` MUST include `record`.
- **The Payee decides.** A Payee MAY require particular claims above an amount it sets. The Personal Agent cannot set or change `claims` or `record`, because they sit in the link the Payment Provider signs.

### 4.4 Level 3: delegated purchases

This is AP2's Autonomous mode, behind a Poppy `agent` approval. Operations version 3 lets a Personal Agent approve on an instruction the User gave it, such as "go ahead with any exchange under $20". At Level 3, that instruction is an AP2 open mandate the User approved on the Trusted Surface, with constraints in AP2's types (allowed payees, allowed instruments, amount range, budget, recurrence, execution date). The agent signs closed mandates within it, and the Payee can verify that the approval falls within what the User authorised. Budget enforcement is in section 6.2.

- The approval's `reference` (operations section 6) MAY identify the Payment Provider's record of the mandate. As operations requires, it MUST differ for each Payee.
- A Payee MAY decline an agent approval with `approval_declined`, as operations section 6 allows. `delegated_max` and `accepts_mandate` tell the agent in advance which agent approvals the Payee will accept, so the User is not asked to set up purchases the Payee will refuse.
- If the Payee declines, or answers with a new revision, the Personal Agent MUST ask the User, as operations section 5 requires.
- `authentication` (section 4.3), when present, describes how the User authenticated to approve the open mandate. The closed mandates the agent signs add none.

### 4.5 Key custody

The profile does not require a particular key custody architecture: protecting a key and evidencing the User's authorisation are different things. The requirements are:

- The User's signature MUST come from a signing operation the User controls and authenticates at the time, on the Trusted Surface.
- The signed content MUST cover `display_hash`.
- The signing method MUST meet an assurance level appropriate to the payment, such as Level of Assurance High where that framework applies.
- The Payment Provider MUST NOT be able to produce a User signature without the User's authentication.

Passkeys on the User's device are RECOMMENDED for human-present approval. HSM- or KMS-backed remote signing, such as the remote secure devices the EU Digital Identity Wallet framework allows, is acceptable where it meets the same requirements. Separately, the Payment Provider signs only its own link: that it issued `credential_id` under the mandate and, where it records it, how the User authenticated (`authentication`, section 4.3). The link is verifiable against `provider_jwks_uri`.

### 4.6 What the Payee checks

The Payee verifies mandates as AP2's Merchant rules require, which it MAY delegate to its processor. It also MUST check that:

1. The Payment Provider's link verifies against its published keys.
2. The payee in `terms` is the Payee's own domain.
3. `operation_ref` matches the revision it issued, and the revision has not expired. Any change to approval-bound data means the mandate cannot authorise the changed payment.
4. For `delegated`, the transaction falls within the signed constraints and `delegated_max`.
5. If `offer` is present, the purchase is booked on that offer.
6. Where it requires particular authentication methods for the amount, `authentication` in the Payment Provider's link lists them.
7. Where it requires particular claims for the amount, `claims` in the Payment Provider's link lists them, with a `record` wherever `intent` or `free` is listed.

User identifiers MUST be pairwise. A Payee that does not take mandates relies on the Personal Agent's statement, as operations section 8.1 describes.

### 4.7 Strong Customer Authentication (EEA and UK)

In the European Economic Area, a payment the payer initiates electronically generally needs Strong Customer Authentication (SCA) under PSD2 Article 97. For a remote payment, the authentication is dynamically linked to the amount and the payee (Commission Delegated Regulation (EU) 2018/389, Article 5). In the UK, the same requirements come from regulation 100 of the Payment Services Regulations 2017 and Article 5 of the FCA's technical standards on strong customer authentication (the UK SCA-RTS). This section relates SCA to the mandates above, so a Payee does not ask the User for a second approval where SCA already ran. It adds only what is specific to these markets; `authentication` itself is defined in section 4.3.

- **The Trusted Surface is where SCA runs.** In these markets, the Trusted Surface of section 4.3 is the payer's bank, the issuer's authentication step, or a Payment Provider performing SCA for them. The Personal Agent MUST NOT hold or relay the User's authentication elements.
- **Dynamic linking.** The amount and payee the User authenticates against MUST be the ones in `terms`, so `display_hash` covers them.
- **Evidence, not proof.** A recorded authentication is not in itself enough to prove that the User authorised the payment (PSD2 Article 72(2); in the UK, regulation 75(3) of the Payment Services Regulations 2017). `authentication` is evidence for the Payee to weigh, as section 4.3 says.
- **Exemptions.** The Payment Provider or issuer decides whether to apply an exemption; the Personal Agent never asserts one. Under scheme rules, liability for fraud can move to the party that applies it. In these markets, `authentication` in the Payment Provider's link therefore also carries `sca_exemption`. When an exemption was applied, `amr` lists only what the User actually completed, which can be nothing:

```json
"authentication": {
  "amr": ["fpt", "hwk"],
  "channel": "out_of_band",
  "sca_exemption": null
}
```

| Field | Meaning |
| --- | --- |
| `sca_exemption` | `null` when SCA ran. Otherwise the exemption the Payment Provider or issuer applied under Chapter III of Regulation 2018/389 or of the UK SCA-RTS: `trusted_beneficiary`, `recurring`, `low_value` or `transaction_risk_analysis` |

- **Payee-initiated payments.** Charges the Payee initiates under a mandate the User gave earlier, such as card merchant-initiated transactions or SEPA Direct Debit collections, are outside SCA. Their evidence sits at the moment the mandate is created (section 9, recurring payments).

## 5. Payment instrument types

Each method is an AP2 payment instrument `type`. For most small stores, `virtual_card` is the practical starting point.

| Type | What the Payee receives | Who enforces the limits | Suits |
| --- | --- | --- | --- |
| `virtual_card` | A single-use virtual card number | Issuer and network | Any store, on any processor |
| `card_network_token` | A network token and cryptogram | Network or token service | Stores whose processor accepts outside tokens |
| `processor_token` | A token minted by the store's own processor | The processor | Stores whose processor offers scoped agent tokens |
| `issuer_token` | An issuer-specific token | The issuer, as Payment Provider | Private-label store cards |
| `x402` | A signed x402 payment payload | x402 | Stablecoin payments |

### 5.1 `virtual_card`

A single-use virtual card issued through a network agentic programme (Visa Intelligent Commerce, Mastercard Agent Pay), limited by the issuer to the payee, amount and expiry. Every processor accepts an ordinary card number, so no enablement or new acquiring relationship is needed.

**PCI.** Visa and Mastercard both treat single-use virtual card numbers as outside PCI DSS scope, provided the card deactivates after one use and the systems handling it do not also handle ordinary card data. Each store should confirm its own position with its assessor. A Payee SHOULD pass the card through its processor's hosted fields or tokenisation, since some processors restrict server-side card-number APIs regardless of PCI scope. Where the agent completes the store's normal checkout instead, PCI responsibility sits with the agent or provider.

### 5.2 `card_network_token`

A network token and cryptogram. Few processors accept an outside token, and usually only after enablement. A review of processor documentation (24 November 2026, by Scelto) found:

| Processor | Accepts an outside network token and cryptogram |
| --- | --- |
| Stripe, WooPayments, Square | Not documented |
| Braintree | Yes; raw card data typically means the heaviest PCI self-assessment |
| Adyen | Yes, once enabled by Adyen support |
| Checkout.com | Yes, including a path for third-party tokens |

Where a field exists, the token passes through the merchant's server, so this type suits Payees on those processors with the PCI and enablement cost accepted.

### 5.3 `processor_token`

The Payment Provider asks the Payee's own processor to mint a token bound to the payee, amount and expiry, and the Payee charges it through its normal integration. An example is Stripe's Shared Payment Tokens (in preview), which carry limits on currency, maximum amount and expiry; Checkout.com and Adyen document similar agentic-commerce paths. The Payee names the processor in discovery, for example `{ "type": "processor_token", "processor": "stripe" }`, so an agent knows in advance which Payment Providers can pay it.

### 5.4 `issuer_token`

For cards on an issuer's own network, such as private-label store cards, where there is no network token to carry the limits. The issuer is both Payment Provider and authoriser: it enforces the limits and budget itself, and the Payee redeems the token over its existing issuer connection.

*Open: redemption, reserve and release against the card's limit, and refund fields for financed purchases are to be drafted by Synchrony, aligned with #65.*

### 5.5 `x402`

The signed x402 payment payload, following x402's own payment requirements and proof.

## 6. Operational guidance

Operations section 7 makes at-most-once the Company's obligation for the action. It is not an atomic transaction across a payment network and the Company, and a signed approval does not imply exactly-once settlement, so the extension uses durable correlation at both ends and a recovery path.

### 6.1 Correlation and idempotency

- **Payment Provider:** a payment request for an Operation revision that already has a credential returns that same credential; it never mints a second.
- **Payee:** correlates the payment with the Operation, as operations section 7 requires.
- **Processor idempotency key:** a Payee SHOULD derive it from both the Operation revision and the credential, so a retry after a timeout can produce only one charge.
- **Immutable context:** a retry that changes the payer or account, the Company or any approved term MUST be rejected.

### 6.2 Budgets (Level 3)

A delegated mandate describes a budget but cannot by itself stop two concurrent payments overspending it. The Payment Provider (or the issuer, for `issuer_token`) holds the budget state and:

- **Reserves** the amount atomically when it issues a credential.
- **Commits** the reservation when the rail confirms authorisation or capture.
- **Releases** it on decline, void, or expiry without use.
- Keeps it reserved while an outcome is `pending`.

When the User revokes a mandate, no new credentials are issued under it. Credentials already issued stay valid until `expires_at` unless the rail allows cancellation, in which case the Payment Provider cancels them. Reservations for work the Payee already accepted are reconciled as normal.

### 6.3 Unknown outcomes and recovery

- **Credential lifetime.** A credential stays valid until the Operation's `expires_at`, not until first use, so an agent retrying after a timeout resends the same credential. The Payee's at-most-once rule prevents a double charge.
- **Pending is not failure.** After a timeout where payment may have been accepted, the outcome stays `pending` and is reconciled under the same payment identity. No replacement credential is issued as though failure were certain.
- **Recovery from the rail.** With `rail_reference`, the Payment Provider and the agent can read the outcome from the rail, even after the credential and access token have expired. This is also the primary way to learn of settlement; an optional push from the Payee can follow Poppy's notification work.
- **Reconciliation.** The Payment Provider matches the forwarded result against the rail by `rail_reference` or `credential_id` and amount. A mismatch, or an authorisation with no report, is flagged to the User.
- **Unused credentials.** At `expires_at`, the Payment Provider cancels any unused credential and releases its reservation.

### 6.4 Refunds and returns

Returns depend on the Payee's own rules, such as the return window, conditions, return shipping fees and final-sale items. The Payee proposes a refund as its own Operation with those terms, and the money goes back on the rail it came from. For credit, the result carries `financing_reference`, because a return changes the plan.

## 7. Security and privacy

- **No underlying instrument in the agent.** The agent sees only a payee-bound, amount-capped, short-lived credential, never the User's real card number.
- **Key binding.** The Payment Provider issues credentials only within a Session bound to the agent's key, as the specification requires.
- **Substituted payees.** Prompt injection could make an agent request a credential for the wrong domain. The Payment Provider shows the payee domain on its approval page, and the payee is bound into `terms` and the mandate, so the credential fails at any other Payee.
- **Summary and terms mismatch.** The Payee writes both. The Payment Provider SHOULD compare them and refuse when the amounts differ.
- **Signed Operations.** Where the Payee takes mandates, it signs its Operation as AP2's checkout, so the Payment Provider need not trust the agent's relay. Otherwise, its checks on `operation_ref` and `terms` are the protection.
- **Pairwise identifiers.** User identifiers are pairwise per Payee, so Payees cannot link a User through the Payment Provider.
- **Data minimisation.** The Payment Provider needs only the payee, amount, currency and Operation reference. When the User's mandate does not depend on line items, the agent MAY send only those.
- **Untrusted content.** Operation text is Company content, so the specification's untrusted-content rules apply at the Payment Provider too.
- **Rules for agents.** A rule for Personal Agents binds only the agents that follow it. A Payee or Payment Provider cannot tell an agent that keeps the rules from one that has been altered or is hostile, so no claim rests on the agent's conduct or on anything the agent reports.
- **Deceived or pressured Users.** A User who was deceived or pressured into approving produces a valid mandate. Unless the Payment Provider's link lists `free`, nothing in the evidence speaks to that.
- **Records are personal data.** The holder keeps a record under its own data protection obligations, and shares it only for a dispute or as the law requires.

## 8. Relationship to other protocols

The extension ties Poppy's Session, Operation and approval to AP2's mandates and to whatever produces the credential and moves the money.

| Protocol | How it fits |
| --- | --- |
| Poppy 1.0, operations version 3 | The base: discovery, Sessions, Operations, `user` and `agent` approvals, declines and at-most-once |
| AP2 v0.2, Verifiable Intent | Roles, mandates, constraints, receipts and dispute evidence, profiled here for Poppy |
| #71, #74 (signed approvals) | Define the Operation reference this extension uses as `operation_ref` |
| Poppy `ucp` extension, UCP | For Payees that sell through UCP, UCP checkout is the payment mechanism and carries its own approval (section 8.1) |
| Visa Intelligent Commerce, Mastercard Agent Pay | Sources of `virtual_card` and `card_network_token` credentials |
| Visa Trusted Agent Protocol, Mastercard agent verification | Complementary: they identify the agent to the network; Poppy identifies it to the Payee |
| Private-label card networks | Use `issuer_token`; the issuer is Payment Provider and authoriser |
| x402 | An instrument type; the credential is the signed x402 payload |
| EMVCo agentic payment work | Card-specific intent and authentication data can travel in the credential `payload` |

### 8.1 Payees that use UCP

Poppy's `ucp` extension makes UCP the payment mechanism for a Payee that lists it. Payment goes through UCP checkout with a payment handler the two UCP profiles negotiate, and the checkout carries its own approval, so the Payee does not return Operations for it. Most retail Payees on Poppy today sell this way, including every Shopify store.

For those Payees, a Payment Provider takes part as a UCP payment handler rather than through this extension's Operation flow:

- The Payment Provider publishes a UCP payment handler that issues the same instrument types as section 5, bound to the checkout's amount, payee and expiry.
- AP2 mandates, where used, follow AP2's own integration with UCP, since AP2 is designed to work within UCP checkout.
- The operational rules in section 6 (idempotency, budgets, recovery) apply to the Payment Provider in the same way.

This extension does not define the handler itself; that belongs in UCP's payment handler framework. Open question 1 asks whether the two should share one definition of the Payment Provider.

## 9. Open questions

1. **UCP payment handler.** Should the Payment Provider role be defined once and reused by this extension and a UCP payment handler, so a Payee receives the same credential whether it sells through UCP or through Operations?
2. **Mandate evidence on approvals.** Should `operations` add an optional member for mandate evidence on `user` and `agent` approvals, rather than this extension carrying it alongside the approval?
3. **Signed approvals.** Is user signing through a Payment Provider (Level 2) an acceptable route for Poppy's signed-approvals roadmap item, alongside keys each User registers with each Company?
4. **`operation_ref` and summaries.** Operations version 3 lets a Company reword `summary` without a new revision, while the #74 reference covers `summary`. Should the reference cover `terms` only, or should any reworded summary need a new revision?
5. **Provider trust.** Proposed: a Payee allowlist is enough for now, supplied if needed by whoever publishes the Payee's `poppy.json`. Is a shared registry or certification needed later, as networks certify token requestors?
6. **Self-hosted agents.** Many independent builders run agents without a public client metadata URL, which is also on Poppy's roadmap. Could a Payment Provider vouch for such an agent's identity?
7. **Core or extension.** Should the payment field in API, MCP and Conversation requests become part of a later 1.x version, with instrument types and the AP2 profile left to extensions?
8. **First-time buyers.** A User with no account can approve in a signed-out Session, but the Payee still needs an email and, for goods, a delivery address. Should a Payment Provider supply these, with consent per Payee and only the fields requested?
9. **Financing offers.** Should `offer` and the offer-discovery proposal in #65 be merged, or kept as separate extensions that reference each other?
10. **Upstreaming to AP2.** Which additions should be offered to the FIDO Payments Technical Working Group: budget reservation, richer receipt outcomes, and `display_hash`?

## Appendix A. Interoperability test matrix

Proposed acceptance criteria for any implementation, independent of the rail. They are test cases, not claims that any implementation has passed them. Proposed by Turnkey, with store-side cases from Scelto.

| Level | Case | Acceptance criterion |
| --- | --- | --- |
| 1 | Amount, currency, payee or other approval-bound Operation data changes | The previous approval or credential cannot authorise the changed payment |
| 1 | A Payee or provider times out after it may have accepted a payment | Outcome stays `pending`, reconciled under the same payment identity; no replacement credential issued as though failure were certain |
| 1 | Payment succeeds, then the Company's action fails | Payment and action outcomes reported separately; void, refund or compensation follows the rail |
| 1 | Payment is declined or pending before the action starts | Reported as `action_status: not_started` |
| 1 | No settlement evidence exists | Not reported as settled |
| 1 | A retry changes the payer or account, the Company, or approved terms | Reuse of the existing authorisation or idempotency context is rejected |
| 1 | The action completes and the Payee collects payment afterwards | Valid without a credential; `action_status: completed`, no payment object |
| 1 | `expires_at` has a fractional second | Refused; an offset or `.000Z` form of the same moment gives the same `operation_ref` |
| 1 | An amount has more decimals than the currency allows | Refused; conversion never rounds |
| 2 | A Payee requires a mandate and the request has none, or a stripped one | Refused; no unsigned fallback |
| 2 | The User authenticated with a password and a texted code, and the Payee requires a biometric method for that amount | `authentication.amr` in the Payment Provider's link is `["pwd", "sms"]`; the Payee refuses, whatever `channel` says |
| 2 | In the EEA or UK, an exemption was applied and SCA did not run | `sca_exemption` in the Payment Provider's link names it; the Personal Agent cannot set or change it |
| 2 | A Payee requires `intent` for the amount, and the Payment Provider's link lists only `person` and `holder` | The Payee refuses, whatever `authentication` says |
| 2 | The Payment Provider's link lists `intent` or `free` without a `record` | The Payee treats the claim as absent |
| 3 | The Payee declines an agent approval | Nothing performed or charged; the agent does not resend the approval and asks the User before any new revision |
| 3 | Two concurrent payments compete for the last of a mandate's budget | Reservation is atomic; both cannot spend the same remaining amount |
| 3 | The mandate is revoked while an authorisation is reserved | No new credentials; accepted work and reservations reconciled as in section 6.2 |

## Appendix B. Operation reference test vectors

The Operation reference is defined in #74. In summary: the SHA-256 of the RFC 8785 canonical JSON of `operation_id`, `revision`, `summary`, `terms` (omitted when absent) and `expires_at`, encoded as base64url without padding. Before hashing, `expires_at` is converted to UTC as `YYYY-MM-DDTHH:MM:SSZ`; a fractional second other than zero is refused. Strings are hashed as UTF-8, escaped only as RFC 8785 requires. Contributed by Scelto and produced by two independent implementations, including FaceSign's.

### B.1 Without terms (the worked example in #74)

- `expires_at` `2026-10-08T12:45:00-07:00` → `fUO4lcit8LvKJK4qyu-uKdVLC_PkSWzLkD0k0IcJeU4`
- `2026-10-08T19:45:00.000Z` → the same value
- `2026-10-08T19:45:00.5Z` → refused

### B.2 A paid Operation

```json
{"operation_id":"ord_9Qx2","revision":"rev_2","summary":"Order: 1 × Canvas tote, total 34.90 USD, from shop.example","terms":{"total":"34.90","currency":"USD","payee":"shop.example"},"expires_at":"2026-11-28T11:00:00Z"}
```

- As written → `GjsBnCznTZFnU3BKnpVYJh3_ZgsZa6HQVLKWbfIYTEc`
- `expires_at` `2026-11-28T03:00:00-08:00` or `2026-11-28T11:00:00.000Z` → the same value
- `2026-11-28T11:00:00.250Z` → refused
- Payee `other.example` → `rBVj0vVY7x4eElTE6gMTHzKpx2VAMj1w9Nhjn7YqdK0`; a Payee whose domain is not the payee refuses the mandate

The summary's "×" (U+00D7) is deliberate: an implementation that escapes it as `×` gets a different value.

### B.3 Amounts

"34.90" USD converts to 3490 minor units exactly. "34.905" USD is refused.
