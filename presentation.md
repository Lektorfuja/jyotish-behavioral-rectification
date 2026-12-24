Slide 1 — Title

Behavioral Rectification in Jyotish
Reconstructing Natal Charts from Observed Behavior
Versioned Charts · Multiple Computation Variants · Blinded Evaluation
GitHub: Lektorfuja/jyotish-behavioral-rectification

📋 Slide 2 — The Problem

Traditional Jyotish depends on birth time.
Birth time is often uncertain, rounded, or unavailable.
Question: can observed behavior — interviews, speech, reactions — serve as a signal to reconstruct or refine a natal chart?
This project treats behavior as the primary signal, not birth time alone.

📋 Slide 3 — What This Repo Is (and Is Not)

It is a research workspace for behavioral rectification in Jyotish.
It is early stage: one chart version, a methodology draft, no preregistration filed yet.
It is not a claim that astrology is empirically validated.
The symbolic-vs-empirical distinction is documented explicitly in docs/symbolic-vs-empirical.md.

📋 Slide 4 — Core Approach

Use observed behavior as the signal.
Reconstruct or refine chart candidates.
Compare variants — do not merge them.
Version each output separately.
Keep every assumption traceable.

📋 Slide 5 — Computation Variants

Each chart is computed with multiple variants, each run in a Linux terminal (Swiss Ephemeris via swetest or pyswisseph).
A variant is defined by:

    Ayanamsa: Lahiri / Raman / KP

    House system: Whole Sign / other

    Node type: Mean / True

    Ephemeris version

    Command or script used

📋 Slide 6 — Versioned Charts

Each variant produces a separate chart version.
Variants are compared, not merged.
Current example: charts/ronaldo-cristiano/deepseek-v1.md
Rationale: preserve traceability and avoid conflating incompatible assumptions.

📋 Slide 7 — Blinded Evaluation (Planned)

A methodology draft exists in methodology.md.
Blinded evaluation is part of the design.
No preregistration filed yet — this is a known gap.
Future work: formalize the evaluation protocol before scaling.

📋 Slide 8 — Repository Structure

charts/ — versioned chart outputs
methodology.md — behavioral rectification methodology
docs/ — variants, symbolic-vs-empirical notes
README.md — project overview

📋 Slide 9 — Current Status

One chart version completed: Cristiano Ronaldo draft.
Methodology draft in place.
No preregistration yet.
Early-stage research workspace.

📋 Slide 10 — Limitations and Cautions

Not an empirical validation of astrology.
Single chart example — no generalizability claims.
Methodology is a draft, not finalized.
Blinded evaluation not yet executed.
Preregistration absent.

📋 Slide 11 — Next Steps

File preregistration.
Expand chart versions and variants.
Execute blinded evaluation.
Document variant comparisons systematically.

📋 Slide 12 — Q&A / Contact

GitHub: Lektorfuja/jyotish-behavioral-rectification
Open to methodological feedback.
Thank you.
