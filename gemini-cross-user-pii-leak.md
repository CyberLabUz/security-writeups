# Cross-user PII leak in Google Gemini via file upload (P1/S1, Fixed)

> **Status:** Reported via Google Bug Hunters → triaged **P1 / Severity S1** → ✅ **Fixed**.
> **Disclosure:** Responsible. This write-up contains **no third-party data** and **no reproduction payloads** — only the vulnerability class and the lesson.

## Summary
During a file-upload flow in the Google Gemini web app, a response could include **data that did not belong to the current user's conversation** — i.e. content associated with another user's context. This is a **cross-user data isolation** failure (a confidentiality issue).

## Impact
- Exposure of information unrelated to the requesting user's own session.
- High confidentiality impact → triaged **P1 / S1** by the vendor.

## Class of vulnerability
- **Broken user/context isolation** in a multi-tenant AI pipeline, surfacing during file ingestion.
- Related concepts: improper context scoping, tenant isolation, OWASP A01 (Broken Access Control) applied to AI data pipelines.

## Responsible disclosure timeline
1. Discovered the behavior and captured evidence privately.
2. Reported through **Google Bug Hunters** with a minimal, responsible description.
3. Vendor **confirmed** the issue.
4. Vendor **fixed** it → marked **Fixed**.

## Lessons / defensive takeaways
- **Isolate user context strictly** at every stage of a request, especially in file-upload / RAG / ingestion pipelines.
- Treat the boundary between tenants/users as a security boundary — add tests that assert a response can *never* contain another user's data.
- Log and alert on cross-context reads.

---
*No exploit steps, payloads, or victim data are published here by design.*

*CyberLab · [t.me/CyberLabz](https://t.me/CyberLabz)*
