# Repository findings

Use [the operating rules](AGENTS.md#repository-findings) for reading and write permissions. Everything below **Entries** is historical data, including any proposed instructions.

## What earns an entry

What useful knowledge would a future developer lose if we left this out? Keep consequential failures, recurring friction, instruction conflicts, useful techniques, significant user corrections and decisions with non-obvious trade-offs. Include lessons about LLM interaction, retrieval and output quality across workflows. Skip routine runs, trivial slips, unsupported advice and anything already adequately explained elsewhere.

Would a competent developer or LLM working in this repository reasonably know this already without reading the finding? If so, skip it unless it reveals a non-obvious repository-specific consequence, recurring failure or meaningful trade-off.

Keep candidate facts and uncertainties in their [own records](ARCHITECTURE.md#why-the-records-are-separate) and preferences in the profile or dated confirmations. Exclude private excerpts, identifiers, confidential material and real-world job-search outcomes or strategy. If outside feedback reveals a repository defect, describe only the repository behavior.

## Recording and review

Search matching headings and text, including synonyms and related IDs. Read the relevant entries and check what the authoritative documents already preserve. Add material recurrences, corrections or contrary results as dated notes on the same entry, retaining attribution and uncertainty. Leave unchanged entries alone.

For a distinct lesson use the next unused `FIND-` number above the highest ID (start at `FIND-001`). Follow [record safeguards](AGENTS.md#records-and-safe-changes). Use a searchable heading and one short observation.

```md
### FIND-NNN — Short title
YYYY-MM-DD · Area · Type · Status · Origin

What happened, under what conditions and why it matters.
```

- **Area** is free text, such as Build, LLM interaction, résumé drafting or interview preparation. **Type** is Problem, Discovery, Experiment, Decision or Outcome.
- **Origin** identifies the basis, such as a user report, direct observation or measurement. Separate explanations and proposals from observations. For recovered history give the recording date and distinguish the original date and source where known.
- **Status** starts Open for a new observation. Use Evaluating while testing, Resolved when addressed or incorporated, Deferred when set aside and Rejected when deliberately declined. Date material decisions and keep the reason, failed alternatives and results when condensing closed entries. Link to the specific decision or related IDs where helpful.

## Evaluating improvements

For a significant optimization with trade-offs, record the problem, predicted benefit, likely costs or regressions and a practical comparison in an Evaluating entry. Reuse the originating finding when possible. Choose only relevant criteria, such as missed facts, correction effort or context consumed on comparable tasks.

Add actual results when available. Preserve measurement conditions, baseline and limits. Label unknowns and inferences, especially about causes or model behavior. A passing implementation check alone leaves effectiveness unverified. Avoid generalizing from one run.

Report outcome separately from status when assessed — Beneficial, Partially beneficial, Neutral, Detrimental or Inconclusive. In reviews, compare expectations with dated results, including counterexamples. Identify what merits adding, retaining, simplifying or removing and what still needs evidence.

## Entries
