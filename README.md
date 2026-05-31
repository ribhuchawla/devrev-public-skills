# DevRev Public Skills

A collection of open-source skills for building and operating **DevRev CX agents**. Each skill is a self-contained module with a `SKILL.md` describing when and how it applies, plus any supporting scripts, templates, or references.

These skills are designed to work with agent runtimes that follow the Claude Agent SDK skill model (including [DevRev Computer](https://devrev.ai)). They can also be used standalone as reference implementations.

> **Note.** This is a curated public subset of a larger private skill library. The skills in this index have been audited and validated as safe for public release. Skills containing customer data, internal schemas, or unreleased product information are kept private.

## Skills

| Skill | What it does |
|---|---|
| [**agent-builder**](https://github.com/ribhuchawla/devrev-skill-agent-builder) | Creates DevRev CX agents from analyzed ticket data or manual configuration. Final step in the CX agent building pipeline. Generates model-specific prompts with SOPs, guardrails, and skills. |
| [**agent-settings**](https://github.com/ribhuchawla/devrev-skill-agent-settings) | Update, configure, or change settings on a DevRev AI agent — streaming, citations, rename, system prompt, publishing drafts, and more. |
| [**make-page-interactive**](https://github.com/ribhuchawla/devrev-skill-make-page-interactive) | Convert a static HTML page into a self-contained interactive, editable page — appends an Annotate/View bar, click-to-comment, double-click-to-edit-text-inline, an @-mention composer, pins, a comments panel, and a "Send to Computer" popup (copy-able prompt + draggable/downloadable annotations JSON). Output is one dependency-free HTML file that opens in Computer or any browser. |
| [**pat-manager**](https://github.com/ribhuchawla/devrev-skill-pat-manager) | Securely store, retrieve, and manage DevRev Personal Access Tokens across multiple orgs. Encrypted vault storage with a secure web dashboard. Foundation for all DevRev-authenticated skills. |
| [**screen-reader**](https://github.com/ribhuchawla/devrev-skill-screen-reader) | Reads content visible on the user's screen using a 5-layer approach (browser JS, window metadata, app-specific readers, accessibility API, OCR). Gives an AI agent live situational awareness without requiring browser extensions or special permissions. |
| [**skill-evaluator**](https://github.com/ribhuchawla/devrev-skill-skill-evaluator) | Comprehensive validation framework for agent skills before publishing. Validates Python scripts, UI files, security, metadata, and runs synthetic tests with documentation-drift detection. |
| [**ui**](https://github.com/ribhuchawla/devrev-skill-ui) | Builds, creates, and renders production-quality UIs on demand — dashboards, forms, settings pages, interfaces. Design-system-aware, token-based, polished out of the box. |
| [**ui-publisher**](https://github.com/ribhuchawla/devrev-skill-ui-publisher) | Publishes HTML pages to DevRev with composable access control: personal (owner-only), internal (org-wide), or public (7-day signed URL). Supports per-user / per-group sharing, ACL updates on existing pages, and reverse-lookup of recent publishes. |

## Installing a skill

Each skill lives in its own repository. Clone the one you want into your agent's skills directory:

```bash
# Example — installing pat-manager
git clone https://github.com/ribhuchawla/devrev-skill-pat-manager.git ~/.claude/skills/pat-manager
```

For the Claude Agent SDK and most compatible runtimes, placing a skill folder with a valid `SKILL.md` inside your configured skills directory is sufficient — the runtime auto-discovers it.

For **DevRev Computer** specifically, follow your instance's skill-installation flow (typically point-and-click from a skill URL).

## Installing everything

To install all the skills in this index at once:

```bash
mkdir -p ~/.claude/skills && cd ~/.claude/skills
for s in agent-builder agent-settings pat-manager screen-reader skill-evaluator ui ui-publisher; do
  git clone "https://github.com/ribhuchawla/devrev-skill-${s}.git" "$s"
done
```

## Design philosophy

- **One skill, one purpose.** Each skill handles a single well-scoped capability. Composition happens at the agent-runtime level, not inside individual skills.
- **Progressive disclosure.** `SKILL.md` is the entry point with a short `description:` in frontmatter used for discovery. Heavier content (examples, SOPs, reference tables) lives in sibling files the agent reads only when needed.
- **Data, not code, for variant behavior.** Where skills need to handle many cases (many agent types, many target surfaces, many validation patterns), the cases live in JSON/YAML config files so they can be edited without touching the executable logic.
- **PAT-based auth, nothing hard-coded.** All DevRev API access uses Personal Access Tokens loaded from `pat-manager`'s encrypted vault, never hard-coded secrets.

## Contributing

These skills are read-only public mirrors maintained by [@ribhuchawla](https://github.com/ribhuchawla). If you find a bug or want to suggest an improvement, please file an issue on the relevant skill's repo — I'll incorporate fixes back into the private source repo and re-publish.

PRs may not be merged directly; substantive changes are reviewed offline and re-synced.

## License

Each skill repo specifies its own license. Unless otherwise noted, skills are MIT-licensed.

---

_Skill count: 7 · Last updated: May 2026_
