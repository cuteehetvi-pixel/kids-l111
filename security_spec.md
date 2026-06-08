# Security Specification for KidQuest Explorer

## 1. Data Invariants
- **Authentication**: All read and write operations require a valid, authenticated session (e.g. anonymous or email authenticated user).
- **Ownership (Logical Isolation)**: A user can only read, create, update, or list `Student` documents and their associated subcollection `ProgressLog` items where the document's `ownerUid` matches the client's `request.auth.uid`.
- **System Integity**: All document IDs must conform to trusted alphanumeric pattern string matching (`isValidId`).
- **Temporal Integity**: Timestamp properties (`createdAt`, `lastActive`) must be safely typed.
- **Strict Keys**: Document payloads must only contain schema-validated properties. All extra, shadow, or ghost fields must be rejected.
- **Immutability**: Crucial structural attributes like document `id`, `createdAt`, and `ownerUid` are immutable after creation.

---

## 2. The "Dirty Dozen" Attack Payloads (Validation Checklist)

### Student Profile Collection (`students/{studentId}`)

1. **The Ghost Field Insertion (Shadow Update)**
   - Attempt: Append unrequested boolean property `isAdmin: true` to bypass administrative level protections inside parent boundaries.
   - Target Outcome: `PERMISSION_DENIED` (Strict Key count & hasOnly enforcement fails).

2. **The Owner Spoofing Attack (Identity Theft)**
   - Attempt: Submit profile with `ownerUid: "hacker_uid"` trying to write to another cadet's document space.
   - Target Outcome: `PERMISSION_DENIED` (`incoming().ownerUid == request.auth.uid` validation triggers mismatch).

3. **Value Poisoning (Corrupt Type injection)**
   - Attempt: Push `stars: "one_million"` (string instead of integer type) to cause memory leakage or UI layout wreckage.
   - Target Outcome: `PERMISSION_DENIED` (`incoming().stars is int` fails).

4. **Resource ID Denial-of-Wallet Poisoning (Path Variable Injection)**
   - Attempt: Save a profile where `id` or document path is a highly nested, 2KB junk character string.
   - Target Outcome: `PERMISSION_DENIED` (`isValidId` length threshold triggers abort).

5. **Cross-Tenant Account Hijacking (Unauthorized Update)**
   - Attempt: An authenticated anonymous user tries to write/edit a `Student` document belonging to a different `ownerUid`.
   - Target Outcome: `PERMISSION_DENIED` (`existing().ownerUid == request.auth.uid` comparison blocks modification).

6. **Passcode Pass-by Injection (Improper Format)**
   - Attempt: Supply a passcode containing letters like `"abcd"` or longer strings `"12345"` to break authentication logic.
   - Target Outcome: `PERMISSION_DENIED` (regex match or length size checking rejects write).

7. **Negative Values Abuse (Integer Out-of-bounds)**
   - Attempt: Post profile with `stars: -100` or `screenTimeConsumed: -3600` to manipulate mathematical operations.
   - Target Outcome: `PERMISSION_DENIED` (`incoming().stars >= 0` check protects logic).

8. **Over-limit Screen Duration**
   - Attempt: Override device settings with `screenTimeLimit: 999999` to lock out parental screen controls limits.
   - Target Outcome: `PERMISSION_DENIED` (`incoming().screenTimeLimit <= 60` threshold controls validity).

### Progress Log Subcollection (`students/{studentId}/progress/{progressId}`)

9. **The Orphan Progress Log Attack**
   - Attempt: Write a duplicate, standalone progress log under a `Student` path that doesn't actually exist on the database.
   - Target Outcome: `PERMISSION_DENIED` (`exists(/databases/$(database)/documents/students/$(studentId))` parent check fails).

10. **The Score Forgery Hack**
    - Attempt: Write a finished progress log where `score: 50` while `maxScore: 10` (achieving scores higher than maximum allowed questions limit).
    - Target Outcome: `PERMISSION_DENIED` (`incoming().score <= incoming().maxScore` mathematical invariant is checked).

11. **Malicious Invalid Activity Type injection**
    - Attempt: Write progress with `activityType: "hack_database"` (invalid enum value).
    - Target Outcome: `PERMISSION_DENIED` (`incoming().activityType in ['lesson', 'quiz', 'game']` check evaluates false).

12. **PiI Blanket Scan / Client Delegation Scan**
    - Attempt: Scan the collection without any query filters, expecting database rule filters to be ignored by default.
    - Target Outcome: `PERMISSION_DENIED` (`allow list` evaluates resource owner constraints safely).

---

## 3. Test Runner (Draft Plan `firestore.rules.test.ts`)
- Configured using `@firebase/rules-unit-testing` or described as test coverage plan to prove blocking of the Dirty Dozen.
