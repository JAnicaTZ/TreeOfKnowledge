# SignalLink TREE review: revoke, regrant, replay

SignalLink Protocol LLC | CAGE 16WJ1 | October 26, 2026 (America/Chicago)

## Result

The recovered v1.3.6 implementation passed all 75 original tests in a fresh local run. Three additive tests also passed. No Gate, Lua, SQLite executor, original harness or original test implementation was changed. Original source manifest: 58 files verified. The complete original ZIP is included unchanged.

An old, mathematically valid, unexpired permit for revoked grant g1 created zero new effects before or after fresh grant g2 was added. The new g2 permit executed. A newly signed permit referencing the revoked g1 also created zero effects. Executor restart, a deliberate privileged Redis revoked-flag reset, and a new configured epoch did not clear the SQLite fence. A separate Python audit verified 12 recorded signatures using supplied test public keys, checked the retained SQLite rows and reported PASS.

## Direct answer to Ana

Within the same domain and retained authoritative SQLite database, the old grant ID cannot regain protected effect authority through the provided protocol. Revocations are stored under PRIMARY KEY(domain, grantId), checked under the same SQLite writer lock as the effect insert, and have no supported delete/unrevoke route. The key excludes epoch, so changing epoch does not clear it. A fresh authorization must use a new grant ID. The signed request includes grantId; changing it invalidates the signature and request binding.

There is an important distinction: a privileged operator can edit Redis and set revoked=false. The test does exactly that. The Gate can then issue another permit for the old ID, but the unchanged executor still refuses its effect because SQLite retains the fence. This result is effect prevention, not a claim that no Redis field can ever be reset.

## Regrant test scope

v1.3.6 has no runtime grant-creation or reactivation API. The first two tests use a clearly marked trusted-operator fixture edit to add new grant g2 with the same permissions, preserving the existing ledger, held funds and g1 record. The new grant then goes through the unchanged Gate submit/reserve/start/permit path. UNKNOWN_OPERATION rejects an attempted REGRANT transition, and DOMAIN_EXISTS rejects overwrite provisioning. These are tests of the delivered implementation and a controlled regrant setup, not a newly implemented production lifecycle API.

The third case changes the executor's configured epoch and uses the trusted test signer directly. It tests only the executor boundary across epochs; it does not establish a production epoch migration workflow. An altered grantId without resigning is rejected. A prior already-executed intent can return its historical EXECUTED result after revocation, with no new effect; the target old permit in the new replay cases had never executed, so idempotency does not mask their result. A separate pre-revocation positive control establishes that g1 was executable before fencing.

| Check | Fresh observation |
| --- | --- |
| Original suite | 75 passed; 0 failed, skipped or cancelled |
| Original strict ordered case | 0 effect rows |
| Original concurrency cases | 24; 6 execution-first, 18 revocation-first; ordering invariant held |
| Disabled-check variants | 9 detected |
| Baseline supplied-key signature verification | 28 verified |
| Added regrant tests | 3 passed; 0 failed, skipped or cancelled |
| Old pending permit effects across added cases | 0 |
| Newly signed/reactivated old-ID effects | 0 |
| Fresh grant B effects | 3 (one per case) |
| Pre-revocation positive-control effects | 1 |
| Separate regrant SQL/signature audit | PASS; SQLite integrity ok; 12 signatures verified |

## Review package

- ORIGINAL_v1_3_6_Easy_Review_Kit.zip: original recovered ZIP, unchanged.
- signallink-v1.3.6/: original source and historical evidence; original SHA256SUMS retained; additive test/regrant.test.cjs and scripts/audit-regrant.py.
- signallink-v1.3.6/regrant-evidence/: fresh additive TAP, cases, public registries, SQL backup and separate audit.
- fresh-baseline-evidence/: fresh original-run result, log and complete evidence ZIP.
- run-review.sh: verifies the outer manifest, runs the original reviewer workflow, then runs the additive tests in a fresh directory and audits their new evidence.
- SHA256SUMS: all delivered files except this manifest itself.
- PROVENANCE.json: computed content record; no external timestamp or organizational signature.
- ANA_REPLY.txt: suggested message to accompany the actual ZIP attachment.

## Reproduce

Use a disposable Linux or WSL2 environment. Inspect the scripts, then run:

    bash run-review.sh

For a host with the pinned dependencies already available:

    REDIS_SERVER=/absolute/path/to/redis-server REDIS_CLI=/absolute/path/to/redis-cli bash run-review.sh --offline

Requirements: Node.js 20+, Python 3.12+, cryptography 50.0.2, Redis >=7.2 server and CLI (this run used checksum-pinned Redis 7.2.12). The original bootstrap can install project-local dependencies/build Redis; offline mode downloads nothing. No system service is installed. Preserve the printed new evidence directories for your own evaluation. Tests use loopback services, synthetic cents and temporary test keys; no live payment or external action is executed.

## Limits and delivery

These are first-party local synthetic results. Ana and her assistant have not independently reproduced this package. The protected effect is a SQLite INSERT, not an external payment, message, or robot command. Every protected writer must enforce the same authoritative database fence. A privileged SQLite rewrite, deleting the database, restoring a pre-revocation backup, compromising signing keys, or bypassing this executor is outside the demonstrated guarantee. Grant strings remain domain-scoped, not globally unique.

Revocation becomes effective at the SQLite COMMIT. It does not undo earlier committed effects. Recorded host times and hashes are not independent timestamping, organizational authentication, IP ownership proof, certification, or endorsement. No deployed service was changed.

The ZIP is prepared for the founder to attach directly in Ana's existing chat. It has not been transmitted to Ana by this assistant. The founder's private ChatGPT file link is not represented as a public or recipient-accessible download URL.
