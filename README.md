# jyotish-behavioral-rectification

Behavioral rectification in Jyotish: reconstructing natal charts from observed
behavior, with versioned charts, multiple computation variants, and blinded
evaluation.

## Status

Early stage. One chart version (`charts/ronaldo-cristiano/deepseek-v1.md`).
Methodology draft. No preregistration filed yet.

## What this repo is

A research workspace for **behavioral rectification** in Jyotish: using observed
behavior (interviews, speech, reactions) as the signal to reconstruct or refine
a natal chart, rather than birth time alone.

It is **not** a claim that astrology is empirically validated. See
`docs/symbolic-vs-empirical.md`.

## Computation variants

Charts are computed with **multiple variants**, each run in a **Linux terminal**
(Swiss Ephemeris via `swetest` or `pyswisseph`). A variant is defined by:

- ayanamsa (Lahiri / Raman / KP)
- house system (Whole Sign / other)
- node type (Mean / True)
- ephemeris version
- command or script used

Each variant produces a **separate chart version**. Variants are compared, not
merged. See `docs/variants.md`.

## Structure

