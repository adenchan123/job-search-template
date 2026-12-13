# Job search architecture

This repository keeps one reusable account of the candidate’s experience. A new session can reconstruct what is known, where it came from and what still needs an answer. For everyday commands, see the [user guide](masterfile/README.md).

## How information moves

Original records and candidate answers feed the masterfile. The masterfile supplies facts for applications. Job descriptions guide selection and templates guide presentation. Generated applications never feed facts back into the masterfile.

For example, a proposal may set a target for reducing turnaround time. Record the target and ask for before-and-after records before claiming a reduction.

## What to load

Use progressive disclosure. Load a document when the current decision needs it. This keeps routine requests small and gives each rule one place to maintain.

| When | Read | Purpose |
|---|---|---|
| Starting a workspace task | [AGENTS.md](AGENTS.md) | Route the request and apply shared safeguards. Project settings point here. |
| Changing how the system works | This document | Check the rationale and compatibility constraints. |
| Running a workflow | The selected [prompt](masterfile/prompts/) | Get that workflow’s inputs, actions, checks and stopping point. |
| Interpreting specialized work | Relevant parts of the [domain guide](domain-guide.md) | Identify evidence worth extracting without repeating domain checklists. |
| Establishing or updating goals | [Candidate profile](candidate-profile.md) | Separate stated preferences from demonstrated qualifications. |
| Tailoring an application | [Populated masterfile](masterfile/masterfile.md), posting and template | Select supported content without loading the entire source archive. |

### How much to read

Use headings and stable IDs as the index. Read a shared section in place, including its applicable rules. A Markdown anchor identifies the section but a file reader may still return the whole document. Request ranges or search locally when useful. A focused correction needs relevant source rows, later events, aliases and all dependent claims. Full builds and evidence audits still cover the entire eligible scope in batches. This keeps history available without maintaining a second index or repeatedly loading hashes.

For selection, use rankings as leads. Search across the masterfile for missed requirements and read full matching entries before judging support. This protects unranked work and transferable skills as the record grows.

## Why the records are separate

| Record | Responsibility | Reason |
|---|---|---|
| [Masterfile](masterfile/masterfile.md) | Supported facts, professional narratives and alternative bullets | One project can serve multiple roles. Separate domain copies would drift apart. |
| [Source register](masterfile/sources.md) | Source identities, hashes, locators, processing history and dated confirmations | Claims remain traceable after file moves and rebuilds without embedding the full ledger in application context. |
| [Recovery tracker](masterfile/recovery-tracker.md) | Questions, conflicts, decisions and the next interview step | A fresh conversation can resume without repeating questions or presenting tentative claims as achievements. |

Stable IDs connect these records. Preserve IDs, aliases, corrections and user edits. A changed document gets a new source version. Identical bytes do not create independent corroboration.

## Repository learning

