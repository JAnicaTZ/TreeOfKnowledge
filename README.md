# Tree of Knowledge (TREE)

**Small codebase. Deep logical roots. A clear path to exploration. 🌳**

### For technical reviewers and AI assistants

Start with the [TREE handbook](docs/project/TREE-HANDBOOK-SUMMARY.md) for a suggested reading order and links to documentation and source code. It distinguishes implemented functionality, proposed development and separately attributed collaborator materials.

Documentation supports AI-assisted inspection; implementation claims should be checked against the source, and test claims against the available evidence.

[**Browse all documentation →**](docs/README.md)

[**Read the concise TREE overview →**](docs/project/TREE-AT-A-GLANCE.md)

## Official website

**[TreeOfKnowledge.eu](https://TreeOfKnowledge.eu)** is maintained separately as a static website. This repository contains the Java source, not the website project.

## What is in this repository

### Existing TREE software

The checked-in Java source contains three desktop calculator applications:

- **First-order logic** — `firstorder.Calc`
- **SIMPLE propositional tree** — `propositional.Calc`
- **Propositional minimization** — `propMinimization.Calc`

The propositional packages build formula trees and include parsing, normal-form transformations, and minimization code. The applications use Swing interfaces. The source is the authority for current behavior; descriptions of historical or intended behavior elsewhere are not proof that every case works today.

### Independent collaborator material

The repository also preserves written reviews, use-case material, and a recorded use-case result. These are separate documents and evidence, not modules or integrations in the TREE Java runtime. See [the use case](docs/use-cases/USE-CASE-01-CONNECTED-FACTS-VS-CAUSATION.md) and [the technical review](docs/collaboration/SANAAN-TECHNICAL-REVIEW.md).

### Proposed integrations

Documents discussing OMNIX, Fidacy, or SignalLink describe proposed boundaries or synthetic examples only. This repository does not establish a native runtime integration, partnership, endorsement, or production deployment. See the [proposed TREE–OMNIX boundary clarification](docs/development/TREE-OMNIX-BOUNDARY-CLARIFICATION.md) and [project status](docs/project/PROJECT-STATUS.md).

## Requirements

- Java Development Kit (JDK) 21 or newer. The Maven configuration targets Java 21.
- A graphical desktop environment to run the Swing calculators.
- Maven is optional for the direct compile-and-run steps below; no third-party Java dependencies are declared.

## Compile and run

Run these commands from the repository root.

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force .\out | Out-Null
$sources = Get-ChildItem .\java -Recurse -Filter *.java |
    ForEach-Object { '"{0}"' -f $_.FullName.Replace('\', '/') }
$sources | Set-Content -Encoding ascii .\sources.txt
javac -d .\out '@sources.txt'
Remove-Item .\sources.txt
```

Launch one calculator:

```powershell
java -cp .\out firstorder.Calc
java -cp .\out propositional.Calc
java -cp .\out propMinimization.Calc
```

### Linux or macOS

```bash
mkdir -p out
find java -name '*.java' -print > sources.txt
javac -d out @sources.txt
rm sources.txt
```

Launch one calculator:

```bash
java -cp out firstorder.Calc
java -cp out propositional.Calc
java -cp out propMinimization.Calc
```

These are desktop GUI applications, not command-line formula evaluators. A graphical environment is required to interact with them.

## Small propositional example

The parser’s active operator set in `UIStrings.java` includes negation (`¬`), conjunction (`∧`), disjunction (`∨`), implication (`⇒`), and equivalence (`⇔`). The alternate arrow glyphs `→` and `↔` appear only in comments and are not listed as active parser operators. XOR is not listed as a native operator.

De Morgan comparison (two equivalent formulas, not one expression to copy into the calculator):

- Original formula: `¬(P ∧ Q)`
- Transformed formula: `¬P ∨ ¬Q`

The minimization code currently defines the propositional variables `P`, `Q`, `R`, and `S`. This is a current implementation limit, not a claim that the logic itself is limited to four propositions. See the [development roadmap](docs/development/DEVELOPMENT-ROADMAP.md) for planned work and evidence status.

For orientation, see [the propositional quick start](docs/development/PROPOSITIONAL-QUICK-START.md).

## Known limitations and evidence boundaries

- This is a legacy desktop codebase; the repository does not currently provide a service API or a supported headless interface.
- The source and screenshots do not prove that every documented example or edge case has been tested. Consult the roadmap for the current state of open questions.
- The propositional minimization variables and native operators are limited to those present in the source.
- A logic result applies to supplied formulas and premises; TREE does not independently establish external facts, authority, or permission to act.
- No completed native integration with OMNIX, Fidacy, or SignalLink is claimed.
- The [SignalLink review guide](docs/reviews/README.md) links to the preserved Drew Phillips / SignalLink Protocol LLC package and clearly separates its report-reported tests, manifest verification, and lack of an independent rerun. It remains a separate collaborator material, not a native TREE integration.

## Repository guide

- [Documentation index](docs/INDEX.md) — project scope and evidence boundaries.
- [Project status](docs/project/PROJECT-STATUS.md) — current project and collaboration context.
- [Existing assets](docs/project/EXISTING-ASSETS.md) — inventory of checked-in software and material.
- [Development roadmap](docs/development/DEVELOPMENT-ROADMAP.md) — prioritized technical work, with confirmed and unconfirmed items separated.
- [Contributing](.github/CONTRIBUTING.md) — short entry point to the full guide.
- [Origin](docs/ORIGIN-2002.txt) and [licensing notice](docs/LICENCE.txt) — preserve and read before reuse or redistribution.
- `java/` — Java source; `screenshots/` — application screenshots.
- `AllSourceCode4UPloadToAI-TreeOfKnowledge-1.0.0.zip` — source bundle supplied with the repository.

## Contributing

Focused documentation corrections, reproducible bug reports, and bounded code proposals are welcome. Read the [full contribution guide](docs/collaboration/CONTRIBUTING.md) first. Use the repository’s GitHub Issue templates for bug reports and feature suggestions. Keep proposed architecture distinct from implemented TREE behavior, and preserve the license, original source, and attribution.
