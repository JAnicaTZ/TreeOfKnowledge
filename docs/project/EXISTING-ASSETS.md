# Existing assets

This inventory describes material present in the repository checkout. It distinguishes the TREE program from separate documents and proposed integrations.

## Existing TREE program

The `java/` directory contains source for three Java desktop calculators:

- `firstorder/` — first-order logic calculator and finite interpretation/search code;
- `propositional/` — SIMPLE propositional tree application;
- `propCommon/` — shared propositional formulas, parsing, and analysis;
- `propMinimization/` — propositional normal-form and minimization code.

The project has a `pom.xml` that targets Java 21. The checked-in tree includes source and screenshots; it does not include built `.jar` application files. The repository also contains `AllSourceCode4UPloadToAI-TreeOfKnowledge-1.0.0.zip`, a source bundle.

## Independent and supporting material

The repository includes written collaborator review, collaboration records, a propositional use case, test-result notes, screenshots, and independent collaborator materials. These materials are not separate runtime modules and do not establish native integration. Their location and scope are listed in the [documentation index](../../docs/INDEX.md).

The Drew Phillips / SignalLink Protocol LLC review package is preserved as [SignalLink_TREE_Review_2026-10-26.zip](../../docs/reviews/SignalLink_TREE_Review_2026-10-26.zip), with a [review guide](../../docs/reviews/README.md) and an extracted [REVIEW_REPORT.md](../../docs/reviews/signallink/2026-10-26/REVIEW_REPORT.md). Its report is SignalLink material, not source or a native component of the TREE Java implementation.

## Proposed, not integrated

The OMNIX, Fidacy, and SignalLink discussions describe responsibility boundaries, possible interfaces, or synthetic examples. No completed native integration or production deployment is present in the checked-in Java program.


## Origin and reuse

- [Origin record](../../docs/ORIGIN-2002.txt)
- [License](../../docs/LICENCE.txt)

Preserve the original source, author attribution, and license. Consult the license before reuse or redistribution.
