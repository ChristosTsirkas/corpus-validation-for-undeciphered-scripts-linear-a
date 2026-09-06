# Disclosure: AI assistance and authorship

**This document provides a transparent account of how generative AI contributed
to the project and how authorship, evidence, verification, and responsibility are
handled.**

---

## Summary

This project was developed with substantial assistance from large language
models, including Anthropic's Claude. **Chris Tsirkas is the sole human author
and project director.**

Chris Tsirkas defined the research questions and scope, supplied and selected
source material, determined the methodological boundaries of the project, made
the final analytical and software-design decisions, reviewed and redirected the
work where necessary, and determined the content released with the project.

AI systems assisted with software implementation, execution of analyses, tests,
documentation, source organization, implementation alternatives, and manuscript
drafting. They are **not** treated as authors, rights-holders, or independent
scholarly authorities.

Responsibility for the claims, interpretations, software, documentation, and
released manuscript remains with the named human author.

## Evidence and verification

AI-generated or AI-assisted material is not treated as evidence in itself.
Historical, epigraphic, and philological claims are intended to be traceable to
cited sources and to the evidential status recorded in the paper and supporting
documentation. Computational claims are tied to documented implementation,
null models, power analysis, regression tests, checksums, and reproducible
pipeline behaviour.

Reproducibility establishes that the documented computation can be inspected and
rerun. It does not by itself establish that every historical premise,
transcription, sign identification, or epigraphic judgment is correct. Where a
claim requires direct plate-level adjudication, that boundary is stated
explicitly rather than being hidden by the computational result.

The project therefore separates four things that should not be conflated:

1. published source material and direct documentary evidence;
2. scholarly interpretation of that evidence;
3. computational implementation and statistical results; and
4. judgments or proposals that remain open to further specialist review.

Five substantive claims were withdrawn or reversed during development and are
documented in the paper (§12.7), together with the reasons for their rejection.
Their retention in the methodological record is part of the project's audit
discipline, not a qualification of the surviving results as a class.

## Human authorship and research direction

Chris Tsirkas is a software architect, author, and independent researcher with a
long-standing engagement with ancient Greek literature, metre, and dramatic
form. His published work includes translations and adaptations of Euripides,
original tragedies in classical and modern Greek metre, and the 2024 book-length
study *Τραγωδία – Λόγος, Ρυθμός και Ψυχή* ("Tragedy: Word, Rhythm and Soul",
ISBN 978-960-6879-79-1), which examines the aesthetic, structural, and metrical
anatomy of Attic tragedy and includes discussion of Aristoxenian harmonic theory.

A separate project, the *Ancient Greek Verse to Music Composer*
(https://ancient-greek-music-composer.duckdns.org/), applies computational
methods to ancient Greek verse and musical realization. That work is adjacent to
the present subject rather than evidence for any specific Linear A claim.

The present Linear A project does not rely on credentials as evidence. Its
claims are intended to stand or fall on the cited sources, the documented corpus
construction, the divergence register, the statistical design, the released
code, and the stated limits of each result.

## Domain-specific limits and verification targets

**Corpus provenance.** The working corpus is an unreviewed extraction of a
non-peer-reviewed tabulation of a published edition. Three sweeps against
independent witnesses substantially address this limitation, but do not erase
the distinction between the digital working corpus and direct autopsy of the
published material.

**The Packard replication.** The method was reconstructed from the primary source
in stages and corrected as additional pages and tables became available (§8.2).
The released version documents those corrections and reproduces the reported
analysis under the final reconstructed rules.

**Philological and epigraphic judgments.** Genre tagging, sign-identity decisions,
and readings of GORILA conventions were made from the available documentation
with AI assistance and human review. Plate-level examination is documented
separately in `docs/PLATE_COLLATION.md`; claims that require specialist autopsy
remain identified as such.

**The D4 finding.** The AB21/AB22 result rests on a fifteen-of-fifteen agreement
between two witnesses against a third at the sign-family level. This is strong
comparative evidence for the mapping result reported in the paper, while the
remaining gender-variant question is explicitly left open pending plate-level
collation.

## A note on the SigLA data

The SigLA-dependent results use data from a publicly served file, `database.js`,
under its stated CC BY-NC-SA 4.0 license: attributed, non-commercial, share
alike. No authentication or technical protection measure was involved.

An earlier draft of this disclosure described not having asked the authors first
as a lapse. On review that was an over-correction: the license affirmatively
grants the relevant use, subject to its terms. The text was therefore replaced
with the factual licensing statement above. Correspondence with the authors has
since been sent as a courtesy and to establish a documented route for others;
see `data/README.md` item 3 and `docs/SOURCES.md` for the current position.

This correction is retained in the disclosure because it illustrates the
project's review process: AI-assisted drafting can produce confident wording
that still requires human legal, methodological, and editorial judgment.

## Citation

Cite the work under the named human author. The project's use of generative AI
is documented separately and transparently here; it is not presented as
authorship.

Suggested form:

> Tsirkas, C. (2026), *Auditing the Unread — A Corpus Validation Framework for
> Undeciphered Scripts, with a Demonstration on Linear A*.
> https://github.com/ChristosTsirkas/corpus-validation-for-undeciphered-scripts-linear-a

## Contact

Corrections, objections, and documented challenges to the data, method, or
interpretation are welcome. Issues can be opened in the repository so that
claims and corrections remain publicly traceable.
