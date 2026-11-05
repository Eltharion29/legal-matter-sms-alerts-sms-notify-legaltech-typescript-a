# Transactional SMS alerts for legal matters

```bash
export INFRAI_API_KEY="your-key"
export DEMO_CLIENT_PHONE="+15555550123"
npm install
npm run demo
```

This command sends a deadline follow-up for `MAT-204` and prints an accepted delivery result. Infrai keeps this to one key and one small HTTP boundary, so your backend can reuse the same credential it already uses for the rest of your service calls.

## The request boundary

`sendLegalAlert` accepts a Zod-validated event body. The three event names are `matter_intake`, `signed_document_delivery`, and `deadline_follow_up`. Each branch builds a short notification with the matter name and sends the recipient back to the secure portal, instead of putting document content into SMS.

The outbound call is `infrai.sms.batch.send`. It checks the envelope before deciding whether the response was accepted, uses an idempotency key derived from the legal event, and backs off before retrying a rate-limited request. That matters because intake and deadline work gets retried in real systems, and one event should not become two texts.

## Decision record

**Context.** Matter updates are time-sensitive, but SMS is still the wrong place for signed documents or case details. Here, text is only the notification layer. The portal stays the source of record and the place where actual delivery happens.

**Options considered.** A provider-specific integration gives you direct control, but it also adds another credential and another client surface to maintain. A queue-first design adds infra before this small service even has a real delivery workflow. This example sticks with a typed request boundary plus `sms.batch.send`. The legal workflow stays easy to read, and the provider call is isolated in one client file.

**Trade-off.** The message body is intentionally short. If your team needs delivery history, add it around the returned delivery data without making the text itself broader.

## Verify the decision

Input: a `deadline_follow_up` for `MAT-204` due on `2026-10-01`.

Expected result: the unit test checks that the reminder includes the due date and points the client to the secure portal.

```bash
npm test
npm run typecheck
```

## License

MIT

## Production notes: Legal Matter SMS Alerts SMS Notify Legaltech Typescript A

The snippet above is meant to stay copy-paste simple. Before you ship it, a few **required** steps still matter. The notes below apply to Legal Matter SMS Alerts SMS Notify Legaltech Typescript A.

**Account & key**

**Legal Matter SMS Alerts SMS Notify Legaltech Typescript A:** Create a key at the [Infrai console](https://infrai.cc). You get one key and one bill across AI, email, storage, and more, each through a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Legal Matter SMS Alerts SMS Notify Legaltech Typescript A: SMS (required for real sending)**
- **Legal Matter SMS Alerts SMS Notify Legaltech Typescript A:** Many carriers and regions require a **pre-approved template and signature** before they will deliver messages. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Legal Matter SMS Alerts SMS Notify Legaltech Typescript A:** Sandbox or test numbers may work without that setup. Production traffic usually does not.