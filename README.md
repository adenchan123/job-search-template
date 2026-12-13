# Job search

This repository uses Markdown files and an AI assistant to maintain a career history and tailor résumés. The assistant consolidates source documents into a masterfile. Each application draws on the same record, so corrections carry forward to future drafts.

This template starts with a blank candidate profile and no preset profession. Candidate details, field-specific guidance and résumé formatting live in separate files so you can change each independently.

**Already set up?** See the [masterfile guide](masterfile/README.md) for the first build, ongoing maintenance and tailored applications.

## Repository layout

| Path | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Workflow selection, evidence rules and file permissions |
| [repo-findings.md](repo-findings.md) | Lessons and experiments about how the repository works |
| [candidate-profile.md](candidate-profile.md) | Candidate background and goals |
| `sources/` | Local originals, ignored except for `.gitkeep` |
| [domain-guide.md](domain-guide.md) | Field-specific criteria for evaluating experience |
| [masterfile/](masterfile/README.md) | Workflow prompts and saved records |
| `job-descriptions/` | Target postings |
| `templates/` | Résumé formatting |
| `generated-applications/` | Tailored drafts, excluded from factual intake |

See [ARCHITECTURE.md](ARCHITECTURE.md) for design decisions and the rationale behind these boundaries.

## Learning from repository use

During writable tasks the assistant saves useful discoveries automatically and mentions them when saved. Routine success needs no entry. You can also say “Record this as a finding” and describe what happened and why it matters.

Try these read-only review requests.

- “Review findings about Build. Which problems keep recurring?”
- “What have we learned about working with LLMs? Which approaches did we reject and why?”
- “Which optimizations still lack evidence of improvement? What could we simplify or remove?”

Ask separately to implement a change. Existing workflows work with an empty register. Keep real-world job-search results and personal details out of it.

## Adapting the repository

### Clone a clean starting point

Use the URL of a repository that publishes the parentless `template` branch. Replace `<repository-url>` before running these commands.

```sh
git clone --single-branch --branch template --no-tags --no-local <repository-url> job-search
cd job-search
git remote remove origin
git branch -m main
```

Removing the original remote keeps your changes local until you connect your own private repository. If you maintain the template, share it through a separate repository containing only the clean branch. A single-branch clone limits what gets downloaded. Anyone with access to the personal repository may still read its other branches.

### Assistant setup

Use an assistant that can read and write repository files and read your source formats. There’s no build tool or background service.

Open the repository root in your assistant. If you use a ChatGPT project with the repository connected, paste the following into the project instructions. Assistants that automatically load [AGENTS.md](AGENTS.md) can skip this step.

```text
Use the connected job search repository and relative paths.
For workspace tasks, read and follow root AGENTS.md first.
If missing or inaccessible, tell me before dependent work.
Answer general questions without loading repository files.
```

### Set the candidate and field

Fill in [the candidate profile](candidate-profile.md) with dated background and goals. Leave unknowns blank. Keep personal details out of `AGENTS.md` and assistant settings.

The template includes general criteria in the [domain guide](domain-guide.md). To specialize it, add a section for each field, link it from the domain index and adapt the skill categories. Keep the shared headings so the workflow links continue to work. Adjust [the résumé template](templates/resume.tex) to suit your field.

### Add source material

Create missing folders as needed.

- Put historical résumés in `sources/resumes/`, project artifacts in `sources/projects/` and standalone records directly in `sources/`.
- Keep transcripts and sensitive originals in `sources/private/`. Back up all of `sources/` separately. Fresh clones contain only the placeholder. Git ignore rules do not remove previously tracked files or history. Tracked records can still contain filenames, hashes and extracted details. Review them before sharing.
- Old tailored applications in `sources/applications/` can suggest follow-up questions only.

Once the inputs are in place, [run the first build](masterfile/README.md#first-build).
