# Payments Incident Triage Runbook

A sample customer operations workflow for triaging delayed, failed, returned, or duplicate payments. This portfolio document uses fictional scenarios and does not describe an employer's internal process.

## Purpose

Create a consistent first response, capture the details needed for investigation, route the issue to the right team, and keep the customer informed.

## 1. Intake

Collect only the information needed to locate and understand the payment:

- Customer or business account reference
- Payment or transaction reference
- Date and time, including time zone
- Amount, currency, and payment rail
- Current status and exact error message
- Sender and recipient details required by the approved support workflow
- Whether one payment or multiple payments are affected
- Business impact and any deadline

Never request passwords, one-time codes, full card numbers, private keys, or seed phrases. Ask customers to redact personal or financial information from screenshots.

## 2. Initial checks

- Confirm the payment reference and the latest available status.
- Check the documented processing window and any relevant service or partner status notice.
- Review the payment timeline and prior support actions.
- Confirm whether the issue is pending, failed, returned, completed, or possibly duplicated.
- Record what was checked so the next team does not repeat the same steps.

Do not tell the customer to retry a payment when a duplicate or in-flight transaction is possible.

## 3. Classify and route

- **Pending or delayed:** Confirm the expected processing window and route for partner or operations review if it has passed.
- **Failed:** Capture the error and identify whether the next review belongs with Support, Payments Operations, or a banking or processing partner.
- **Returned:** Confirm the return status and share only the next step supported by the documented process.
- **Possible duplicate:** Preserve both references and request review before recommending another attempt.
- **Multiple customers affected:** Flag the broader scope through the designated incident channel.

## 4. Escalation handoff

Include the following in the handoff:

- Customer or account reference using approved internal identifiers
- Payment reference, timestamp, amount, and currency
- Current status and customer impact
- Error details and relevant sanitized evidence
- Checks already completed
- Scope: one transaction, one account, or multiple customers
- The specific question or action needed from the receiving team

## 5. Customer updates

Explain what is known, what is being reviewed, and when the next update will come. Do not speculate about root cause or promise a resolution time that the responsible team has not confirmed.

Example: “I confirmed that the payment is still processing and sent the transaction details to our payments team for review. I’ll update you as soon as I have more information. I can’t confirm a delivery time yet.”

## 6. Resolution and documentation

- Confirm the outcome with the responsible team.
- Explain the resolution and next steps in plain language.
- Record the confirmed cause, actions, and timestamps.
- Note whether a help article or runbook needs an update.

## Portfolio examples

- [Synthetic ACH delay case](examples/synthetic-ach-case.md)
- [Incident intake template](templates/incident-intake.md)
