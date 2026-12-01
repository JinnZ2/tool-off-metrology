> Read first: [READING_PROTOCOL.md](READING_PROTOCOL.md) (how to read this repo).
> Map, not prescription. Errors are data. Check it. Built for the need, revisable.

> Before reading or editing anything here, read READ_ME_THIS_WAY.md.
> Mismatches, dead ends and odd names in this repo are kept on purpose.

# tool-off-metrology

Exploration of missing measurement tools.

Seed repo. CC0. Repo name provisional.

---

## What this is

Detect when learning/skill is being designed out of a work environment,
using measurements the environment's own instruments cannot make.

The problem is not that skill loss is hard to see. It is that every
standard instrument pointed at it reads wrong in a specific, repeating
way:

```
self-report        corrupt exactly where it matters — the least skilled
                   are the most confident                          [lit:high]
tool-on metrics    measure performance WITH the tool; aided scores rise
                   while unaided scores fall                       [lit:med]
attention counting scores the NOVICE higher — the calibrated operator
                   samples sparsely and reads as disengaged        [inf]
```

When the standard instrument reads backwards, that IS the signal. So
the method reads skill off its shadow rather than off a dial: find
where accounted-for cost ≠ observed outcome (**residual**), where the
instrument scores competence backwards (**inversion**), and probe
cold-start first-trial-only, which is the sole honest direct test
(**tool-off**).

Absence of an instrument is logged as a finding in its own right, not
as a caveat.

Full argument, evidence, and open questions:
[`negative-space-metrology.md`](negative-space-metrology.md)

---

## Lineage tags

Every asserted edge carries one. Untagged claims are the defect.

```
[obs]     direct field / operator observation
[inf]     inference, untested
[lit]     literature, with confidence — [lit:high] [lit:med] [lit:low]
[open]    unresolved
[gap]     no instrument exists
```

Specs may add local tags and declare them in their own tag list
(`emotion-reading-spec.md` adds `[panel]`).

Tags do not get promoted. `[inf]` becomes `[lit]` when there is a
citation, and not before.

---

## Docs

```
negative-space-metrology.md   the framework. why direct measurement fails,
                              the three detectors, the decay clock, the FCE
                              residual, prediction-horizon skill, and the
                              open questions Q1–Q7

emotion-reading-spec.md       operator-side reading method: content × gain,
                              the impedance threshold with its inward/outward
                              split, the verb-not-noun test. a worked case of
                              a functional instrument that exists only on a
                              carrier clock

sensor-panel.md               the content side of that method — what each
                              channel reads and what it is blind to. carried
                              entries and schema-derived candidates, kept in
                              separate columns

unnamed-instruments.md        catalog of real, in-use human instruments
                              with no formal name — transducers, and the
                              storage formats that hold what they read.
                              every entry declares where it works and what
                              it is blind to. that declaration is what
                              separates the catalog from dowsing

experiments.md                proposed protocols, one or more per catalog
                              entry. each states what a null would kill and
                              what it would leave standing. nothing run yet

protocol-bench.html           the protocol set as a filterable index —
                              cost, carrier clock, and what each null kills.
                              generated from experiments.md, not a source

plan.md                       research roadmap. what each open question needs,
                              what would falsify it, what is blocked on what,
                              and what to do first

CLAUDE.md                     conventions for anyone (or anything) editing here
```

The `harness/` tree sketched in the framework's §9 is a sketch. No code
exists yet.

---

## How to read it

Nothing here is finished, and the tags say which kind of unfinished.
The repo has one known failure mode, named in the framework's §7:
calibrated reasoning underneath, inflated at the headline. "Convergence
across domains" is what the work supports; "general law" is not. If you
find that seam anywhere — including in text added later — strip it.

---

## License

CC0. See [`LICENSE`](LICENSE). Take it, use it, no attribution needed.


<!-- independent-audit-project-v0.1 -->
## Independent audit project

Note 2026-12-01: This repository is linked to the [Independent Code Audit, Anchor Resilience and Historical Precedence Protocol v0.1](https://github.com/JinnZ2/JinnZ2/blob/main/AUDIT_PROTOCOL.md) — **PROPOSED**. See the [oldest-first progress list](https://github.com/JinnZ2/JinnZ2/blob/main/audit/REPOSITORY_STATUS.md) and [this repository’s current state](audit/PROJECT_STATUS.json). Publication is not audit completion or independent verification; original artifacts and registered baseline history remain intact.
<!-- /independent-audit-project-v0.1 -->
