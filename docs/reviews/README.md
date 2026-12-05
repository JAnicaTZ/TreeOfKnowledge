# Review archive

The original archive is available in this repository as:

- [Download `SignalLink_TREE_Review_2026-10-26.zip`](SignalLink_TREE_Review_2026-10-26.zip)
- SHA-256: `7320bad2d01325a77996e22e7052e2f29c05925c2cfb4379210b10fec13c4634`
- Author: Drew Phillips / SignalLink Protocol LLC
- Review document: [REVIEW_REPORT.md](signallink/2026-10-26/REVIEW_REPORT.md)
- Original report path inside the ZIP:
  `SignalLink_TREE_Regrant_Review_2026-10-26/REVIEW_REPORT.md`

The ZIP is preserved unchanged. The report is also extracted unchanged to [signallink/2026-10-26/REVIEW_REPORT.md](signallink/2026-10-26/REVIEW_REPORT.md); no backend or other package contents are unpacked into the repository. The summary below distinguishes independent archive verification from claims recorded in that report.

## Package contents and reading guide

The package contains a review report, the recovered SignalLink v1.3.6 source and historical evidence, fresh baseline evidence, regrant evidence, manifests, checks, and reproduction scripts. Read it in this order:

1. The extracted [REVIEW_REPORT.md](signallink/2026-10-26/REVIEW_REPORT.md) for the first-party summary and limits.
2. `SignalLink_TREE_Regrant_Review_2026-10-26/SHA256SUMS` for the delivered-file hash manifest.
3. `SignalLink_TREE_Regrant_Review_2026-10-26/signallink-v1.3.6/START-HERE.md` and `run-review.sh` if you intend to reproduce or inspect the package locally.

The package does not need to be unpacked into the TREE source tree.

# Problem reviewed: revoked permission before execution

The demonstration examines an authorization that was valid before revocation but is replayed after it. The expected protected-effect boundary is that an old grant ID must not regain protected effect after revocation, while a newly granted ID may proceed under the package's controlled fixture. The supplied implementation records revocation in SQLite and checks the fence under the same writer lock as the effect insert.

The demonstrated protected effect is a SQLite INSERT. It is not an external payment, message, robot command, or change to a deployed service. The report also records limits such as privileged SQLite rewrite or database restoration outside the demonstrated guarantee.

# Package review summary

The described package is `SignalLink_TREE_Review_2026-10-26.zip`, containing material for SignalLink v1.3.6.

## Evidence categories

### Author/package-reported test results

The report says that 75 original tests passed in a fresh local run and that 3 additional regrant tests passed. These are separate package-author-reported runs: 75 original tests plus 3 additive tests, for a total of 78 package-reported test outcomes. The 75-and-3 figures do not describe an independent rerun.

### Independent manifest verification

A separate assistant verification checked all 79 entries of the external SHA-256 manifest; all 79 corresponded to the package contents. The 79 entries are manifest items, not a count of test executions or signatures.

### Independent test rerun

No independent rerun of the package test procedure has been performed in this repository. The test counts above remain package-author-reported results until an independent environment reproduces and records them.

The demonstration is local and synthetic. It is not evidence of production readiness or native integration with TREE. The report remains separate first-party evidence supplied by the package author.

This package review summary is retained as a report description plus a separate manifest-verification result. The test counts and demonstration description above remain claims recorded in the report inside the ZIP; they were not independently rerun. The package does not provide evidence for production readiness or native TREE integration.
