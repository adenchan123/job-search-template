# Using the masterfile

Open the repository root in your assistant. If it doesn’t load [AGENTS.md](../AGENTS.md) automatically, ask it to read that file first. A new chat can continue from the saved records. Name a topic, file or record ID to focus an update or interview. Ask for a general refresh to check all approved paths.

For a new candidate or a different field, start with [repository setup](../README.md#adapting-the-repository).

## First build

1. To check the inputs before making changes, ask “Preflight only for Build. Show the prompt path, available inputs and exclusions, then stop.”
2. Ask “[Build my masterfile](prompts/01-build.md).”
3. Review coverage in the [source register](sources.md). If coverage is `PARTIAL`, ask “Resume the incomplete build.” Before the first build, Update only logs new inputs.

## Maintain the record

Choose the request that matches what changed. These workflows can run independently after the first build.

| Goal | Example request |
|---|---|
| [Fill gaps](prompts/02-enrich.md) | “Resume the interview from the recovery tracker. Start with my most recent project.” |
| [Add evidence or correct a claim](prompts/03-update.md) | “Update my masterfile with the new transcript and my correction to the project dates.” |
| [Change saved goals](prompts/03-update.md) | “Update my search goals from the revised candidate profile.” |
| [Audit claims](prompts/04-audit.md) | “Check the evidence, bullet quality, technical depth and repetition. Report only.” |
| [Test role fit](prompts/04-audit.md#readiness-tests) | “Test my saved targets.” Or “Test all [example roles](../domain-guide.md#domain-index-and-readiness-examples) at my target level.” |

You can pause an interview or skip questions. For an independent audit, start a fresh chat. Readiness is always read-only. Include **report only** for an audit to prevent edits. Otherwise an audit may correct clear transcription or reference errors and record gaps. Wording and consolidation suggestions stay in the report.

## Review changes

- Check the [masterfile](masterfile.md) for the updated profile, experience, skills and résumé bullets.
- Follow a claim’s `SRC` ID to the [source register](sources.md) to check the supporting document or dated confirmation.
- Review the [recovery tracker](recovery-tracker.md) for unresolved conflicts, unanswered questions and the next interview topic.

## Tailor a résumé

Specify the posting and template for this application. A one-off target leaves saved goals unchanged.

> Tailor my résumé to the attached posting using the populated masterfile and the template in `templates/`. Flag uncovered requirements separately and save the draft in `generated-applications/`.

Review the draft before submitting it yourself. If you spot a factual error, request an Update with the correction so future drafts use the corrected record.
