# AGENTS.md

Finecomb-specific maintenance rules supplement applicable parent rules. READMEs point here; `CLAUDE.md` is a symbolic link to this file.

## What this repository holds

- finecomb is an exhaustive code review and security audit checklist written in the open Agent Skills format. It is Markdown only: no scripts, binaries or executable content.
- `skills/finecomb/`: the skill. `SKILL.md` (English) and `SKILL.<language code>.md` (other languages, such as `SKILL.zh-CN.md`) hold the workflow, the index and the closing self-check; `references/` holds the details, in English only.
- `README.md` and `README.<language code>.md`: the overview in each language.
- `.claude-plugin/marketplace.json`: the Claude Code plugin marketplace manifest, also read by the skills CLI. Its plugin entry carries `category`, `tags` and `keywords` for search.
- `.claude-plugin/plugin.json`: the plugin manifest (name, display name, version, description, author, links, license, search `keywords`). It declares no components, because the marketplace entry is `strict: false` and lists the skill itself.
- `.codex-plugin/plugin.json`: the Codex and ChatGPT plugin manifest, with the listing fields in `interface` (category `Security`). `.agents/plugins/marketplace.json`: the Codex marketplace manifest, pointing at this repository.
- `LICENSE`: Apache-2.0.
- `SECURITY.md`: what finecomb is, the authorization scope and the disclaimer. It lists no contact address.
- Hit-test records and samples do **not** live on `main`. They live on the separate `validation` branch (see [Validation](#validation)), so installing the skill never downloads them.

## Versions and releases

- One version number, following semantic versioning, is kept the same in four places: `.claude-plugin/plugin.json`, `metadata.version` in `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`, and `metadata.version` in the frontmatter of `SKILL.md`.
- Releases use the published finecomb repository, not its enclosing workspace; reuse its established identity while valid. Authorization follows the parent rules.
- For an authorized release, raise all four versions in one commit on `main`, tag that commit `v<version>`, push the tag and publish its GitHub release with change notes. Never tag `validation`.

## Size and network

- Keep the skill compact, around a thousand Markdown files at most; the file count is not a coverage target. Sample storage has no fixed count limit, but samples never go into `skills/`; coverage follows [Content](#content).
- The skill must work offline. During an audit it uses the network only for read-only lookups of dependency versions and known vulnerabilities, plus fetching the target itself when the caller explicitly gives a repository URL, plus downloading a trusted tool the user has asked to install (see "Missing tools" in `references/tools.md`). It never fetches its own content, samples or validation data, and never installs the target project's dependencies.
- When authorized additions make a reference file too large to read in one go (about 50 KB), split that file into a directory with an `index.md` and one file per section, updating affected links. Minor wording or link fixes do not trigger restructuring of an already large file. `references/dimensions/`, `references/specialties/`, `references/history/`, `references/targets/` and `references/facets/` use this layout.

## Languages

- **Only two kinds of files are kept in several languages, each language in its own file:** the README (English in `README.md`, other languages in `README.<language code>.md`, such as `README.zh-CN.md`) and the skill's entry file (English in `skills/finecomb/SKILL.md`, other languages in `skills/finecomb/SKILL.<language code>.md`, such as `SKILL.zh-CN.md`). Today that is English and Chinese; more languages may come later. Do not merge languages into one file.
- **Everything else is English only,** with no copies in other languages. That includes everything under `skills/finecomb/references/`, this file, the validation records, `.claude-plugin/` and any file or directory added later. `SKILL.<language code>.md` links to the English references, and gives English names in brackets where it names a section or row.
- `SKILL.md` is the source; its translations match its steps, options, index entries, self-check items and link targets. READMEs match in sections and install commands. Synchronize only the passages and links affected by the authorized source change; include them together when committing is authorized. Reports use the user's language.
- Only `SKILL.md` carries the frontmatter; its `description` is in English and may add a short line in other languages so requests in those languages trigger the skill. For the same reason, the search `keywords` in `.claude-plugin/` and `.codex-plugin/` may include a few terms in other languages; everything else there stays English.
- Rows cited from other places use the exact first-column name of the target row, written as `[27](dimensions/27-security-and-trust-boundaries.md) ("Row name")`.
- **For an authorized language addition:** add a `README.<language code>.md` and a `skills/finecomb/SKILL.<language code>.md`, and add the new language to the language links at the top of every README and every `SKILL*.md`.

## Skill format

- Skills live at `skills/<name>/SKILL.md`, following the skills CLI discovery rules. The frontmatter has `name` (matching the directory name), `description`, `license` and `metadata`.
- `description` stays within 1024 characters. `SKILL.md` stays under 500 lines and its body under about 5,000 tokens, because agents load all of it on every activation; details go into `references/`.
- `SKILL.md` keeps a short index, one line per part. The full lists live, in groups, in the index file of each directory (`dimensions/index.md`, `specialties/index.md`, `facets/index.md`, `languages.md` and so on). A new dimension or specialty is added to the right group in its index file, and a new specialty also gets a row in the baseline's "mapping known attack mechanisms" table; neither goes into `SKILL.md`.
- The review options are defined in `references/scope.md` ("Review options"); the options table in every `SKILL*.md` is a summary of it and is kept in step with it.
- The skill is installed on its own, so every relative link and anchor must resolve inside `skills/finecomb/`. The skill does not link to the READMEs or the validation records.
- For an authorized skill rename, update its references in `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` and `.agents/plugins/marketplace.json`. When authorized coverage changes make listing metadata inaccurate, update the affected descriptions, `tags` or `keywords`; keep the keyword lists of the two `plugin.json` files synchronized. Editing a checkpoint does not itself require rewriting every listing.

## Content

- The root-cause facets (`references/facets/`) are the core. Coverage grows as general, domain-independent facets and checkpoints derived from real vulnerabilities, not as entries for a single CVE, product or algorithm.
- **Rely on the agent's own knowledge first.** A row briefly names an area and its general review question; the reviewing agent applies its platform, framework and protocol knowledge. For authorized coverage additions, use this brief form first; detailed checkpoints are reserved for root-cause classes agents are shown to miss. Such evidence identifies a possible coverage gap, not permission to expand the maintenance task.
- **Every part says what it applies to.** Agents read a file, section or row only when the target has its subject, so each part must make that subject clear: a file or section through its title or an "Applies to" line, a row through its checkpoint name. Do not write the rules for loading only what applies, and for loading it in bulk, in terms of particular languages, target types, tools or examples; they hold for every part of the skill.
- The "what counts as a problem" and "question to ask" columns state general criteria. Real incidents go into `references/history/` or the facets' "real cases" column.
- Keep the rule "when one check is restricted, skip only that check; never quit or silently downgrade the whole review" at the top of `SKILL.md`.
- All branches forbid exploit or proof-of-concept code, payloads, attack tools, exploitation steps and undisclosed details. Security examples and samples contain only patch/advisory-level root causes with sources. Keep authorization at the top of every `SKILL*.md`, every README's "Disclaimer and authorized use" and `SECURITY.md` consistent with `references/scope.md`.

## Contributions

Anyone may help maintain finecomb. A contribution is accepted only if it is one of these two kinds:

1. **Generalized coverage.** A new or sharper root-cause facet, checkpoint, target type, domain table or language table, or better wording or links, stated as a general question that holds across products, versions and languages. It may use a public weakness classification (for example CWE, CAPEC or the OWASP lists) as its basis.
2. **A missed sample that is fully public.** A real vulnerability whose root cause the current skill does not reach (partial or missed under the rules in [Validation](#validation)), with the general fix it points to when possible.

A sample must be public and fixed:

- **Public:** it has an identifier or advisory from a public source, for example a CVE, CNVD or CNNVD ID, a GitHub or GitLab security advisory, a vendor advisory or a credible public post-mortem.
- **Fixed:** a fix has been released, as a published patch, a fixed release or a merged fix in a public repository.
- **Not accepted:** issues or advisories that are still open, vulnerabilities with no released fix, undisclosed or embargoed reports, and anything learned under a non-disclosure agreement.
- **Record format:** a single sourced sentence; content limits follow [Content](#content).

When committing is authorized, skill changes belong on `main`; sample records and reproduction data belong on `validation`, in its README's format.

## Validation

- Coverage is checked by hit tests. For each vulnerability, take the real root cause from the patch, the official advisory or a credible post-mortem; judge it using only the facets' "question to ask" column and the other tables' "checkpoint", "how to check" and "what counts as a problem" columns, never the case columns.
- **Hit**: a row asks straight into the root cause. **Partial**: a row only points in the right direction. **Missed**: no row leads there.
- For an authorized repair, turn each in-scope partial or missed result into a general facet-level question or checkpoint. A fix counts only after retesting at least two other samples of the same class that were not used to make it.
- The skill must work with any agent that can read files, not only Claude. Use blind audits with other agents (mode B in the validation README) when the task evaluates that portability; routine maintenance does not require them.
- Records belong only on the published repository's orphan [`validation` branch](https://github.com/lian-yue/finecomb/tree/validation): `README.md` (method, formats, rerun and trace instructions), per-round records, `samples/*.jsonl` (reproduction data) and `runs/*.jsonl` (blind audits). Authorized record updates include every in-scope sample in English, its reproduction data and where gaps were fixed. Adding a held-out round also updates "How coverage is validated" totals in every README on `main`.
- Links from `main` to the records use the branch URL; links from the records to the skill use URLs of `main`, because the two branches never share a checkout.

## Checks before committing

Apply only the checks affected by the change. Result reuse and completion follow the parent rules; preparing a commit does not trigger another check cycle.

- For changed links, anchors, headings or cited rows, check the affected references and targets.
- For changed descriptions, skill entries or translations, check the applicable limits and consistency requirements in [Skill format](#skill-format) and [Languages](#languages).
- For changed manifests, check JSON validity and affected cross-manifest fields; the Claude marketplace entry must list `skills/finecomb`. Run `claude plugin validate .` when the CLI is available and the change affects Claude plugin packaging or registration.
