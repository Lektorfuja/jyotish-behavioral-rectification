# Methodology — Behavioral Rectification in Jyotish

**Version:** draft v1.1
**Last updated:** 2026-12-23
**Mode:** C — rectification by behavior (not hypothesis testing)

---

## 1. Purpose and scope

- **What this method does:** reconstructs or refines a Jyotish natal chart
  using observed behavior as the signal, rather than birth time alone.
- **Type:** applied rectification (behavioral), not an empirical test of
  astrology as such.
- **Scope:** public figures with recorded interviews, where behavior can be
  observed blind to birth data.
- **Out of scope:** claims that astrology is validated; prediction of events;
  medical, legal, or financial advice.

## 2. Theoretical basis

- **Tradition:** Jyotish (Vedic astrology) only. Western astrology
  characteristics are not used.
- **Zodiac:** sidereal.
- **House system:** Whole Sign (canonical unless a variant says otherwise).
- **Grahas:** Sun, Moon, Mars, Mercury, Jupiter, Venus, Saturn, Rahu, Ketu.
- **Levels used:** Rashi (D1); Navamsha (D9) and other vargas: [to be decided].
- **Symbolic vs. empirical:** characteristics of grahas/rasis/bhavas/nakshatras
  are **symbolic constructs from tradition**, not measured variables. See
  `docs/symbolic-vs-empirical.md`.

## 3. Input data

- **Behavioral input:** recorded interviews; behavioral notes written **blind**
  to birth date/time.
- **Birth data:** date, time, place; source and confidence recorded per person.
- **Time accuracy:** if time is uncertain, Lagna and houses are reported only
  with an explicit uncertainty flag; Rashi-level positions are independent of
  time.

## 4. Astronomical parameters (variants)

Because charts are computed in a **Linux terminal** with Swiss Ephemeris,
parameters are organized as **variants**, not as a single fixed set. Each
variant is a tuple:

| Parameter | Allowed values |
|---|---|
| Ayanamsa | Lahiri / Raman / KP |
| House system | Whole Sign / [other] |
| Node type | Mean / True |
| Ephemeris version | [specify per variant] |
| Command | `swetest ...` or `python scripts/<name>.py` |

**Canonical variant:** [to be chosen — e.g., `lahiri-whole-mean`].
**Rule:** any change to a variant parameter produces a **new chart version**.
Variants are compared, not merged. See `docs/variants.md`.

## 5. Procedure

1. Watch interviews; write behavioral notes **blind** to birth data.
2. Open birth data; compute the chart **in the Linux terminal** using a
   specified variant.
3. Build the **candidate space**: possible charts given the uncertainty
   (e.g., 12 Lagnas if time is unknown; Rashi positions if date is doubted).
4. For each candidate, extract chart features (graha in rashi/bhava/nakshatra,
   dignities, yogas).
5. Score agreement between behavioral notes and each candidate using a
   **formal criterion** (see §6).
6. Select the best-scoring candidate; record confidence and runner-up.
7. If birth data is known, check whether the rectified chart matches the
   recorded chart; record the result either way.
8. Repeat across **variants**; report whether the conclusion is variant-stable.

## 6. Agreement criterion (formal)

- **Feature list:** [to be defined — e.g., 10 behavioral indicators per factor]
- **Scoring:** [to be defined — count of matches, weighted score, or expert
  scale with two independent raters]
- **Conflict rule:** [to be defined]
- **Blinding:** the rater does not know which candidate is the recorded chart.

## 7. Control and baseline

- **Randomized charts:** generate M random charts per person as a baseline for
  "best agreement by chance."
- **Permuted pairs:** match behavior of person A with chart of person B.
- **Variant control:** run the baseline under each variant to check whether
  the result depends on ayanamsa/house system.

## 8. Uncertainty handling

- **Uncertain birth time:** report Lagna/houses with uncertainty; consider
  Rashi-only analysis when time is unreliable.
- **Ayanamsa sensitivity:** check nakshatra boundaries; report shifts.
- **Multiple comparisons:** account for number of candidates and number of
  variants.
- **Variant stability:** a result is "robust" only if it holds across variants.

## 9. Output

Per person: behavioral notes, candidate space, scores, selected chart,
confidence, comparison with recorded chart, variant comparison, limitations.

## 10. Reproducibility

- Fixed parameters per variant; fixed sources; fixed scoring rule; fixed
  blinding protocol.
- **Terminal commands are recorded verbatim** in `scripts/` and in each chart
  file.
- Notebooks run "Restart & Run All" from raw data to figures.
- Raw data checksummed (`SHA256SUMS`).

## 11. Known limitations and bias risks

- **Overfitting:** more candidates make it easier to find a "matching" chart.
- **Vague characteristics:** broad descriptors match many charts; baseline is
  essential.
- **Interview effect:** on-camera behavior is not everyday behavior.
- **Selection bias:** public figures are not a random sample.
- **Post-hoc interpretation:** blinding must be procedural, not declared.
- **Variant shopping:** comparing variants after seeing results inflates
  false positives; canonical variant must be fixed in advance.
