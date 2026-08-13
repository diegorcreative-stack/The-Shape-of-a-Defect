# The Shape of a Defect

**Why per-record validation misses systematic corruption — and a cheap technique that catches it**

*Diego Ramos — August 2026*

---

I lost data to a bug that passed every check I had.

I'm building a manuscript editor. It stores annotations — highlights tied to characters, places, timeline events — as character offsets into paragraphs. A write-ordering bug displaced six annotations in one paragraph by exactly 106 characters each.

Here's what my system said about those six rows:

- Ranges valid: `0 ≤ start < end ≤ length` ✅
- Paragraph references resolve ✅
- `PRAGMA integrity_check` ✅
- Foreign keys ✅
- Every unit test green ✅
- Zero errors thrown ✅

The corruption sat there for weeks. I found it eventually by writing a forensic query, and by then the original offsets were gone — there was no record of where those annotations were supposed to be.

Nothing was broken. Everything was wrong.

## The two questions

There are two questions you can ask of stored data, and almost every tool you're handed answers only the first.

**"Is this record well-formed?"** — foreign keys, CHECK constraints, type systems, schema validators, integrity checks, ORM validations. Every one of them is **intrinsic and per-record**. Each looks at one row and asks whether it satisfies rules about itself.

**"Does this data look like something a bug made?"** — almost nothing does this. No database offers it. No framework ships it. You write it yourself, which is why most people never do.

Your toolbox answers question one. Your worst failures are question two.

## The insight

My bug was never visible in any single record. It was visible in the **relationship between them**.

Six independent annotations don't all drift by the same integer. Random corruption produces varied deltas. Human editing produces varied deltas. Only **one systematic operation applying one wrong value to a group** produces identical deltas.

So don't validate rows. Look for a correlation only a bug could create.

## The technique

I call it **constant-displacement cohort detection**. The whole thing:

```python
from collections import defaultdict

# 1. Maintain a known-good baseline
baseline = {record_id: value, ...}

# 2. Diff current state against it
deltas = [(r.container, r.id, r.value - baseline[r.id]) for r in current]

# 3. Group by (container, delta)
groups = defaultdict(list)
for container, rid, delta in deltas:
    groups[(container, delta)].append(rid)

# 4. Any group with 2+ members and a non-zero delta is a COHORT
cohorts = [
    {"container": k[0], "delta": k[1], "records": v}
    for k, v in groups.items()
    if len(v) >= 2 and k[1] != 0
]
```

That's it. Twenty lines, trivially cheap, and the signal-to-noise is enormous.

If deltas were independent, the probability that *k* records share an exact non-zero integer delta collapses geometrically. Six records sharing one is not something coincidence produces. You can set the threshold at **2** and get near-zero false positives — you don't need statistics, you need only to notice that coincidence isn't an explanation.

## Two properties that make it worth building

**It converts a silent failure class into a loud one.** My corruption threw nothing, broke nothing, and passed database integrity checks. With this running it would have been a same-day bug report instead of an archaeology project.

**It works retroactively.** Run it against historical data and it finds damage that happened *before you wrote the detector*. Very few correctness tools have that property, and it's the only reason I was able to characterize my damage at all.

## It generalizes

The pattern is: **detect defects by their signature across records, rather than by validating records individually.** Every one of these passes per-record validation:

| Signature | Underlying bug |
|---|---|
| N rows share an identical wrong timestamp | Batch job took one clock reading and reused it |
| N records attributed to the same wrong owner | Session or tenant variable leaked across a loop |
| N prices off by the same factor | Unit conversion applied twice |
| N files truncated to the same length | Fixed buffer size |
| N foreign keys pointing at the same wrong parent | Off-by-one in a lookup |
| N translation strings shifted by one key | Index misalignment on import |
| N sessions with identical durations | Timer never restarted |

The actionable version: **for every batch job, migration, or systematic write in your system, ask what pattern it would leave across records if it were subtly wrong — then write a detector for that pattern.**

It's forensics, not validation.

## What it costs you

**You need a baseline.** You can't compute a delta without a known-good prior state. This is the one hard prerequisite, and if you don't have one, building one is probably the highest-leverage change available to you — it enables this technique and a lot else. Periodic snapshots, an audit log with prior values, or event sourcing all work.

Beyond that:

1. **Stable record identity** across baseline and current. If IDs churn, you can't pair rows.
2. **A diffable quantity.** Numeric is easiest; anything with a distance metric works.

One more thing: **inject a synthetic cohort and require your detector to catch it.** A detector that has never fired is unproven. If deleting the check doesn't fail a test, the check isn't doing anything.

## On prior art

I want to be straight about what's mine here, because I think the honest version is more useful.

Grouping records by their deviation from a baseline is not new. Accounting reconciliation has hunted constant-offset errors for a century. Data observability tools — Monte Carlo, Anomalo, Deequ — do column-level distribution-shift detection. Tripwire was doing baseline-and-diff file integrity in 1992. Sequence alignment in bioinformatics routinely finds reads sharing a constant offset.

What I think is worth naming is the **framing**, and where it applies: any system whose correctness rests on per-record validation has a blind spot exactly the size of its systematic bugs. The more of your data is written by code rather than by people, the wider that blind spot gets — because a human makes ten different mistakes and a loop makes one mistake ten times.

Per-record validation is built for the first case. Most of your data is now the second.

---

*Published as prior art. Free to use, no patent claims, no attribution required — though I'd enjoy hearing if it catches something.*