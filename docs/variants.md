# Variants

This document defines what a **computation variant** is in this repository, why variants are compared rather than merged, and how the *Phaladipika* (Mantreshwara) tradition is used as the interpretive basis.

## Purpose

Behavioral rectification produces candidate charts. A candidate chart is not a single object: it depends on computational choices (ayanamsa, house system, node type, ephemeris) and on interpretive choices (which classical text supplies the rules). This document makes those choices explicit so that each chart version is reproducible and comparable.

## What counts as a variant

A variant is the full tuple of choices below. Two charts belong to the same variant only if every field matches.

| Field | Options | Notes |
|---|---|---|
| Ayanamsa | Lahiri / Raman / KP | Default: Lahiri |
| House system | Whole Sign / other | Default: Whole Sign |
| Node type | Mean / True | Default: Mean |
| Ephemeris | Swiss Ephemeris version | Record the version string |
| Computation command | `swetest` or `pyswisseph` script | Record the exact command or script path |
| Interpretive basis | *Phaladipika* (Mantreshwara) | See below |

## Interpretive basis: *Phaladipika*

This repository uses **Mantreshwara's *Phaladipika*** (c. 12th–13th century) as the interpretive basis for reading charts.

*Phaladipika* is a practical manual within the Parashari tradition. It systematizes and develops principles from *Brihat Parashara Hora Shastra* (BPHS) and other sources, and it makes some contextual modifications of its own — for example in planetary friendship/enmity tables, house significations, and methods for assessing planetary strength.

Consequences for this repository:

- Where *Phaladipika* and BPHS disagree, ***Phaladipika* takes precedence** unless a variant explicitly states otherwise.
- Any rule taken from another text (BPHS, Jaimini, KP, etc.) must be flagged in the chart version's metadata and must not be silently mixed into a *Phaladipika* reading.
- If a later variant is built on a different interpretive basis, it is a **new variant**, not a revision of an existing one.

## Rules for variants

1. **One variant, one chart version.** Each variant produces its own chart version file. Do not merge outputs of different variants into one file.
2. **Variants are compared, not merged.** Differences between variants are findings to report, not errors to resolve by averaging.
3. **No silent defaults.** Every chart version must record all fields from the table above, even when the default is used.
4. **Reproducibility.** The computation command and ephemeris version must be sufficient for a third party to regenerate the chart.
5. **Interpretive changes are variant changes.** Changing the interpretive basis (e.g., from *Phaladipika* to BPHS) creates a new variant, not an edit to an existing one.

## Chart version metadata (template)

Each chart version file should begin with a metadata block:
