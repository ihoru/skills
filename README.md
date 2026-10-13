# Agent Skills

A directory of my reusable skills for Codex, including skills maintained here and skills packaged with other tools.

## Skills in this repository

| Skill | Description | Typical use cases |
| --- | --- | --- |
| [kindle-import-notes](kindle-import-notes/SKILL.md) | Import native Kindle highlights and text notes, queue cloud uploads, and verify delivery. | Restore notebook exports; migrate notes to revised editions; fix local-only imports. |
| [epub-notes-with-images](epub-notes-with-images/SKILL.md) | Recover EPUB illustrations for Kindle notebook exports, with reviewed image associations and portable HTML/Markdown. | Restore missing pictures in notes; prepare illustrated input for book summaries. |
| [book-notes-from-kindle](book-notes-from-kindle/SKILL.md) | Turn Kindle HTML, illustrated EPUB notes, or My Clippings.txt into Markdown book notes with important images and English-Russian vocabulary, with optional Sheets and Notion publication. | Summarize book highlights; collect quotations and exercises; maintain a vocabulary spreadsheet and book library. |
| [dockerfile-review](dockerfile-review/SKILL.md) | Review Dockerfiles and related container configuration for evidence-backed correctness, security, reproducibility, and operability improvements. | Audit a Dockerfile; assess Compose or Kubernetes context; implement focused fixes when explicitly requested. |
| [glab-address-discussions](glab-address-discussions/SKILL.md) | Fetch unresolved GitLab merge-request discussions, implement actionable feedback, and validate changes. | Address reviewer feedback; track unresolved comments through implementation. |
| [setup-project-delivery](setup-project-delivery/SKILL.md) | Configure Docker or Compose, optional PyPI publishing, and optional GitHub Actions deployment to a server. | Containerize an application; publish a Python package; deploy automatically after successful `main` checks. |
| [setup-git-fork](setup-git-fork/SKILL.md) | Configure a checkout to push to your fork, with a change preview and required confirmation. | Set the fork as `origin`; preserve the original as `upstream`; update branch tracking. |

## Skills packaged with tools

These skills are maintained in their tool repositories. Follow the links for installation and usage; this directory contains only a brief catalog entry.

| Skill | Description | Typical use cases |
| --- | --- | --- |
| [local-transcription](https://github.com/ihoru/local-transcription/blob/main/skills/local-transcription/INSTALL.md) | Transcribe local audio or video into speaker-labeled TXT and SRT, then proofread the results. | Transcribe recordings; generate subtitles; review transcription errors. |

## Pinned upstream skills

These six upstream skills are exact, commit-pinned snapshots. Their top-level links point into `vendor/`; license evidence and attribution are recorded in [upstreams.json](upstreams.json).

| Skill | Typical use |
| --- | --- |
| [postgres-database-migration](vendor/timescale/postgres-database-migration/SKILL.md) | Plan and test PostgreSQL schema migrations. |
| [vercel-react-best-practices](vendor/vercel/vercel-react-best-practices/SKILL.md) | Review React and Next.js performance. |
| [redis-core](vendor/redis/redis-core/SKILL.md) | Choose Redis data structures and key conventions. |
| [redis-connections](vendor/redis/redis-connections/SKILL.md) | Configure clients, pooling, and pipelining. |
| [redis-security](vendor/redis/redis-security/SKILL.md) | Configure Redis authentication, TLS, and access controls. |
| [redis-observability](vendor/redis/redis-observability/SKILL.md) | Monitor Redis and investigate performance. |

[Trail of Bits Differential Review](https://github.com/trailofbits/skills/tree/main/plugins/differential-review) is tracked as a **complete native Codex plugin**, including its agents, command, skill, and references. It is installed from its pinned Git marketplace rather than copied into this catalog.

Follow [upstream maintenance and post-merge activation](docs/upstream-skills.md) to update or install this group. For example, after activation: `Use $redis-core to review this cache's data model.`

## Getting started

### Install through your coding agent

Pass the repository link to your coding agent with the skills you want. For a skill packaged with a tool, pass its linked skill directory so the agent installs from the owning repository. For Codex, copy one of these prompts.

**Install one skill:**

```text
Install setup-project-delivery from https://github.com/ihoru/skills for use in Codex. Use the repository's default branch.
```

**Install several named skills:**

```text
Install glab-address-discussions and setup-project-delivery from https://github.com/ihoru/skills for use in Codex. Use the repository's default branch.
```

**Browse first and choose:**

```text
Read the skill directory in https://github.com/ihoru/skills and list all skills, including those linked from other tool repositories, with a short description and use cases for each. Ask me to choose one or more, then install only my selected skills for use in Codex from their owning repositories. Follow linked skill paths and use the default branch for repository-only links.
```

These prompts install the skills; invoke them separately to perform a task.

### Install manually

For a skill listed under **Skills in this repository**, clone this repository and run the following from its root. Set `skill` to the selected name.

```sh
skill=setup-project-delivery
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/$skill" "$HOME/.agents/skills/$skill"
```

The symlink keeps the repository as the source of truth: pulling updates also updates the installed skill. Keep the checkout in place. Existing installations do not need another symlink.

### Use an installed skill

Invoke an installed skill in Codex while working in the target project:

```text
Use $glab-address-discussions to address the unresolved feedback on GitLab MR !123 in this repository.
```

```text
Use $setup-project-delivery to add Docker Compose and automatic deployment on main pushes. Skip PyPI publishing and keep the running services unchanged until the next feature deployment.
```

`setup-project-delivery` is manually invoked; Codex will not select it automatically.

```text
Use $setup-git-fork to configure this checkout for my fork. Ask for the fork link, show what will change, and wait for my confirmation.
```

```text
Use $book-notes-from-kindle to turn this Kindle export into a Markdown file with vocabulary, theory, exercises, humor, books, and quotations. Publish the vocabulary to Book Vocabulary and the notes under Book Notes in Notion. Return links only.
```

```text
Review this repository's Dockerfile for concrete improvements. Include related build and Kubernetes configuration, cite exact lines, and do not modify files.
```

### Prerequisites

- **GitLab discussions:** Python 3 and `glab`, authenticated to the relevant GitLab host, plus a local checkout of the merge request's source branch. Posting replies and resolving discussions require an explicit request.
- **Project delivery:** The project's build tools and Docker for container verification. Optional server deployment needs GitHub access and root SSH access for bootstrap; Actions uses a separate restricted deployment identity. Optional PyPI publishing needs access to the intended PyPI account or project.
- **Dockerfile review:** No required external tools for static review. Docker Buildx, the repository's linter, and image scanners can provide additional evidence when already available and authorized.

Each skill's linked instructions describe its workflow and validation in detail. When adding or changing a skill, keep its catalog entry and invocation example up to date.