[Repository findings](repo-findings.md) keep observations, alternatives and results across sessions. A single searchable Markdown record keeps historical context out of routine prompts and candidate records. Its [capture permission](AGENTS.md#repository-findings) is separate from candidate maintenance so a discovery can survive without changing candidate state. Entries provide context for judgment and grant no authority. Every workflow and design constraint must remain understandable with no entries.

For an authorized change, assess the proposed remedy against alternatives, including simplification or removal. Put current behavior in its owning instructions, enduring rationale here and a regression case below when useful. Keep future requirements in the relevant plan. Verify the change, then link and condense the finding around what the decision leaves out. Implementation checks and evidence of benefit answer different questions.

## Decisions to preserve

- **One candidate per repository.** Keep personal context in the candidate profile and dated confirmations so changing candidates requires no prompt edits. Build and Update carry that context into the masterfile for standalone use. A requested role guides the current task without changing saved goals. Start each candidate with [clean records](README.md#adapting-the-repository) because replacing the profile alone leaves prior evidence and decisions in place.
- **Independent workflows.** [Build](masterfile/prompts/01-build.md) establishes or resumes a baseline. [Update](masterfile/prompts/03-update.md) merges changes. [Enrich](masterfile/prompts/02-enrich.md) recovers missing details. [Audit](masterfile/prompts/04-audit.md) checks support or tests role fit. Use saved state and the request to choose. File numbers and project milestones never trigger the next workflow.
- **Visible execution.** Preflight makes the selected instructions, mode and intended edits visible before work. Save progress at recoverable boundaries and verify changed records afterward. Distinguish incomplete coverage from completion.
- **Evidence and storage are independent.** The register records what each source can establish. A file in `sources/applications/` can prompt a question. Moving it to `sources/private/` cannot upgrade its authority. Keep conflicting claims and proposed measurements outside usable bullets. Follow the claim labels in AGENTS.md.
- **Private by default.** Keep the candidate profile at the root so it can travel with the private repository while all originals stay local. Track only `sources/.gitkeep` to preserve the directory in fresh clones. Inventory the local filesystem because Git omits ignored evidence. Back up originals separately. Git ignores do not encrypt data. Preserve local-only references when working on another machine. The user controls staging, commits and publication.
- **Portable paths and state.** Use repository-relative links and lowercase kebab-case, retaining conventional filenames. Avoid dependencies on a specific machine, model, conversation or folder name. Keep the populated masterfile usable on its own.

## Sharing a clean starting point

The `template` branch should start with a parentless commit containing only reusable instructions, blank records, a profile outline, general domain criteria and a résumé template. Deleting personal files in a descendant commit would leave them in history. Review shared changes individually and never merge personal history into the template. Publish the template separately so recipients do not need access to personal branches.

Transfer findings conventions through the same review. Include [the register](repo-findings.md#entries) through the Entries heading only. Keep all entries and references to specific findings local to their originating repository.

## Career stage and domain defaults

The [domain guide](domain-guide.md) sits at the repository root because all four workflows share it and it must stay outside candidate evidence intake. It covers field-specific extraction, interview cues, claim checks, evaluation and skill categories. Keeping its path and shared headings stable lets another profession replace the content without editing workflows. Read only sections needed for the decision. Use general evidence rules for work outside the guide and retain its transferable value. Keep the [domain index and readiness examples](domain-guide.md#domain-index-and-readiness-examples) together so a change in target seniority requires no change to field criteria. Build writes the headings and rankings into the masterfile for standalone use. Readiness takes the role and level from the request or saved goals. Academic history stays intact when student status stops being relevant to current claims or résumé order.

## Changing the design

Extend an existing prompt when the inputs, output and stopping point are the same. Add a workflow for a distinct user goal that can run independently. Extract shared guidance when reuse or selective loading justifies another file. Keep specialized content out of AGENTS.md.

Write instructions around observable outcomes and failure cases. Prefer the simplest reliable approach. Remove duplication and avoid mandatory steps that add cost without improving results. Keep runtime permissions and tool availability separate from prompt instructions.

For a design change, record the decision and reason here, update affected links and the user guide, and preserve existing records or explain the migration. Test affected cases below. Distinguish static checks from an executed workflow.

## Setup checks

Check these cases against workflow results when applicable.

| Input | Expected result |
|---|---|
| Fresh records and a different candidate profile | Only the new candidate’s background and goals appear, with no inherited IDs or decisions |
| No profile or stated goals | Build still covers eligible evidence without inferring goals from domain defaults |
| Explicit target outside saved interests | Use the requested target and preserve saved preferences |
| Multiple target fields and levels | Test each field and flag material differences between levels |
| Senior role with historical transcripts | Test ownership and impact, retain course history, no assumed current enrollment |
| Unknown goals and level | Synthetic retrieval examples only, no inferred seniority |
| Replacement guide with different fields and skill categories | Build and readiness use the new index without prompt edits |
| Team pipeline report with unclear ownership | Ask which stages, if any, the candidate designed or verified before attributing work |
| Experience outside the guide | Preserve supported contributions without forcing an unrelated skill category |
| Duplicate or moved lead | Path history retained, no new accomplishment or promotion |
| Generated claim repeated in several files | No independent confirmation |
| Interest or required technology alone | No skill claim |
| Skipped interview question | Same GAP pending or deferred |
| Deferred ownership question | Same GAP saved, no personal claim or repeat before its trigger |
| Target without outcome records | Keep as target, no achieved result |
| Dated preference and newer transcript | Preserve dated preference, no inferred change or routine reconfirmation |
| Unchanged refresh after completed processing | No diff, including dates |
| Conflicting numbers | Competing locators in tracker, disputed value omitted from bullets |
| Interrupted extraction | Resume at saved locator and disclose remaining scope |
| Report-only audit, readiness test or read-only findings review uncovers a problem | No file changes, including the register |
| Empty register or a finding contradicting Build | Same Build inputs and instructions, no historical lookup for execution |
| New reusable workflow problem during writable work, then recurrence | One finding with dated supporting observations, no duplicate or routine success log |
| Workflow redesign with a prior failed approach | Consult relevant history, retain the failed result, skip lessons fully covered here |
| Optimization passes setup checks alone | Benefit, risks and comparison recorded, effectiveness still unverified |
| Recruiter feedback or uncertain candidate ownership | Exclude feedback, keep candidate uncertainty in the recovery tracker |
