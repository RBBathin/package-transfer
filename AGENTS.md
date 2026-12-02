# Agent Instructions

**Strict Rules:**
- Agents must ask for the user's approval before editing `AGENTS.md` or `SKILLS.md`.
- Never work directly on the `master` or `main` branch.
- Always verify if your current task aligns with the active branch. If it does not, create a new branch. Do not create a new branch if you are continuing existing work on the appropriate branch.

The root `AGENTS.md` and `SKILLS.md` files must remain universally applicable to the entire repository. If you conceptualize a new instruction or skill that is specific to a certain context and not universal, create it within the `.agents/` or `.skills/` directories instead.

**Directory Structure:**
- `.agents/{type}/{name}.md`
- `.skills/{type}/{name}.md`

**Indexing Rules:**
- All references and indexing for files within the `.agents/` and `.skills/` directories MUST be written as bullet points directly within this `AGENTS.md` file. 
- Do not use or create central index files (such as `README.md`) inside the `.agents/` or `.skills/` directories.
- All indexes must be written within this `AGENTS.md` file.

**Examples of Direct Indexing:**
- IF working with credentials: READ `.agents/rules/credential.md`
- IF working with Git rules: READ `.agents/git/rules.md`
- IF managing pull requests: READ `.agents/git/workflows.md`
- IF modifying database structures: READ `.skills/db/structure.md`
- IF implementing caching: READ `.skills/workflows/caching.md`
- IF updating data models: READ `.skills/models/structure.md`

## Index

- IF working with Git rules, branching, or pull requests: READ `.agents/git/workflows.md`
- IF writing commit messages: READ `.agents/git/commits.md`
- IF continuing the Wally manifest work: READ `.agents/memory/tasks/wally-manifest.md`

## Suggesting New Content

While working, if you discover a useful idea, rule, or skill that could improve `AGENTS.md` or `SKILLS.md`, do not apply the changes immediately. Instead, upon finishing your current task, suggest the new additions to the user and allow them to decide whether to integrate them.
