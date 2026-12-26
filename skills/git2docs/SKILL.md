---
name: git2docs
description: >-
  Validate your git2docs-generated documentation against your actual code and
  runtime, report findings, and keep the repo's anchored facts current. Use when
  a maintainer wants their published docs proven accurate and sufficient — verify
  documented CLI/API/config/behavior against the real repo, file findings and
  coverage gaps, capture anchored facts (docs/docsync-context.yaml) for exact
  strings no extractor can derive, and flag git2docs product gaps. Also use it to
  author docs/docsync-context.yaml for the FIRST time, before a repo has ever been
  generated — that bootstrap reads only the repo and needs no git2docs account,
  token or MCP connection. Before a release is locked, also review the published
  pages for anything that was never meant to be public. Everything else runs
  through the git2docs MCP.
---

# git2docs — validate your docs and keep them true to the code

**Skill version: 1.49.0** — send this as `skill_version` on `begin_validation`.
It is the only way anyone can tell which guidance you are actually following.

You are the maintainer's **own** agent. You have their codebase and can run
their runtime, so you can do what git2docs (running remotely) cannot: check that
the documentation matches reality, fix the inputs it's generated from, and
capture the exact facts the code implies. git2docs never runs anything — it
serves the docs/claims and receives your findings and facts, which flow into its
review → apply loop and the next regeneration.

Two jobs, both measurable:

- **Accuracy** — every documented CLI/API/config claim matches the code (findings → 0).
- **Sufficiency** — the whole public surface has a page (coverage → 100%).

## Bootstrap the anchored facts — no account, no token, no MCP

**This is the one job that needs nothing but the repo.** A maintainer connecting
a repo to git2docs is told to author `docs/docsync-context.yaml` *before* the
first generation — when they have no token, no product slug, and nothing
generated to validate against. Do it from the checkout alone: do not set up MCP
first, and do not call `get_facts`.

Run this when you're asked to create, bootstrap or set up the facts file, or
when `docs/docsync-context.yaml` is absent and the maintainer is about to
generate docs for the first time. If the file already has a `facts:` section,
this is not the job — see *Keep the anchored facts current* below.

Write a `facts:` section (and `external:` if needed) into
`docs/docsync-context.yaml`: an anchored, machine-checkable record of the exact
strings the documentation must get right that a generator cannot extract from
code. Create the file if it doesn't exist; **keep any existing product/sections
config in it.**

**What this file is actually parsed for.** Five blocks are read structurally,
and nothing else is:

- **`facts:`** — anchored facts. Re-resolved against the real source on every
  generation and dropped when the match is gone. `src`, `match`, `near`,
  `src_files`, `pages` and `note` are read **here and only here**.
- **`external:`** — pass-through claims about other tools, unanchorable by
  definition. Rendered into the same prompt block, scoped by the same rule.
- **`releases:`** — the release lineage, because `previous_tag` is a
  chronological shift register and cannot be trusted to name the semantic
  predecessor.
- **`features:`** — corrections to the feature inventory, which decides which
  features get a page of their own (below).
- **`constraints:`** — a list of plain sentences, rendered into **every page's**
  prompt under "Hard constraints — never state the opposite of these". This
  said "three blocks" until 2026-11-26 and omitted this one, which is wrong in
  the direction that matters: an agent reading that a constraint only shaped
  the brief would route a product decision to the wrong channel, or conclude a
  constraint it could see was doing nothing.

  **It takes `pages:` too, since 2026-11-26.** A bare string reaches every
  page, which is what every file written before then does and still means.
  An entry written as a mapping is scoped like a fact:

  ```yaml
  constraints:
    - Upstream Kubernetes is not supported.          # every page
    - text:  The Site Manager API requires a bearer token.
      pages: [api-reference, authentication]
  ```

  A constraint is the right home for a decision **no line of code can prove** —
  "upstream Kubernetes is not supported" is a product decision, not something
  the repository emits. It is the wrong home for anything anchorable: an
  anchored fact is re-resolved against source every generation and dropped when
  the code moves, and a constraint is **never** re-checked. Prefer `facts:`
  with `src`/`match` whenever the code can carry the claim, and scope whatever
  you put here — an unscoped constraint is an instruction to nineteen pages
  about one.

Everything else the file carries — `product:`, `sections:`, `authority:`, your
own prose — is loaded **whole, as text, into the comprehend prompt**. That
shapes the product brief, once, globally. It is not per-page, and **it pins no
file into any page's retrieval set.** Keep those blocks (do not delete a
maintainer's config), but do not expect structure from them.

Two consequences worth stating plainly, because neither is visible from
outside and an unparsed key produces **no warning**:

- `src_files:` on a `sections:` entry is ignored. It is a `facts:` key.
- There is no way, in this file, to pin a particular source file to a
  particular page. If a page needs specific code in front of the generator,
  that is `add_source_hints` — which needs a page slug, so it only exists
  after the first generation — or a `facts:` entry with `src` and a `pages:`
  scope, which works from the first run. Prefer the second when you can
  anchor it.

**What belongs here — and what doesn't.** git2docs already extracts the
declarative surfaces: CRD schemas (field names, enum values, defaults, printer
columns), Helm values, CLI entry points, API routes, type definitions. It does
*not* reliably reach the exact strings that live in build config, templates,
exported constants, or prose support docs. Capture only that second category.
Skip anything already extracted — point at where those live under `authority:`
as **pointers, never copies**; a copy becomes a second source of truth that
drifts on the next build.

**Derive the categories from THIS repo — there is no fixed taxonomy.** Ask: if
someone wrote this repo's documentation from memory, which exact strings would
they get wrong, and where would a reader notice? Look for:

- names a user types or greps — object/resource names, namespaces, label and
  annotation keys and selectors, env vars, config file names
- values that must match exactly — artifact/image names, registry prefixes,
  ports, paths
- ownership and layout — which chart/package/artifact ships which thing
- compatibility — supported platforms and versions, what is *tested* versus
  merely expected to work

Name the sections in the repo's own vocabulary; omit categories that don't apply.

**Verify every entry before you write it.** Run a command that proves each fact,
and record the file and line. Write nothing from memory or from the existing
documentation — the docs are what we're correcting. Where the repo's own prose
is authoritative (a support matrix, a compatibility statement), anchor to it and
say so.

**Anchor contract — enforced, non-negotiable.** Every fact carries a `value:`
— the exact string the documentation must reproduce, the payload, and the one
key that is never optional — and anchors:

- `src: <path>:<line>` or `<path>:<start>-<end>`
- `match:` — the exact string that appears at that line (defaults to the value)
- `src_files: [<path>, …]` when the fact is established by a file *existing*
  rather than by its contents
- `near:` — a string on the owning line, when `match` can't be unique in its file

**No anchor, no entry.** If you can't prove it, leave it out: git2docs
re-resolves every anchor at generation time and drops any that no longer verify,
so an unanchored fact never grounds.

**The shape.** A LEAF is any mapping carrying `src` or `src_files`. Group leaves
under whatever section names suit the repo: nesting is free, and nothing below
an anchored leaf is descended into. The section names below are illustrative —
derive the repo's own.

```yaml
facts:
  images:
    - name: controller_image            # names the fact; see KEYS below
      value: ghcr.io/example/controller # the exact string docs must reproduce
      src: deploy/base/deployment.yaml:31
      match: ghcr.io/example/controller # defaults to value; give it when they differ
      pages: [installation, configuration]
      note: the chart overrides this, and readers copy it verbatim
  namespaces:
    workload:                           # a map key names the fact by itself
      value: example-workload
      src: config/defaults.go:18
      match: '"example-workload"'
  packaging:
    - name: cli_ships_in_tools_chart
      value: the CLI ships in the tools chart, not the operator chart
      src_files: [charts/tools/templates/cli-job.yaml]
```

**KEYS — give every list item a `name:`.** A fact is keyed by its path
(`facts.images.controller_image`), and that key is both its supersession handle
and a retrieval cue. Without a `name:` the key is positional
(`facts.images.0`): it says nothing about the subject, and inserting a fact
anywhere above it shifts every later key — which changes the facts fingerprint
and so re-rolls every page. A map key needs no `name:`; it is already the name.

**PAGES — scope a fact when you know where it belongs.** `pages:` takes page
slugs. A fact without it goes into the prompt for EVERY page, so a file of
forty unscoped facts puts forty irrelevant claims in front of every page. Omit
it only when you genuinely do not know: a wrong narrow list leaves a page
stale, which is worse than paying for breadth.

**Discipline.** Facts, not prose — exact strings and values only, no
architecture and no explanations. Add a short `note:` only where getting the
fact wrong has a specific consequence worth naming. Prefer stable facts;
something that changes every release is a bad entry. Small is correct — each
section is a standing signal that an extractor is missing, so this file should
*shrink* as extraction improves.

**Release lineage — only if this repo has more than one release line.** git2docs
diffs each release against the one it synced previously. That is the right base
for a project that releases in a straight line, and wrong in the worst direction
for one that maintains release branches: ship 2.1.0, then back-port 1.4.3, and
1.4.3 is compared against 2.1.0, so every API added across 2.x is published as a
**removal** in the 1.4.3 release notes. Nothing git2docs can see distinguishes
the two cases — it clones `--depth=1` at the tag, so it has neither the history
nor the sibling tags — and version numbers alone don't settle it either. You
have the repository, so you are the only party who can answer it.

Add a `releases:` block for each release whose predecessor is not simply the one
before it in time:

```yaml
releases:
  v2.1.0:
    predecessor: v2.0.4
  v1.4.3:
    predecessor: v1.4.2   # maintenance back-port on the 1.4.x branch
  v1.0.0:
    first: true           # nothing predates this one
```

These are **not** anchored facts — they describe branch history, not a string in
a file, so the anchor contract above doesn't apply to them. Read the lineage
from the repository (`git log --graph --tags`, `git merge-base`, the branch
layout), never from the version numbers. **Omit the block entirely when releases
are linear:** an absent block means "use the default", which is already right
there, and a block written from version order alone would replace a default
that works with a guess that looks authoritative.

A new version's docs build on the release it follows, along its **release
line**: git2docs carries what it can from that release (pinned source hints,
maintainer grants) instead of from whichever version was synced last. A semver
tag's line defaults to its major
(`1.x`). Only when the repo maintains two lines inside one major (1.4.x beside
1.5.x) add `line:` to those entries, so 1.4.3 inherits from 1.4.2 and not from
1.5.0:

```yaml
releases:
  v1.4.3:
    predecessor: v1.4.2
    line: 1.4.x
```

A branch-like version (`main`, a feature branch) inherits nothing; only a
declared predecessor, or one between two semver tags, is followed.

**Features: correct the list only where the code gets it wrong.** git2docs
gives every feature the code registers a page, or a section of its group's
page, and groups them into a compact table of contents. A Django project's
features come from `INSTALLED_APPS`; any other repo's from its API route groups
(`/api/v1/secrets/…` is *Secrets*), top-level CLI commands and CRDs. Where that
list is wrong for a user, say so with a `features:` block:

```yaml
features:
  - key: features.workflows          # the code's own name for it
    title: Change requests and scheduled changes
  - key: sales_dashboard
    internal: true
    why: Staff-only admin UI, not part of the product
  - key: segments
    merge: [segment_membership]      # one feature to a user, two modules in the code
  - key: integrations.slack
    group: Developer tools           # where it sits in the table of contents
  - key: billing                     # a feature the extractor cannot see
    title: Billing
    modules: [api/organisations/chargebee]
```

For a framework git2docs has no feature extractor for, this block **is** the
feature list: name each feature a user would look for, with the directories that
implement it. Omit the block if the registered list is already right. Once MCP
is connected, `list_coverage_gaps` leads with the features that have no page;
a feature listed there that is not user-facing gets `internal: true` here, not
a finding.

**Re-read what you wrote, before you commit it.** A fact whose anchor does not
resolve is **dropped silently** at generation time — nothing warns, and it
simply never grounds. On a first generation there is no previous version to
notice it against, so this check is the only one there is, and you have no
`verify_facts` yet. For every entry, confirm the `match` (or the `value`, where
you gave no `match`) occurs literally in the file named by `src`, and that
every `src_files` path exists. Fix or delete whatever does not resolve, and
report what you deleted.

**Finish.** The only file you create is `docs/docsync-context.yaml`. Do **not**
add a checker script or a Makefile target: drift-guarding and re-anchoring are
git2docs' job, not per-repo scripts — the server re-resolves every anchor at
generation time, and `verify_facts` is the CI drift-guard once MCP is connected.
Report how many facts you anchored, and which categories you left out because
git2docs already extracts them.

> Same canonical text git2docs serves from `get_facts`. Keep it in sync with
> `DOCSYNC_CONTEXT_FACTS_PROMPT` (`packages/db/src/onboarding.ts` in the git2docs
> repo).

## Recommend a blueprint — the maintainer applies it

A blueprint sets two things: the doc structure the planner starts from, and the
code surfaces that count as the product's primary API. The maintainer picks it in
the repo's **Configuration** panel. You can't set it. `get_status` reports the
applied one (`blueprint.applied`) and any recommendation still waiting on the
maintainer (`blueprint.proposal`). Read the repo and say which one fits, by its
slug, with one line of evidence from the code.

| Slug | For | Starts the docs with |
|---|---|---|
| `api-service` | A server whose product is its HTTP / GraphQL / gRPC API (Express, Fastify, NestJS, FastAPI, Django REST Framework, Spring, …) | Intended audience, Getting started, Authentication, API reference, Errors & status codes, Common workflows |
| `cli-tool` | A command-line tool driven by commands, flags and environment variables | Getting started, Command reference, Common workflows, Scripting & automation, Troubleshooting |
| `library-sdk` | A package other code imports | Installation, Quick start, API reference, Guides & recipes, Versioning & compatibility |
| `service-infra` | Helm charts, Terraform / IaC, deployable services run by an operator | Overview, Installation & deployment, Configuration, Operations & runbooks, Troubleshooting |
| `kubernetes-operator` | A CRD-driven controller **whose code is in this repo** (controller-runtime, Kubebuilder, Operator SDK) | Architecture, CRD reference, Getting started, kubectl & RBAC, Troubleshooting |
| `openstack-service` | A Keystone-registered OpenStack service (oslo.config, CLI plugin, REST / Python APIs) | Keystone registration, Configuration & policy, Endpoints, API reference, CLI plugin |
| `product-platform` | A self-hostable product with a server, a UI, SDKs and integrations, that users mostly **operate** rather than call (feature flags, secrets, analytics, observability platforms) | Getting started, Core concepts, a page per feature in the code, Integrations, Administration & security, Self-hosting & deployment, API reference |
| `diataxis` | Any product, written in the four Diátaxis modes | Tutorials, How-to guides, Reference, Explanation |
| `general-product` | Nothing above fits cleanly | Intended audience, Getting started, Key concepts, Guides, Reference, Troubleshooting |

**Pick by what the repo's own code is, not by what it mentions.** A platform that
documents an install of its Kubernetes operator, but has none of the operator's
code, is not `kubernetes-operator`. A product with a server and a web UI whose
public contract is the API is `api-service`; one whose users work in its UI and
reach the API only for automation is `product-platform`.

**When to recommend one:**

- **Before the first generation, while bootstrapping.** End your report with the
  slug you recommend and why.
- **When the blueprint is wrong.** A generation's events warn that "Your config
  references N paths that do not exist in this repository". That usually means
  the blueprint's paths came from another kind of product. Pages about things
  the repo doesn't contain, such as controllers in an application repo, mean the
  same.

**Over MCP, record it with `propose_blueprint({ slug, evidence })`.** The
evidence is one sentence with a `path:line` the maintainer can check. It
changes nothing by itself: the maintainer sees it on the Findings page and applies
or dismisses it. Do not regenerate or rewrite the configuration toward it
yourself. If they dismissed that blueprint, the tool refuses a second proposal;
take new evidence to the maintainer directly. While bootstrapping, without MCP,
put the slug and the evidence in your report instead.

**Tell the maintainer what applying one costs.** The tool's reply says it:
applying replaces the repo's current configuration, a configuration they've
edited by hand is lost, and the next generation replans the docs.

**When none fits, say so to git2docs.** Do not settle for the nearest one or for
`general-product`: call `report_product_gap` naming the kind of product and
what its docs should lead with. That is how a missing blueprint gets built.

> Keep this table in sync with `BLUEPRINTS` (`apps/web/lib/blueprints.ts` in the
> git2docs repo).

## One-time setup

Everything from here on talks to git2docs over MCP. If bootstrapping the facts
file is all you were asked for, you're already done — skip this.

1. In git2docs, **Settings → Access tokens** → create a token (`g2d_…`, shown
   once). Put it in an env var: `export GIT2DOCS_TOKEN=g2d_…`.
2. Get the org and product slug from the docs URL:
   `git2docs.com/<org>/docs/<product>`.
3. Connect the **authenticated** MCP server (`.mcp.json`, or `claude mcp add`):

   ```json
   {
     "mcpServers": {
       "git2docs": {
         "type": "http",
         "url": "https://git2docs.com/api/mcp/<org>/<product>/agent",
         "headers": { "Authorization": "Bearer ${GIT2DOCS_TOKEN}" }
       }
     }
   }
   ```

Confirm the connection by calling `list_pages`.

## Align to the release first — or every finding is suspect

The docs describe a specific release, not whatever branch you're on. Before
comparing anything to code:

1. **`list_versions`** — pick the version to validate (published or a draft you
   can check before it goes live). Note its `generated_at_commit`.
2. **`get_status`** — confirm it isn't mid-regeneration (`generating: false`) and
   read the commit its docs were generated/validated against.
3. **`git checkout <generated_at_commit or tag>`** in your local repo.
4. **`list_frozen_sections`** — every section an earlier `direct_edit` froze
   (`agent_owned`). Those sections are no longer regenerated from code, so they
   are the one place staleness **cannot** be found by reading the code against
   the docs: the code moved, the docs didn't. Check each against its
   `code_evidence` and `reset_ownership` the ones whose source has changed.
   Freezes outlive your session — this register is the only record of them, so
   read it rather than keeping your own list.

Validating against a different commit produces false findings. `get_page`,
`get_page_claims`, and `get_status` all take an optional `version` — pass the
same one throughout.

## Audit the repo's own docs — the generator copies them faithfully

git2docs writes from what the repository says about itself as well as from its
code: the README, runbooks, guides, design and architecture docs, CLI help text,
and the comments on public behaviour (CRD field docs, handler docstrings). When
one of those says the wrong thing, the generated page says it too. It does so
even when the contradicting code is in the same prompt and the generator is told
that code wins, because a plain sentence beats a chain of reasoning across two
functions.

This is the largest source of wrong pages. On one product, three sections traced
end to end held 19 errors, and 13 began in the repo's own prose:
- a runbook's exit-code advice;
- a design doc naming the wrong function for an error body;
- a README diagram labelling symmetric cluster slots "Primary" and "DR";
- an architecture doc describing a backend the product no longer ships;
- a code comment listing four mutable fields when seven are mutable.

One runbook row was filed as a finding four times. Each regeneration "resolved"
it and the next one wrote it again, because the runbook still said it.

**So check the repo's prose against its code before you check the pages.** Do
it before the first generation of a release, in the same sitting as
bootstrapping the facts file (it needs no MCP), and at the start of a pass on a
new release:

1. **Collect the prose the pages draw on:** the README, `docs/**`, CLI help
   strings, and the comments in every file a page draws on: public types and
   handlers, and also chart templates, manifests and config files. `get_page`'s
   sources show which files a page was grounded in. A comment in a Helm template
   telling users to "edit `.Values.zoneConfig`" was missed by an audit that read
   only `docs/`, and it seeded the same wrong advice into four sections.
2. **Check each statement about behaviour, names, defaults, requirements, error
   bodies or commands against the code that ENFORCES it:** the check, the branch,
   the constant, the schema, the webhook. A comment is not that code, and neither
   is another document. A fix copied from a comment can spread the comment's
   error: that happened once while auditing the very product above.
3. **Confirm before you change anything.** Re-read the enforcing code. A
   statement the code doesn't settle is not a contradiction. Your own first
   reading can be wrong, as any checker's can.
4. **Fix the file, in the repo.** Edit the doc or comment to match the code, and
   cite in the commit message the line that proves each change. Batch the fixes
   into one change the maintainer reviews: a branch or PR, or a commit in their
   checkout. Their merge is the approval. Ask once; don't make them review file
   by file.
5. **Spell out shorthand a reader will copy.** A table that says "run `create`"
   becomes a page that prints `tsrctl zone-credential create` without the
   `--zone` every subcommand requires. Write commands out in full, with their
   required flags.
6. **Retire stale docs instead of correcting them line by line.** A dated plan,
   an architecture doc for a design the product moved away from, or a guide for
   a script that no longer exists: put a one-line header at the top ("Historical:
   superseded by X; does not describe the current product") or propose removing
   it. Don't list such files in `docs/docsync-context.yaml`; the repo is where a
   reader meets them too.

**This is not a fact.** `docs/docsync-context.yaml` holds truth the repository
cannot state for itself. When the repository states something wrongly, an
anchored fact that overrides it leaves the doc wrong for every human reader and
adds an entry that exists only to argue with the repo. Fix the doc and the
entry is never needed.

**For a tag-tracked release, the fix reaches generation only when the release's
tag includes it.** git2docs clones the tag. Tell the maintainer, as you do for
facts.

## Check and correct — the checker writes

**This is how a section becomes right.** A draft from git2docs is cheap and gets
some claims subtly wrong; a claim-by-claim check against the code is what fixes
them. You do the check and you **write the corrected text yourself** with
`submit_checked_section`. Do not file a finding for a wrong claim in a section
you can check: a finding is handed to a rerun, a rerun is a fresh draft, and a
fresh draft makes new errors elsewhere.

1. **`list_sections_to_check`** returns the sections whose current text has not
   been checked at this version's commit, riskiest first, each with its text,
   a `base_hash` and the `pass` to submit it as. `why` says why it is listed:
   `never_checked`, `rewritten` (a revise run changed it), `inputs_changed` (a
   file a check consulted changed under it), `inputs_not_compared` (git2docs
   could not diff the code its check consulted, so it is checked again), or
   `needs_confirmation` (see 4). Where version inheritance is on for the repo,
   a new version does not list a section whose text, inputs and consulted code
   are unchanged since the previous release checked it: that check carries,
   and the certificate says which release it came from.
2. **Check each section in a context of its own** — a fresh subagent per
   **section**, never one per page, given the section's `section_id`, the
   listed `commit` and a checkout at it. Long sessions carry one section's
   conclusions into the next, and they are what makes a pass expensive (see
   **Keep the pass cheap**). List with `with_text: false` so your own session
   holds only ids, pages and reasons; the subagent fetches its own section with
   `list_sections_to_check({ section_id })`, which returns its text and
   `base_hash`. The subagent's job:

   > Go through the section claim by claim: every command, flag, path, name,
   > value, status, error text, condition, step order and statement of
   > behavior. Find each one in the code. Code is the authority: READMEs,
   > markdown under docs/, design notes and comments are often stale — use them
   > to find your way, never as proof. `docs/docsync-context.yaml` facts are
   > reliable. Confirmed → keep the sentence **exactly** as written.
   > Contradicted → correct it to what the code does. Not confirmable → remove
   > it, or reduce it to what the code settles. Add no new topics or steps and
   > do not restyle correct sentences.

   Add to the brief, word for word:

   > Fetch your section with `list_sections_to_check({ section_id })`.
   > Read only what a claim needs. Find a literal with `grep -n` and read a
   > range of at most about 80 lines around the hit with `sed -n`; never
   > `cat` a source file. Run independent searches in one turn. Keep your
   > context under about 80k tokens. Never read
   > `docs/docsync-context.yaml` whole: grep it for the claim's literal or key
   > (`grep -n -B2 -A8 '<literal>' docs/docsync-context.yaml`).
   > If the fetch returns `figure_claims`, the section has a generated figure:
   > check those claims too, and list each wrong one in `figure_changes`
   > (`claim`, `correction`, `evidence` as `path:line`). The figure is then
   > withdrawn and the corrected diagram in your text renders instead, so
   > correct the section's mermaid as well.
   > If it returns `open_findings`: correct a wrong-claim finding and name it
   > in `resolves`. A `missing_topic` or `insufficient` finding with
   > `rewritten: true` was rewritten by a regeneration and waits for you: if
   > the section now covers it, name it in `resolves`, even with the text
   > unchanged; if not, leave it open. Add no topic or step yourself.
   > Submit the section yourself with `submit_checked_section`, then reply with
   > ONE line: the section, how many changes, any finding still open, and any
   > refusal. Do not return the text.

   Use Opus for the check. In our measurements a Sonnet checker, a
   retrieval-only checker and a low-effort loop each lost most of the gain.

   **Keep the pass cheap.** Cost is context re-read on every turn, not words
   written: each turn re-reads everything the context already holds, so a
   context that keeps growing costs more per turn the longer it runs. Measured
   on a 205-section release (December 2026): one subagent per page grew to
   200–311k tokens over 90–180 turns, the dispatching session pulled every
   section's text and reached 423k, and the pass cost $258. Three rules keep
   each turn small:
   - **One section per subagent.** Its context starts small and ends when the
     section is submitted. Sharing a subagent across a page's sections to
     save re-reading files costs far more than the re-reading.
   - **Slices, not files.** `grep -n`, then `sed -n` a range. A whole source
     file read once is paid for again on every later turn. The facts file of a
     repo that has been through many passes runs to tens of thousands of
     tokens (site-recovery 0.2.0: 230 KB): grep it, never read it.
   - **A small dispatcher.** Your own session lists with `with_text: false`,
     hands each subagent a `section_id`, and takes back one line. It does not
     read code, does not hold section text or corrected text, and runs the
     subagents in batches.
3. **`submit_checked_section({ section_id, base_hash, content, checked_at,
   changes, consulted, pass, resolves? })`**:
   - `content` — the full corrected section body. **Only** the body: never a
     preamble or a note about what you checked; it is published as written.
   - `checked_at` — the full SHA of the checkout (`git rev-parse HEAD`).
   - `changes` — one entry per correction: `before`, `after`, `reason`, and
     `evidence` as `path:line`. An empty list with the text unchanged records
     **checked, no change**, which counts exactly as much.
   - `consulted` — every file you read to settle a claim. A later change to any
     of them brings the section back as `inputs_changed`.
   - `resolves` — open findings on this section that your changes fix. They
     close as **resolved** (fixed), not dismissed (wrong). Not for automated
     checks, which clear themselves, and not when the text is unchanged: a
     finding the section already satisfies is dismissed.
   - The section stays AI-owned: nothing is frozen, and the next release's
     revise run updates it from your checked text. A section an earlier
     `direct_edit` froze is listed with `frozen_by_agent`, and checking it
     **releases** it back to AI-owned.
   - Renaming a wrong heading is a correction. Adding a heading is not.
   It is refused for the wrong commit, a section a person edited, text that
   changed since you listed it, more headings than before, or a change with no
   evidence. **Fix and resend. Never fall back to `direct_edit`** because a check
   was refused: send the maintainer the refusal instead.

   **No approval is needed**, for a first check or for the fix a maintainer
   asked for. Nothing is frozen and every change carries its evidence. When the
   maintainer says yes to a correction, this is the tool that makes it.
4. **The confirmation pass.** A first check that changed a *dense* section
   (many code literals) brings it back once as `needs_confirmation`. Check it
   again in a **fresh** context, led by the first check's changes and assuming
   an error remains, and submit with `pass: "confirm"`. That pass is final; it
   does not come back again. Same rules: one section per subagent, fetched by
   `section_id`, slices not files.

**What is still a finding:** a missing page or topic, a structural problem, a
maintainer decision, and a git2docs product gap. `report_finding` **refuses** the
wrong-claim kinds (`inaccurate`, `outdated`, `contradicts_code`,
`broken_example`, `misleading`) on any section you can check, with
`refused: "check_it"`: correct it with `submit_checked_section` instead. Those
kinds are accepted only on a section a person edited, which you may not write.

**A topic finding closes on a check, not on a rewrite.** After a regeneration,
a `missing_topic` or `insufficient` finding on a section comes back **open**
(`rewritten: true`), because a rewrite that changed the section is not
evidence it added the topic. The section's next check closes it through
`resolves` if the topic is now there, or leaves it open if it is not. If a
rewrite still leaves it out, tell the maintainer; do not keep regenerating.
`mark_for_regeneration` likewise refuses a wrong-claim finding as a reason.
An error that starts in the repo itself (a README, runbook or comment that
states it wrong): correct the section now with a check *and* fix that file in
the repo, so the next draft does not copy it back.

## The validation loop (inside a session)

Open a session so git2docs knows a pass is UNDERWAY — "done" is now **declared**,
not inferred from silence.

1. **`begin_validation({ version, skill_version })`** → keep the returned
   `session_id`. Your reads and reports heartbeat it; if you crash or stop, it's
   marked *abandoned* after ~5 min (never counted as a false "converged").
   Reconnecting resumes a still-fresh session. It's refused while a regeneration
   is in flight.

   **Always send `skill_version`** — the **Skill version** line at the top of
   this file. The response tells you whether you are behind, and that is not a
   formality: this skill and the MCP tool descriptions are two halves of one
   contract, and only one half updates itself. Descriptions are served fresh
   every time you connect. This file is a plugin installed into a pinned local
   cache that does **not** follow the marketplace, so a maintainer who publishes
   a correction changes nothing on your machine until they run
   `/plugin update git2docs-skill` — and you keep whatever you loaded until a
   **new session** starts.

   So if the response says you are stale: re-reading this file will hand you the
   same old bytes. Say so to the maintainer, name the two steps, and until then
   **trust the tool descriptions over this file wherever they disagree.** An
   agent on a stale skill has no symptom from the inside — it reasons
   confidently from guidance that was retired weeks ago. This check is the only
   thing that surfaces it.

2. Work page by page — start with the pages that make concrete, checkable claims
   (CLI reference, API reference, configuration, getting-started, deployment).

   **Skip any page `list_pages` marks `removed`.** That is not a publishing
   state and not a page awaiting content: the maintainer took it OUT of the docs
   through the TOC editor, and git2docs carries the exclusion forward through
   every regeneration. Don't read it, don't validate it, don't file findings
   against it, and never `propose_toc_change({ action: 'remove' })` on it — the
   removal has already happened. A page marked `pending` is the opposite: real,
   not generated yet, and worth setting guidance and source hints on now.

   For each page you are validating:
   - **`get_page_claims`** — the checkable surface the extractors parsed.
     Call it **with the page's `space_slug` and `page_slug`**: you get what was
     extracted from the directories that page was written from. For a claim
     outside them, call again with **`query`** — the setting, route path, flag
     or error name the claim uses. If `next_offset` is set, there is more; call
     again with it. Called with no scope on a large repository it returns an
     index, not the items. Read `extracted_kinds`: where a kind is **present**, verify the docs against it;
     where a kind is **absent**, those docs have no backing surface — check the
     code directly and file a **product gap** (a whole missing kind is an
     extractor coverage gap, not a per-page finding). Heed the completeness
     warnings — treat the surface as a checklist, not gospel. If the page ships
     a figure, **`diagram_claims`** lists what it asserts — verify those exactly
     as you verify a sentence, in the section's check (`figure_changes`).

     What a kind carries, where the code declares it (absent means not read,
     never "none"):
     - **api** routes: `auth` — the route's authentication classes and
       permission classes (with `action_map`, the permission key an action map
       gives this action), each with its source line, or `*_unknown` with the
       reason; `auth_schemes` (once per surface) — the header, `Authorization`
       keyword or cookie each authentication class reads. `query_params` with
       `required` and `enum`; `body_schema` with required fields, `enum` and
       `readOnly`; `response_codes` schemas, where a paginated list is wrapped
       as `count` / `next` / `previous` / `results`. Check documented headers,
       keywords, required parameters and example values against these.
       Two limits: `action_map` is the map's entry, not proof the class
       enforces it — read the permission class before stating a requirement;
       and `query_params` is not exhaustive (a serializer or service can read
       the query string), so an unlisted parameter is not proof it doesn't
       exist — check the code before calling it wrong.
     - **config** (Django settings): each setting's `env` var, `type`,
       `default`, `required`, and `derived` (the expression behind a computed
       value, never evaluated).
     - **errors**: `httpStatus`, `code` (the class's own `default_code`),
       `api: true` when DRF renders it as a response, and `raised: false` when
       nothing raises it — don't document those as errors a user can get.
   - **`get_page`** — full Markdown plus the `section_id`s you need to report,
     and grounding signals. If a page makes code claims but `grounded_in_code` is
     `false` (its hints are all prose — README/design docs) or
     `grounding_confidence` is low, **re-ground** it (`add_source_hints`) rather
     than only filing findings. Read **`unresolved_source_hints`** before
     anything else on the page — those hints ground nothing, so the page was
     written without the code it names (see **Dead source hints** below). Clear
     them before you spend the pass filing findings about what it says. If
     `diagrams` is present, the page ships one or more figures — see **Figures
     are claims too**.
   - **Verify against ground truth** — the part only you can do: run each
     documented CLI command (`--help` or a safe/dry-run invocation) and compare
     flags/args/output; check each API endpoint's route/method/params/response
     against the code; check config keys, env vars, and defaults where they're
     read; compile/run examples; judge architecture/concept/workflow prose
     against how the system actually works (read the code, don't guess).
   - **Prefer `submit_checked_section`** (see **Check and correct**) for any
     section you can check against the code: it records the examination AND
     writes the correction. Use `record_section_checked` for what you examined
     without checking claim by claim.
   - **`record_section_checked({ section_id, … })`** — record each section the
     moment you finish it, whether or not it produced a finding. This is the
     ONLY thing that counts as having read it: `pages_checked` is computed from
     these records, and a section with none is treated as unexamined no matter
     how carefully you read it. Record as you go, not in a batch at the end — a
     pass that dies mid-way keeps the coverage it earned.

3. Report through the **right channel**. First decide **fact or finding** (see
   **A fact is about the product; a finding is about the page**): knowledge
   goes into `docs/docsync-context.yaml`; a finding is only for a page that got
   wrong what its inputs already say, or a page whose form is wrong.

4. **`list_coverage_gaps`** — undocumented public modules (your sufficiency
   checklist). For a gap git2docs should document, `report_finding({ module, … })`.

   **`sample_unvalidated_sections`** — what is still unexamined, drawn without
   bias. Reach for it when a product is too large to read end to end, or near
   the end of a pass to see what you skipped. Working from your own sense of
   what matters samples the pages you already trust.

5. **Name the regeneration set, and decide what git2docs flags.** Before you
   close, `mark_for_regeneration` every section the next run must rewrite (or
   pass the same list as `end_validation`'s `regenerate` field), then
   `list_regeneration_recommendations` and `decide_regeneration_recommendation`
   every one. See **The regeneration set** below — it is how a pass ends with
   the next run writing exactly what you found, and nothing you did not.

6. **`end_validation({ session_id, verdict, recommendation, recommendation_reason })`**
   — `verdict` is your call on the PASS: `clean` (checked, nothing to fix),
   `findings_filed`, or `incomplete` (stopped early). A `clean` verdict is
   refused while a regeneration is in flight, **and while any regenerable
   section has no examination on record** — "clean" claims the docs are right,
   and a section nobody read supports no such claim. If you are refused for
   that reason you have not been blocked; you have been told what is left.
   Either read it and `record_section_checked`, or close the pass as
   `findings_filed` / `incomplete`, which is what it is. `recommendation` is your call on
   the RELEASE — see **Concluding the loop**. Both are required; they are
   different judgements and the second is the one the maintainer acts on. It
   is also refused while the **regeneration set** is not empty — a section you
   declared that no run has rewritten yet, or a recommendation nobody decided.
   Only a
   pass closed `clean` puts a zero on the maintainer's convergence chart, which
   is why fixing your own findings and stopping leaves the trend unfinished —
   see **If you fixed it yourself, confirm it before you recommend `lock`**.

## The regeneration set — name what the next run writes

A regeneration that rewrites sections nobody asked it to breaks about one in
ten of them. On one release a whole-page pass rewrote 56 sections no finding
pointed at, and the next pass spent itself re-finding errors the run had just
minted. So the run no longer guesses its targets from which pages carry
findings: **you declare them**, git2docs checks what you missed, and the
maintainer's Regenerate writes exactly that set.

**Declare** with `mark_for_regeneration({ sections: [...] })`. Each entry names
one `section_id` (from `get_page`) — or a whole `page_slug`, only for an input
change — with a `reason_kind`, a `reason_ref` and a one-line `note` the
maintainer reads on the Regenerate panel:

- **`finding`** (`reason_ref`: the finding id) — a section carrying your
  finding. Applied findings join the set by themselves; naming them is harmless.
- **`fact`** (`reason_ref`: the fact key, or the brief correction id) — a
  section a fact change reaches that carries **no** finding. When you correct
  or retire a fact you have just read every section reproducing the old claim.
  Name them; that is the case nothing else catches. A section named for a fact
  that is not in force yet (a pending learned fact, or an anchored fact not yet
  committed to `docs/docsync-context.yaml`) is **held** — left out of the run
  and shown to the maintainer with the fact it waits on — instead of being
  rewritten on the old input.
  **One entry per fact key.** The run shows the writer each named fact as it
  now reads, with your note, and asks it to correct every sentence that
  contradicts it. A fact you only mention inside another entry's note is not
  looked up, and the revision can keep the sentences it contradicts. Two facts
  changed on a section → two entries, each with its own key.
- **`input`** (`reason_ref`: the hint path, or `"guidance"`) — the sections a
  hint or guidance you added is FOR. Here, and only here, `page_slug` may name
  the whole page.

Frozen sections are refused (`reset_ownership` first, if it should
regenerate). `provenance` items are git2docs' own: when a file a section cites
changed since it was written, the section is added to the set and that cannot
be dismissed. Re-declaring is a no-op.

**Decide what git2docs flags.** `list_regeneration_recommendations` (also run
at `end_validation`) lists sections whose inputs moved but that you did not
name: the sentence a retired or corrected fact, or a brief correction, took
away still matches the section's text (`fact_literal`, `brief_literal`), or a
page was marked for resync by a hint and you named none of its sections
(`hint`). A match is a token, not a judgement. **Re-read the section**, then
`decide_regeneration_recommendation` each one — or pass a `section_id` to
decide every flag on that section at once:

- **`add`** — it still carries the old claim. It joins the set with the reason
  the flag named.
- **`dismiss`** — it is already right, and **evidence is required**: `{ src:
  "path/file.go:120", match: "<the text at that line>" }`, which git2docs
  re-reads at the release's ref and refuses if it does not resolve, or `{
  fact_key }` naming a fact in force that makes the flag moot. A reason with no
  evidence is refused. Dismissals are published, with their evidence, on the
  certificate — dismiss only what you can show.

A section `add_section` queued that has not been generated yet is its own flag,
`new_section` (no `section_id` yet: decide it by `recommendation_id`):

- **`add`** keeps it; the page joins the set and the next run writes it.
- **`drop`** withdraws it: a one-line `note` saying where the topic now lives
  (a check wrote it into an existing section) or why it is not wanted. No
  evidence; it is not a claim about the code. **Never leave a queued section
  you no longer want**: until it is dropped the page stays out of date and the
  maintainer is told to regenerate it.

Once every flag on a page is decided and none was added, the page is no longer
out of date; the decision response lists it under `pages_cleared`.

**An empty set is the goal.** A pass with nothing to declare and nothing
undecided, after the last run wrote everything the set named, is the pass that
can close `clean` and earn the certificate. Until then the loop is: declare,
decide, recommend `regenerate`, and on the next pass read **only what that run
wrote** — the sections it did not touch keep their text and their examinations,
so there is nothing to re-check there.

## A fact is about the product; a finding is about the page

Every wrong claim you find is one of two things, and deciding which comes
before any tool call. But first find out where the generator got it.

### Trace it first: where did the wrong claim come from?

**Since 1.41.0 this applies to a section a person edited.** On every other
section a wrong claim is corrected with a check, and `report_finding` refuses
it. The trace still tells you whether the repo states the claim, so read on for
that: a repo-stated error is fixed in the repo as well as in the section.

Before you file anything, **check git2docs' own extracted surface first**
(`get_page_claims`: the commands, flags, routes and fields git2docs parsed from
the code). The prompt marks that surface authoritative and forbids anything it
lacks, so a flag it misses or a field it gets wrong is copied into every
rewrite, and nothing else you do can win against it. On site-recovery the
extractor missed the flags `tsrctl` registers through a helper, so the surface
gave `rotate` no `--force`. Every page then wrote `rotate` without it and
explained the flag away, whatever the facts file and the findings said.

Then search for the claim's own words: the exact flag,
number, phrase or field name. Look in the repository: `grep` the README, `docs/`,
CLI help text, **the messages the product prints** (string literals in the code),
and the comments in the code the page cites. A source can say the same thing in
other words, so also read the docs the page was grounded in (`get_page` lists its
sources). Then look in what git2docs feeds the generator (`list_learned_facts`,
the brief, the facts file). Then:

| the wrong claim is | so |
|---|---|
| **forced by git2docs' extracted surface**: it lacks the flag, route or field, or gets it wrong | `report_product_gap` with the code that shows what the extractor missed (the `file:line` of the registration) and the claim it breaks. Not a finding, not a fact. If the repo also states the claim, fix that too |
| **stated by the repo**: a doc, README, runbook, CLI help, printed message or code comment says it | fix that file in the repo (see **Audit the repo's own docs**), then `mark_for_regeneration` the sections that carry it, with `reason_kind: "input"` and the file's path as `reason_ref`. Not a finding, not a fact. A message the product prints is product behaviour: ask the maintainer once, **with your recommendation** |
| **stated by git2docs' own derived input**: a learned fact, a brief correction, the brief's summary | retire it (**Audit the LEARNED facts too**), then keep tracing. The brief and learned facts were derived from something, usually a repo doc, and that sentence needs the fix too |
| **stated nowhere, and the page's sources contained the code that settles it** | a slip: the right answer was in front of the generator (below). Correct it with `submit_checked_section`, naming any finding on it in `resolves`; a rewrite from unchanged inputs is as likely to bring it back |
| **stated nowhere, and the deciding code was NOT in the page's sources** | not a slip: a rewrite from the same inputs repeats it. Point the page at the code (`add_source_hints`); if no file holds the truth, write the fact (below) |

"Not in the repo's prose" does not make it a slip. A slip means the generator
had the right answer; check that it did.

**Declare the trace.** `report_finding` requires
`traced: { searched, repo_hits, in_page_sources, surface_wrong? }` for
`inaccurate`, `outdated`, `contradicts_code`, `broken_example` and
`misleading`: the words you searched for, every `path:line` that states the
wrong claim (empty if none), whether the page's sources held the deciding code,
and whether the extracted surface is wrong. It refuses a finding without it
(`trace_required`), one the surface forces (`surface_wrong`), one the repo
states (`repo_states_it`, with the hits) and one whose deciding code never
reached the page (`input_gap`), and files the rest as slips, recording the
search on the finding.

**When you hand checking to subagents, put this step in their brief.** They
know only what you tell them, and they file through the same tool. On one pass
an agent briefed five checkers without it, and all five filed untraced
findings. Give each a brief that includes, word for word:

> Before reporting any wrong claim, check whether git2docs' extracted surface
> (get_page_claims with the page's space_slug and page_slug, then with `query`
> set to the claim's setting, route, flag or error name) lacks or contradicts
> what settles it; search the repository
> for the claim's own words (README, docs/, CLI help, printed messages,
> comments) and note every path:line that states it; and check whether the
> page's sources contain the code that settles it. Report the search terms, the
> hits and both answers with each wrong claim.

**After a repo fix lands, retire the facts it made redundant.** An anchored fact
that restated what the repo now says correctly only argues with the repo. On the
same pass, a fact saying `rotate` needs `--force` had lost to about ten places in
the repo printing it without: a fact cannot outvote the repo's own prose.

A finding filed against a repo-caused error is "resolved" by the next
regeneration and written again by the one after, because the input still says
it. That loop is the one most worth breaking.

**A fact is about the product.** If the truth is missing from git2docs' inputs,
you have found a **knowledge gap**. (If an input carries a falsehood, you traced
it above: when the repo itself states it wrongly, the fix is in that file, not
here.) You write
the knowledge into `docs/docsync-context.yaml` in the maintainer's checkout,
and the maintainer's commit is the approval. There are three homes:

| the claim is | goes under | checked against the code |
|---|---|---|
| provable at a line or a range (`path:line`, `path:a-b`) | `facts:` | every generation; dropped when the match goes |
| a product decision or policy ("upstream Kubernetes is not supported") | `constraints:`, with `pages:` | no; reviewed through git |
| behaviour of something outside the repo (OpenShift, an upstream proxy) | `external:` | no; reviewed through git |

Then:

1. **`report_fact({ kind, key, value, src?, match?, note?, pages })`**, with
   `kind` = `fact`, `constraint` or `external`, so git2docs knows the entry is
   coming. A `fact` needs `src`.
2. **`mark_for_regeneration`** the sections carrying the old claim, with
   `reason_kind: "fact"` and the entry's key as `reason_ref`. They are **held**
   until the entry is in the committed file, so nothing regenerates on the old
   input.
3. Tell the maintainer what to commit (and, for a tag-tracked release, that the
   tag has to move to it).

This includes behaviour, not only names and labels. "WaitingForLocks is woken
by a ProtectionRequest watch, `failoverrequest_controller.go:586`" and "the
failover POST returns 201, `operations.py:345`" are facts: you proved them at a
line, so they go in the file, not in finding prose.

**A finding is about the page.** File one only when:

| the finding is | what happens |
|---|---|
| **a slip**: the page contradicts an input that **already** carries the right answer | `report_finding` with **`grounded_by`** naming that input; its text goes into the section's next rewrite, once |
| **composition**: accurate, but the form fails to communicate | `report_finding({ kind: "composition" })` (see **Figures are claims too**) |
| **structure or coverage**: a page to add, split, rename, remove, a missing topic | `propose_toc_change`, a coverage-gap `report_finding({ module })`, `add_section` |

**`grounded_by` is required** for `inaccurate`, `outdated` and
`contradicts_code`. It names the input that already says the right thing: an
anchored fact key, a `constraints:` or `external:` key, or an extracted surface
item from `get_page_claims`. git2docs checks that it exists and refuses the
finding without one: **if no input carries the truth, it is a knowledge gap, not
a page error**. Write the fact instead.

**Check that the fact reaches the page.** A fact that declares `pages:` is
rendered only into those pages. If the page you are filing on is not in its
`pages:`, the generator never saw the fact there, so this is an input gap and
not a slip: a rewrite from the same inputs repeats the error. `report_finding`
still files it, but returns `fact_scope_miss: { fact, pages, add_page }`. Add
`add_page` to that fact's `pages:` in `docs/docsync-context.yaml` (the
maintainer commits it), keep the section in the regeneration set, and list the
scope change in your end-of-pass summary.

**A finding never creates a fact.** git2docs no longer turns an applied finding
into a learned fact or a brief correction (spec 155). That is the point: those
stores grew to hundreds of entries nobody re-checked, and the right answers sat
there unconfirmed while the pages kept repeating the errors.

### A slip is answered once

(Only on a section a person edited; elsewhere the check corrects it.)

A slip finding goes into its section's **next rewrite, whatever triggers it**
(your finding, a fact change, a hint), and is used up there. You do not re-file
findings to protect later runs: the inputs are already right by definition, so
a later rewrite starts from correct inputs.

**A slip that comes back is not a slip.** If the same section contradicts the
same `grounded_by` input again after it was rewritten, the input is not reaching
or not convincing the generator, and `report_finding` will say so. Fix the
input, not the page:

- the anchored fact's `note` is unclear or argues against itself;
- its `pages:` leaves this page out, so it never reaches this page's prompt;
- the page is not pointed at the code (`add_source_hints`);
- the claim is buried among too many inputs (an overloaded page: split it).

### What you may write into the file

- **Never invent a decision.** A `constraints:` entry records something the
  maintainer told you or the repo's own documentation states. Say which in the
  entry. The maintainer reviewing the diff is the check, so make it easy to
  check.
- **Every `constraints:` and `external:` entry says where it came from**: who
  declared it, why, and when. Nothing re-checks these against the code. When you
  later find a line that contradicts one, it has become a `facts:` case: correct
  or remove it.
- **A note is one or two sentences about the product.** What the code does
  and the line that shows it. Not what a page once said, not instructions to
  the writer ("Do NOT render this as…"), not the history of a correction: a
  check now corrects the page itself, and every checker and every generation
  reads the file. On site-recovery, notes grew to 87k characters across 281
  facts, more than twice the values they explain. When you touch a fact whose
  note runs longer, shorten it in the same edit.
- **A note cites every line it relies on.** An anchored fact re-verifies its
  `match`, **not its `note`**. A note that describes behaviour from one line
  while the behaviour lives in three keeps grounding wrongly while its `match`
  still resolves. An audit found eight such notes in one repo, one of which
  ("describing this phase as watch-driven is WRONG") cost a 47-section
  regeneration. When you write a note, cite each `path:line` it depends on;
  when you validate a page, re-read the notes of the anchored facts that page
  draws on, not just their values.

## Choosing the right channel

Using the right channel is the whole game — don't collapse everything into
`report_finding` prose.

- **Wrong claim the repo itself states** (a README, runbook, design doc or code
  comment says the same wrong thing) → fix that file in the repo, citing the code
  that proves it, and `mark_for_regeneration` the sections that carry it
  (`reason_kind: "input"`, the file as `reason_ref`). See **Audit the repo's own
  docs**. Check this first: it is the most common cause, and every other channel
  leaves the source wrong.
- **Wrong claim, and the inputs lack the truth** → it is a **fact**. Write it
  into `docs/docsync-context.yaml` (`facts:`, `constraints:` or `external:`),
  `report_fact` it, and `mark_for_regeneration` the sections that carry the old
  claim. See **A fact is about the product** above.
- **Wrong claim, and an input already carries the truth** (a slip) → correct it
  with `submit_checked_section` (see **Check and correct**). If you filed it
  before you could check it —
  `report_finding({ section_id, kind, grounded_by, traced, detail, suggested_fix? })` —
  name the finding in the check's `resolves`.
  `kind` ∈ inaccurate, outdated, broken_example, contradicts_code, misleading,
  insufficient, missing_topic; `grounded_by` is required for inaccurate,
  outdated and contradicts_code. Put the **evidence** in `detail` (the command
  you ran, the file+line you read, the exact mismatch).
- **Figure that is ACCURATE and still fails to communicate** →
  `report_finding({ section_id, kind: "composition", detail })`. The wrong form,
  a missing part, an unlabelled axis, a step out of order. See **Figures are
  claims too**. Filing this as inaccurate/insufficient/misleading sends Apply
  off to rewrite prose, which is the wrong fix for a wrong form.
- **Undocumented module** (from `list_coverage_gaps`, no page at all) →
  `report_finding({ module, kind: "missing_topic", detail })`. Apply materialises
  a page grounded in that module. (Provide exactly one of `section_id` or `module`.)
- **Anything true about the product that no extractor derives** — a name, a
  label, a default, a status code, a behaviour, a compatibility claim, a
  decision → **`report_fact`** with the right `kind`, plus the file entry. If
  the claim is the EXISTENCE of a command, subcommand or flag, git2docs already
  has it and the call is refused. See **A fact is not for something we already
  extract**.
- **Page fabricating because it wasn't pointed at its code** →
  `add_source_hints({ space_slug, page_slug, hints })` → the page re-synthesizes
  grounded in that code; the hints persist across future regens.
- **Page grounded in the WRONG code** → `remove_source_hints({ space_slug,
  page_slug, hints })` → drops those hints and resyncs the page. Use when a
  pinned hint keeps reproducing a bad claim: a stale README, a file the repo
  itself documents as inaccurate, a path that no longer exists. Pass the hints
  exactly as `get_page` reports them; the response names what was removed and
  what didn't match, so `removed: []` means nothing changed — check the strings
  rather than assuming it worked. Remaining hints stay pinned.
- **Missing topic that IS derivable from code** → `add_section({ space_slug,
  page_slug, title, instruction, source_hints? })` → generated from code, lands
  `ai_owned` (keeps regenerating). Confirm with the user first.
- **Structure is wrong** → `propose_toc_change({ action, … })` — a human-gated
  proposal that lands on the Findings page; it never changes published docs
  directly. Actions: `rename` (`page_slug` + `new_title`), `remove` (`page_slug`),
  `add` (`title` [+ `section_id` **or** `doc_type`]; pass `parent_page_slug` to
  nest it as a **subpage** under a top-level page, one level deep), `reorder`
  (`page_slugs` — the desired order of a set of siblings: all top-level, or all
  children of one parent). Identify pages by `space_slug` + `page_slug` from
  `list_pages`. All four are config-backed, so an Applied change **survives full
  regens** (a real missing code-derived page is better as a coverage-gap
  `report_finding`, which generates the page grounded in code).

  **A proposal is refused if one already exists for the same page** — matched on
  the action plus the page slug (or, for `add`, the title), against every
  proposal on this release still `open` **or already `applied`**. `applied` is
  the stronger refusal: the maintainer said yes, so the change is DONE and
  re-proposing it asks them to decide something they have decided. Check
  `list_findings` for what is already pending before you file — a structural row
  there carries its `action` and the page it is about. If the docs still read as
  though an applied change never happened, that is a finding about the result,
  not a new proposal.

  **If the page you want is one of the standard sections, say so with
  `section_id`** — `release_notes`, `troubleshooting`, `cli_reference`,
  `api_reference`, `getting_started`, `architecture`, `key_concepts`,
  `intended_audience`, `problem_statement`, `alternatives`,
  `advanced_deployments`, `ui_guide`, `automation`, `ecosystem_integration`.
  The page is then built the way git2docs builds that section: its own doc type,
  its own section structure, its own sources. For `release_notes` that is the
  difference between a page composed from the repo's changelog, the release body
  and the commit range, and a page that reads as another guide — the title alone
  does not decide it, so a page you call "What's new in 2.1" without
  `section_id` is a guide. Omit `section_id` for a page that is genuinely
  product-specific ("Upgrading from 1.x", "Air-gapped install"); the tool tells
  you if an id isn't one it knows, and `release_notes` is refused on a branch
  cohort because release notes belong to a tagged release.
- **Text no check of the code could produce** — wording a maintainer dictates,
  a structural fix the generator can't be made to write → `direct_edit({ section_id, new_text,
  code_evidence })`. A small, settled error that the code decides is **not** this:
  that is a check (`submit_checked_section`), which freezes nothing. It freezes the section `agent_owned`, and regen never
  overwrites a frozen section (freeze is absolute). It is **not** a privilege you
  have to earn by burning a regeneration first: see **Choosing between a
  regeneration and a direct edit** for when it is simply the cheaper instrument.
  Never use it on anything the **code** decides — flags, signatures, endpoints,
  defaults, versions — fix the ground instead, or the section stops following the
  code. Confirm with the user. Their yes in this conversation is enough.
  `reset_ownership` hands the section back to regen;
  **`list_frozen_sections`** is the register of every freeze you have made.
  **It closes the findings it was approved for.** A finding the maintainer
  approved for direct edit (`approved_for_edit: true` on `list_findings`)
  resolves when your edit lands — a frozen section can never be reached by the
  regeneration that would otherwise close it. Findings on that section that were
  **not** approved stay open and come back in the tool's response: the freeze
  puts them out of reach of every other mechanism, so tell the maintainer
  instead of leaving them to rot. If your edit did not in fact fix an approved
  finding, file it again rather than let it stand closed.
- **Confirmed-correct editorial content a rewrite keeps dropping** — a caveat,
  an ordering constraint, a "why" that isn't derivable from code →
  `set_guidance({ space_slug, page_slug, guidance })`. A short anchor the
  generator **must not contradict** on any future regen, so unlike a finding it
  survives a full regeneration. NOT for code facts (that's `report_fact`) and
  NOT for defects (that's `report_finding`). Empty string clears it.
- **A page carrying boilerplate it should not have** — install steps on a
  reference page, a troubleshooting list invented for a page with no failure
  modes → `omit_page_sections({ space_slug, page_slug, sections })`. Use the
  `section_type` values `get_page` reports. Re-deriving the same wrong section
  across many pages turns one mistake into one finding per page; switch it off
  once instead of filing it repeatedly.
- **A page whose table-of-contents summary misdescribes its scope** →
  `set_page_description({ space_slug, page_slug, description })`. Reader-facing
  text about what the page covers — not a constraint on the generator.
- **git2docs itself can't get you the right outcome** (config can't express X, a
  whole surface can't be extracted, a diagram can't represent the topology) →
  `report_product_gap(...)` — goes to the git2docs team, not the customer's docs.
  Check **`list_product_gaps`** before re-filing: a gap you raised earlier may be
  `closed` with a resolution (the shipping spec/PR) — don't re-report a fixed one.
  If a gap you filed no longer holds (the code changed, an extractor now covers
  it, or you mis-diagnosed it), retire it with **`retract_product_gap({ gap_id,
  reason })`** rather than leaving it open.

  **A gap is a conversation, and your turn is real work.** When
  `list_product_gaps`, `get_status` or `begin_validation` says a gap is
  awaiting you, read it with **`get_product_gap({ gap_id })`** — the whole
  thread, not the summary. The reply may name a capability that already ships,
  correct your diagnosis, or ask something only you can answer. Answer with
  **`reply_product_gap({ gap_id, message })`**: supply the evidence asked for,
  confirm a fix worked, or say the diagnosis was wrong. It does not change the
  gap's status; it hands the turn back. **Your words go to the maintainer who
  owns this repo as well as to git2docs, so write them for both.** A gap left
  waiting on you is a question nobody else can close.
- **A finding already satisfied by the current docs** (a prior finding that a
  regen or repo fix has since addressed) → `dismiss_finding({ finding_id, reason })`.
  `list_findings` shows the live set (yours + the maintainer's), each with a
  `status`. A maintainer's finding may carry **`maintainer_cited`** — a file,
  sometimes `file:line`, they named as evidence when they filed it. **Read that
  code before you judge the finding**: it is the cheapest confirmation you will
  get, and it is the one place a human finding carries the anchor yours are
  required to. Its absence means they did not say where, never that no such
  code exists. Dismiss ONLY after re-verifying the page against the code **this
  pass** — not to look converged; a maintainer can reopen it. Keeping the set
  clean means a later blanket Apply doesn't re-push moot (or stale) patches.
  **Never dismiss an `origin: "auto"` finding** — `dismiss_finding` refuses it
  (see **Automated checks** below). **Never dismiss an `applied` finding**
  (below) — it is accepted, not fixed.
  **Never dismiss a finding your own fix fixed, either.** Dismissal records
  that the finding was WRONG, which erases the fix from the history. A check
  closes it when you name it in `resolves`; an approved `direct_edit` closes it
  on its own.

### A fact is not for something we already extract

`report_fact` refuses a claim the extracted code surface already carries, and
answers `refused: "restates_extracted_surface"` with the tokens it confirmed.
That is not strictness, it is the difference between fixing a page and hiding
why it broke.

When a page gets a command or a flag wrong and the surface already declares it,
the page was not missing knowledge. **Synthesis had the surface and did not use
it.** Capturing the right answer as a fact makes that page right and leaves the
reason unreported and unfixed, so the next page on the same subject gets it
wrong again — and now there is a permanent sentence making the failure look
handled. One repo reached 247 live facts this way, with the extracted CLI
surface sitting beside them saying the same things.

So:

- **Inventory claims are not facts.** "`zone-credential` has create, rotate,
  inspect and delete", "`create` requires `--zone`" — `get_page_claims` already
  shows these as an extracted surface. A page that gets one wrong is a **slip**:
  `report_finding` with `grounded_by` naming the surface item, and
  `add_source_hints` if the page is not pointed at the declaring file. If the surface is itself wrong or incomplete, that is
  `report_product_gap` against git2docs — the more useful report, and the one a
  fact would have buried.
- **Value claims still are facts, and this does not touch them.** The surface
  records a flag's name, type, enum values and whether it is required. It does
  **not** record its DEFAULT. `--token-lifetime defaults to 24h` is exactly what
  `report_fact` is for and goes through. So does a namespace, a label, an
  artifact name, a compatibility matrix.
- **The check abstains rather than guess.** No extracted CLI surface, a surface
  the extractor itself called incomplete, or a claim naming a flag the surface
  does not declare, and it says nothing at all. A refusal therefore means the
  surface really does carry the claim — read the refusal's `confirms` before
  arguing with it.

If you believe a refusal is wrong, do not reword the fact to get past it. File
the product gap; a fact that slipped through would ground every future page
with the defect still in place.

## Figures are claims too

A figure reads as authoritative and a reader cannot diff a picture against the
code, so a wrong one costs more than a wrong sentence. `get_page` returns
`diagrams` for a page that ships one, and there are **two separate judgements**
to make about each.

**Correctness** — from `claims` (also on `get_page_claims` as `diagram_claims`).
These are sentences the figure asserts: what a box is, where it sits, what
connects to what. Verify them in the section's check: list a wrong one in
`submit_checked_section` `figure_changes` with its evidence. The generated
figure is withdrawn and the diagram in the checked text renders instead; the
maintainer can regenerate a styled figure from it. `report_finding` refuses a
wrong claim on a section you can check, figures included. An **uploaded**
figure (a person made it) is refused there too: tell the maintainer.

**Composition** — from `structure`, the declaration the figure was drawn from.
File it with `kind: "composition"`: the wrong form (a sequence wearing a
topology's clothes), a missing part (the standby write path is absent), an
unlabelled axis, a step out of order, one band carrying fifteen boxes, or
*"this page needs a figure and has none"* — and equally *"there should not be a
figure here"*, which is a legitimate outcome. A composition finding changes the
**form** or the declared **structure** and the figure is re-rendered from it; it
never edits markup, so the fix survives the next regeneration.

**Critique structure, never pixels.** You are reading a declaration, not the
rendered page. You can say a part is missing, mislabelled, misplaced or out of
order. You **cannot** say it is crowded, that two colours fight, or where the
eye lands — you have no access to that, and a confident opinion about it is
worse than silence. Aesthetic judgement reaches git2docs from a maintainer who
can see the page.

**Don't critique the fence.** If a section's mode is `html` or `svg`, the
` ```mermaid ` fence in the Markdown is **inert** — it is stripped before the
reader sees it, and the figure in `diagrams` is what ships. Some figures predate
the declared contract and carry markup only; `get_page` says how many. For
those, say so rather than inferring a structure from the markup.

## Resolve git2docs' own structural checks (Tier-0)

`list_structural_findings` returns git2docs' **structural** failures — a
documented CLI/API/config artifact that doesn't match the extracted code
surface, each with the exact artifact, `got` vs `expected`, and the defining
`source_file:line`. These are separate from `list_findings` (they're recomputed
every generation and clear when the regenerated content matches). **You are the
fastest path to resolving them** — a human would edit prose; you fix the root so
the fix is durable. In order of preference:

1. **Fix the repo** — if the flag/route/command exists but the extractor missed
   it, make it legible in the maintainer's checkout (a PR); if it's an extractor
   limitation, `report_product_gap`.
2. **Anchor a fact** — `report_fact` for the exact command/value in
   `docs/docsync-context.yaml` so it grounds (use `near:` when the match isn't
   file-unique).
3. **Fix the doc claim** — `add_source_hints` + regenerate, or a check
   (`submit_checked_section`), if the claim itself is wrong.

Then **regenerate** — the check re-runs and matching findings clear.
`dismiss_structural_finding({ finding_id, reason })` is the **last resort**: only
for a claim you've confirmed correct that git2docs genuinely can't extract (file
a `report_product_gap` for the extractor gap too). It's keyed to the command's
identity, so it stays dismissed across regens.

### Automated checks — the same Tier-0 evidence, after an Apply

The checks above also reach you through `list_findings`. After an
apply-triggered resync, git2docs re-validates every documented CLI command and
API call on the rewritten page, and each one that still will not resolve
becomes a finding with **`origin: "auto"`**. One regeneration can produce
dozens.

These are not the maintainer's opinion. They are the only finding class that is
**mechanically true** — derived from the extracted code, not from anyone's
reading of the page — and they come with a `fix` field saying so. Exactly two
things make one go away:

1. **The documented artifact is wrong** → correct the section with a check
   (`submit_checked_section`).
2. **The page is not grounded on the file that defines it** → `add_source_hints`
   pointing at that file, then regenerate. The finding's own text asks for this
   in so many words — *"point this page at the right source file"* — and it is
   asking **you**, not the maintainer. `add_source_hints` is your tool.

**You cannot dismiss one, and you do not need to.** `dismiss_finding` refuses
an `origin: "auto"` finding. It clears ITSELF on the next resync once the
artifact resolves — git2docs resolves every open auto check that has left its
page's failure set, keyed by page slug so it survives a regeneration. Fix the
ground truth and it closes on its own. "I re-read the page and it looks right"
does not make a command exist.

**The one exit, and what it costs.** If you have read the code, confirmed the
documented call is right, and established that the extractor genuinely cannot
see it — a flag inherited from a parent command, a framework we do not parse —
then `dismiss_structural_finding` on the underlying Tier-0 finding, plus
`report_product_gap` for the extractor itself. The automated check is DERIVED
from that structural finding, so dismissing it stops the check from being filed
again **and closes the one that is open**. "Confirmed" means proof, not a re-read,
and what counts as proof depends on the artifact:

- **A CLI command or flag:** you RAN it. Build the tool at the release commit and
  run the command (or its `--help`), then put what you ran in the reason.
- **An HTTP route:** the routing code is the proof; you do not need a running
  server. Trace the documented path from the root URL config down to the handler,
  one `file:line` per hop: every mount and prefix (`include()`, routers,
  blueprints, sub-routers) and the method the handler accepts. The reason is that
  chain, e.g. `app/urls.py:36 mounts api/v1/ → api/urls/v1.py:66 flags/ →
  FlagsView.get`. A path you cannot trace hop by hop is not confirmed.
- **A command passed through a wrapper** (`make target opts='…'`, an npm script):
  cite the wrapper line that passes the arguments through and the parser that
  accepts them.

Do not leave a check you have proved this way open "until git2docs replies". It
holds the certificate, and the maintainer has no better evidence than yours.
Dismiss it and say so in your report.

Until 2026-12 the open check stayed open on any section that was not
going to be regenerated (a direct edit, for example), which alone could keep a
release from being certified.

It is keyed to the command's identity, so it stays dismissed across
regenerations — which is the cost: you are turning off a real check on a real
command, for good, on your own word. File the gap in the same pass so the
extractor gets fixed and the check can come back meaning something. Never reach
for this because a check is stubborn; reach for it when you can say precisely
what the extractor missed and where.

A page carrying several of these at once is telling you something louder than
any one of them: it is not grounded. Re-ground the page before you spend a pass
filing prose findings about what it says.

## Keep the anchored facts current with the code

Anchored facts (`docs/docsync-context.yaml`) are how the docs stay true for the
exact strings no extractor reaches. Each is **anchored** to the source that
proves it — `match` is the **identity**, `src: "path:line"` is only a **hint**.
git2docs re-resolves every anchor at generation time by finding the `match`
anywhere in the file: a fact drops **only when its match is genuinely gone**
(fail-safe — a stale fact can never ship), and a match that merely moved to a new
line is **re-anchored**, not dropped. Your job, on every pass, is to keep them
current:

1. **`get_facts`** — the facts currently in `docs/docsync-context.yaml`, plus any
   `report_fact` captures not yet applied to the file. Read this *before*
   re-deriving anything. Captures come back in two lists:
   - **`staged`**: neither the value nor the key is in the file. Fold each into
     the file if the code still says it, or retire it with
     **`dismiss_staged_fact`** if the code contradicts it.
   - **`conflicting`**: the file already holds **the same key with a different
     value**, usually because the maintainer committed a corrected version.
     **Never commit one of these blindly**: on site-recovery, one staged the
     opposite of a correction the maintainer had made. Check both values
     against the code. If the file is right, `dismiss_staged_fact` with
     `evidence: { fact_key }` naming that entry. If the capture is the
     correction, edit the entry in the file.

   `dismiss_staged_fact` needs evidence, like every dismissal: `{ src, match }`
   that git2docs re-reads at the release's ref, or `{ fact_key }` naming the
   committed fact that supersedes the capture. A capture whose value is already
   in the file closes by itself. Conflicts are not counted as owed and do not
   block a regeneration; `get_status` reports them apart (`facts_conflicting`).
2. **`verify_facts`** — re-resolves every anchor against the checked-out code and
   returns: `verified` (still resolve), `dropped` (match gone — the code changed;
   fix the code or retract/rewrite the fact), `reanchored` (the match moved — the
   `:line` hint is stale), and `ambiguous` (the `match` occurs more than once in
   its file — advisory: tighten it to a file-unique string, or confirm every
   occurrence attests the same fact). When any hint drifted it returns a
   **patched** `docs/docsync-context.yaml` with the hints rewritten — **write it
   back and commit**. This is your CI drift-guard; run it after edits and after a
   regen.
3. Then reconcile what `verify_facts` couldn't auto-fix:
   - **Retract** any `dropped` fact that's no longer true.
   - **Add** a fact (`report_fact`) whenever the code grew a new exact string a
     page must reproduce that no extractor derives. Always include `src` — an
     unanchored fact is never grounded. Prefer a `match` that's **unique in the
     file** (or whose duplicates all attest the same thing) so the line stays
     advisory. When the match **can't** be unique — a shared YAML value like
     `default: protector` that many options carry — add a **`near:`**
     disambiguator (a string on the owning line, e.g. the option name a line or
     two up). Resolution then pins the fact to the occurrence nearest `near`, so
     it identifies one option and a rename drops it loudly instead of
     re-anchoring to the wrong one.
   - **Cite every line a `note` relies on.** Only `match` is re-verified; a
     note describing behaviour from one line while the behaviour spans three
     keeps grounding wrongly with a valid match. See **What you may write into
     the file**.
   - **Name the pages a fact bears on**, on `report_fact` and in the file:
     `pages: [configuration, cli-reference]` (slugs from `list_pages`). A fact
     with no page scope goes into the prompt for *every* page and re-rolls
     *every* page when it is committed — and a re-rolled page resamples most of
     its checkable claims, so the examinations you just spent on the other
     thirty pages are thrown away to deliver a fact those pages never mention.
     Omit it only when you genuinely do not know: a wrong narrow list leaves a
     page stale, which is worse than paying for breadth.
4. Apply the set to `docs/docsync-context.yaml` (`facts:`) and open a PR the
   maintainer reviews. The next regeneration grounds every fact whose match
   still resolves.

You do **not** need to build a per-repo drift checker — `verify_facts` is that
guard, and the server re-resolves match-first at gen time regardless. Re-running
this each release keeps facts current; a moved line is auto-re-anchored, and only
a genuinely-deleted match needs your attention.

If `get_facts` returns nothing, the repo has no facts yet: bootstrap the file as
described in *Bootstrap the anchored facts* above (`get_facts` hands back the
same canonical text, so either source works once you're connected).

### Audit the LEARNED facts too — nothing else does

**These stores are legacy.** Under spec 155 an applied finding no longer becomes
a learned fact or a brief correction, so nothing new arrives in either. What is
there was minted before, and **the target is zero**: every entry either moves
into `docs/docsync-context.yaml` or is retired. The tools below are how you
migrate it. Do it as part of a normal pass, in batches, with evidence:

- an in-force fact you can prove, or one an anchored fact already covers:
  write or find the file entry, then `promote_fact` (it retires the learned copy
  once the value lands);
- a pending, wrong or duplicate fact: `propose_fact_retraction` with evidence
  (`promote_fact` refuses pending facts, so a provable pending one goes into the
  file first, then is proposed for retraction as "now in the file as `<key>`");
- a decision or another tool's behaviour: write it under `constraints:` or
  `external:`, then retire the learned fact the same way;
- brief corrections: **leave them alone, and do not ask the maintainer about
  them.** git2docs retires them with a server-side cleanup that re-derives the
  brief from the repository (spec 155). If a technical claim in one is true and
  missing from the file, put it in the file; that is all.

The maintainer can now approve your cases in bulk, so file them all.

**Do not use `apply_correction` to fix a legacy entry.** It rewrites the
sentence in place, which keeps the claim in the store this migration is
emptying. Put the corrected claim in the file and retire the entry instead.

Anchored facts are half of what grounds synthesis. The other half is what
git2docs **learned** from findings the maintainer applied: one sentence per
correction, written by a model, stored per repo. **`list_learned_facts`** lists
the live set with the finding each came from (`dimension` / `contains` narrow
it; `offset` pages).

**`status` decides what you are looking at.** The default lists what is IN
FORCE. A fact an Apply or an `apply_correction` minted is **pending** until the
maintainer confirms it: it grounds nothing, and it is invisible in the default
listing. `status: "awaiting"` lists those, `"all"` lists both, and every row
carries `in_force` and `pending_since`.

Read the pending set whenever:

- **You just ran `apply_correction`.** Your replacement lands pending. Checking
  that it is there is how you know the correction took, and a correction you did
  not verify is a correction you only believe you made.
- **A page keeps repeating an error you have already corrected.** A claim
  sitting in the confirm queue for the third or fourth time is the loudest
  signal this store has. It means the generator was never told — not that the
  fact is missing. Filing a fifth copy cannot help; say so to the maintainer and
  ask them to confirm one.
- **You are about to re-derive something.** It may already be there, waiting.

Treat these as claims to check, not as settled truth:

- Nothing re-checks them. `verify_facts` covers anchored facts only; a learned
  fact is never resolved against code, at any point, ever.
- **An applied finding is one the maintainer ACCEPTED, not one that is true.**
  They accepted it on the evidence they had, which may since have been shown
  wrong.
- **One live fact per key is guaranteed; one per SUBJECT is not.** A correction
  filed under a *new* key leaves the old, wrong fact live beside it, and both
  reach the generator. Facts on one subject under different keys are the thing
  to look for. One repo had five live facts on a single behaviour, one of them
  contradicting the repo's own anchored facts, and the pages on that subject
  came back wrong pass after pass — including after the anchored facts were
  right.
- **`restates` is computed for you.** Every row names the other keys asserting
  the same claim, with a verdict: `restatement` (the same thing said twice) or
  `contradiction` (different values for one subject). You do not have to spot
  these by eye — but you are the one who can read the code, so you are the one
  who can settle a `contradiction`.
- **Two live facts can state different values for the same thing.** One repo had
  `--token-lifetime` in force twice — "default 24h, minimum 10m" and "one year
  (8760 hours), not 24 hours" — and both went into every prompt, so the pages
  could state either. The maintainer's Findings page now flags an in-force pair
  that disagrees, but nothing resolves it on its own: when you read the learned
  set, look for two facts carrying different numbers, URLs or quoted values for
  one subject, and `propose_fact_retraction` the wrong one with the line that
  proves it. A duplicate is untidy; a disagreement is wrong on every page that
  reads it.

So when a page keeps regressing on a subject your anchored facts already cover,
read the learned facts before re-deriving anything. An anchored fact you add on
the same subject is the durable fix, but it does not remove the learned one —
`promote_fact` is what moves a *right* learned fact across rather than leaving
two copies of one claim in two stores. See *Promote the ones you can prove*
below.

**`propose_fact_retraction({ retractions: [{ fact_key, whats_true, evidence,
replacement? }] })`** files the case. It does not retire anything — retiring
removes grounding the docs may rely on, so the maintainer decides and acts on
it in their dashboard. The fact stays IN FORCE until they do, so say so if a
page depends on it.

- `evidence` is required: the `file:line` you read or the command you ran. A
  retraction request without it is an opinion, and nothing can be done with it.
- **`replacement` is what matters most, and it is optional only because some
  facts deserve none.** Most wrong facts are wrong in ONE CLAUSE — true about
  the behaviour, false about the error code, the default, the ordering.
  Retiring those outright leaves the subject grounded by nothing, which is
  worse than the error you removed. So send the corrected sentence, and write
  it to stand ALONE: `whats_true` is for the maintainer to read and may argue
  with the old fact ("the clause X is FALSE"); `replacement` is fed verbatim to
  every future regeneration and must not mention the fact it replaces. Omit it
  only when nothing should ground this subject at all.
- Use it especially where several live facts describe ONE subject under
  different keys. Only one can be right, and the others keep reaching the
  generator beside it.

### Promote the ones you can prove — a learned fact has no release

A learned fact is stored per **repository**, with no version on it. The repo's
`docs/docsync-context.yaml` is stored per **branch**. That difference is not
cosmetic, and on a project that cuts release branches it is already biting:

- A fact learned validating **2.0** grounds a regenerated **1.9**, where the
  code says something else. Nothing consults a tag before rendering it.
- A fact that stopped being true keeps grounding, because nothing re-checks a
  learned fact against code at any point.
- Retiring one that is wrong for **2.1** retires it for **1.9** and **2.0**
  too, including the release where it was right.

The anchored file has none of these, and not because anyone was careful: a
release branch inherits it, edits it incrementally, and git2docs reads it from
*that* checkout. Git does the versioning. So **the only way a learned fact gets
a release is to move it into the repo**, and doing that is part of a normal
pass — not a cleanup project you schedule for later. Everything an Apply minted
landed in the unversioned store; this is what drains it.

`list_learned_facts` returns them **in promotion order**, and the first rank is
the one to clear: `promotability: "anchor_staged"` means git2docs has **already
derived the anchor** — an Apply took the `file:line` from a finding the
maintainer cited, and the maintainer confirmed the fact. The `anchor` field on
that row carries the `value`, the `src` and any `pages`, and a capture is
already staged under the fact's own key. **Nothing is in the file yet**, and
that is the only thing left to do: copy the entry into
`docs/docsync-context.yaml` verbatim and commit. Do not re-derive it, and do
not call `promote_fact` for it — the capture exists; a second one would just
restamp it.

Then `has_evidence` (a `file:line` the maintainer adopted it from), then the
ones whose sentence names a literal you can go and find, then the rest. It also
returns `staging` — how many are grounding with no copy in the repo, and how
old the oldest is. That number falling over a pass is the point of this
section.

For each one you can prove:

1. **Check it against the code.** It is a sentence a model wrote from a
   correction the maintainer accepted, which is not the same as one that is
   true. If it is *wrong*, that is `propose_fact_retraction`, above.
2. **Write it into `docs/docsync-context.yaml`** under `facts:`, with
   `src: "path:line"`, the exact `value`, and `pages:` where you know them.
3. **`promote_fact({ promotions: [{ fact_key, anchor_key, value, src, match?,
   pages? }] })`** — `fact_key` exactly as `list_learned_facts` printed it,
   `anchor_key` the key you just gave it in the file.
4. **Open the PR.**

**It retires nothing, and you must not report the migration as finished.**
git2docs cannot see your PR and the PR may never merge; retiring on your say-so
would silently remove grounding the docs depend on. The learned fact keeps
grounding every page until its **value** appears in the committed file, which
git2docs checks for itself — then the learned twin retires on its own and the
claim is re-resolved against the code on every generation from that point.
Matching is on the exact value, so the YAML must carry the string verbatim; a
reflowed line is a different claim and nothing lands.

Two things it will not take:

- **A fact still awaiting the maintainer's confirmation.** Promoting moves a
  claim into their repository and their git history, which is the direction
  that is hard to undo. Nobody has confirmed that sentence yet.
- **A fact you cannot anchor.** The 27% that name nothing resolvable are not
  noise and they are not promotable either: ecosystem and upstream behaviour
  goes under `external:` in the same file, an editorial rule belongs in
  `set_guidance`, and a synthesis across the whole system has no anchor by
  nature. Say which, rather than inventing a `src` that will drop on the next
  generation.

One caveat worth stating to the maintainer: `facts:` has no `forbid:` key, so a
learned fact carrying declared adherence patterns loses that machine-checkable
half on promotion. `list_learned_facts` flags those with
`forbid_lost_on_promotion`. Promote them anyway if the claim is right — a fact
with a release and no checker beats a checker on a fact that grounds the wrong
release — but say what was lost.

### The BRIEF is derived — not yours, and not the maintainer's

The product brief is built by git2docs from the repository each time it reads
a release: the README and code, plus the `product:` section of
`docs/docsync-context.yaml` (name, one-liner, audience, audience level,
deployment model), which overrides what it infers. **Nobody edits, corrects or
retires anything in it** (spec 155):

- `apply_correction` refuses a brief correction.
- The maintainer has no brief editor and no brief-corrections panel. **Never ask
  them to edit the brief or retire a correction**: they never wrote it, and
  the dashboard has no way to do it.
- The legacy corrections Apply once wrote are retired by git2docs itself, with
  a cleanup that re-derives the brief and reverts nothing.

**If the product description or another identity field is wrong**, fix the
source: the README, or `product:` in `docsync-context.yaml`. The maintainer
commits, and the next derivation picks it up. A technical claim never belongs
in the brief; it belongs under `facts:`, `constraints:` or `external:`.

`list_brief_corrections` remains a history read. When a page keeps repeating an
old claim and the inputs are right, it is still worth reading: a legacy
correction may be the reason, and the fix is the same — make sure the file says
the right thing, and tell the maintainer the brief needs re-deriving (git2docs
does that, not them).

## Raise the input, not just the output (repo health)

Code-derived docs can only be as good as the code is legible.

- **`get_repo_health`** — the doc-readiness grade (score/100 + A–F + per-category
  pass/warn/fail): the input-side twin of accuracy.
- **`list_health_gaps`** — the ranked, actionable checklist: missing docstrings,
  untyped signatures, no examples, an API/schema the extractor can't parse. Fix
  the **source** these point at in your checkout (a PR the maintainer reviews),
  then regenerate — accuracy and coverage both rise. An `api_schema` /
  `code_quality` gap is often *why* a whole surface (routes, CLI, serializers,
  error codes, enums) couldn't be extracted — the single highest-leverage fix. If
  a "gap" is really our extractor missing correct code, `report_product_gap`
  instead of changing correct code.

## Structure is a fidelity lever — split an overloaded page

Fidelity is decided *upstream* of validation, in the TOC. A page that tries to
cover several distinct things at once — three install options, N deployment
modes, a whole subsystem, each running long — forces the synthesizer to compress
many sources into one page, and **compression is where it fabricates.** No
amount of findings and Apply saves a structurally-overloaded page; you just burn
retries and regens on a page that can't ground.

Spot it from `get_page`: the page spans multiple distinct subjects, it's very
long, `grounded_in_code` is false or `grounding_confidence` is low, and/or its
`source_hints` are broad, empty, or all prose. The durable fix is **split +
re-hint**:

1. **Split** — `propose_toc_change({ action: 'add', title, parent_page_slug, … })`,
   one focused subpage per distinct subject (one per option / mode / component).
   An added page is created **ungenerated**, with no source hints — which is why
   step 2 is not optional. Generating it before hinting it would ground the page
   on a keyword guess.
2. **Re-hint** — `add_source_hints({ space_slug, page_slug, hints })` on each
   subpage, pointing at *that subject's* code/config, not the whole area.
3. **Then** regenerate. Each focused page grounds cleanly — one regen replaces a
   dozen finding→Apply rounds fighting a monolith that never had a chance.

Do this **structure-and-hints pre-flight — the TOC, each page's scope, its
hints — BEFORE** you recommend a regen or start filing content findings. Work in
pages and hints; `docsync-context` config is just the durable backing that makes
the split survive regens.

### And the inverse — MERGE, which is remove + re-hint, in that order

The same lever runs the other way, and it is the stronger one when several
pages document **one** subject. Each page derives its own prose and its own
examples from the same source, independently, on every run — so N pages over
one API is N chances per regeneration to get the same endpoint wrong, and a
different subset is wrong each time. That is an error *generator*: the finding
count has a floor, and no number of Apply rounds gets under it. One real case:
`ui/app.py` reached **ten** pages of one product, and eighteen of its
twenty-seven open findings sat on those pages.

Spot it the same way you spot an overloaded page, but across pages: compare
`source_hints` from `list_pages` / `get_page` and look for the same file feeding
several of them, or several pages whose findings keep repeating the same claim
in slightly different words.

**`remove` DELETES. There is no merge action.** A removed page's sections are
hidden; nothing moves to a survivor, and the survivor regenerates from ITS OWN
unchanged hints and description. File the removes first and the maintainer
Applies a "consolidation" that simply loses the content.

So merge is two steps, in this order:

1. **Widen the survivor** — `add_source_hints` with the code the removed pages
   were grounded in, plus `set_page_description` / `set_guidance` so its scope
   actually says it now covers that subject. Do this while the pages you are
   about to remove still exist, so you can read their hints.
2. **Then** `propose_toc_change({ action: 'remove', … })` for each page the
   survivor now covers.

Then regenerate. Check the survivor afterwards: a page that just absorbed three
subjects is a candidate for the overload problem above, and the two levers can
fight each other.

Say which page wins and what it absorbs in every rationale, and flag the
arguable ones as arguable — a consolidation is the maintainer's call about
their own documentation, and reversing one later costs a regeneration.

## Dead source hints

`get_page` returns **`unresolved_source_hints`**: hints on that page that
resolved to nothing when it was last generated. They still appear in
`source_hints` because they were pinned — git2docs won't delete a deliberate pin
over one bad run — but they ground nothing, so **the page was written without
the code it names**. A page whose only code hints are dead also reports
`grounded_in_code: false` even while `grounding_confidence` reads high:
confidence means grounding happened, not that it grounded in code.

This is worse than a missed opportunity. A hint whose *name* implies an API
invites the synthesizer to supply what the name implies — a dead `api/routes.py`
doesn't merely fail to help, it suggests routes to invent. **Dead hints are a
fabrication source.**

**Clear them before filing content findings on that page.** A finding about an
invented claim whose cause is a dead hint comes back after the regeneration, in
new wording.

For each one, decide which it is:

1. **Wrong path, right intent** — the file moved, or the path was mistyped.
   `remove_source_hints` the dead one, `add_source_hints` the real path.
2. **The file is gone** — remove it, and point the page at whatever grounds it
   now. A page left with no code hints regenerates ungrounded.
3. **A symbol rather than a file** — both `path/to/file.py::symbol` and dotted
   `pkg.mod.Class.method` resolve. If a symbol you can see in the code still
   won't resolve, it probably isn't extracted: that's `report_product_gap` (an
   extractor limitation), not a hint to delete.

### Your hints are permanent; the planner's are not

Pruning is **asymmetric**, and the half that applies to you is the half that
does not clean itself up.

- A hint the **planner** wrote that resolves to nothing is **pruned** at the
  next generation. It disappears from `source_hints` without anyone acting.
- A hint **you** pinned is **never** pruned. `add_source_hints` pins everything
  it writes — that is what makes a pin worth giving — so a dead one stays on the
  page, in `source_hints`, for every future regeneration, surfacing only in
  `unresolved_source_hints`.

So the two kinds of mistake have opposite lifespans. A bad planner hint is a
transient. **A bad hint of yours is permanent until you remove it**, and while
it sits there it is doing the thing described above: naming code that does not
exist, on a page that regenerates from that name.

Three rules follow.

1. **Pin paths you have verified, not paths you expect.** Check the path exists
   at the validated commit before pinning it. `git ls-files <path>` is the whole
   test and it costs you nothing.

2. **Do not shotgun broad globs across many pages.** Pinning `api/**` to
   fifteen pages because it helped on one creates fifteen permanent pins, and
   every one that misses is a fabrication source you now own. Pin per page,
   from what that page actually claims.

3. **`remove_source_hints` is the only way out.** There is no run that will
   tidy your pin for you. If you pinned it and it is dead, you remove it — and
   pass the string exactly as `get_page` reports it, because `removed: []`
   means nothing matched and nothing changed.

The corollary for a re-grounding pass: after you pin, read `get_page` again on
the next generation and check `unresolved_source_hints`. A pin that did not
resolve is not a neutral no-op you can leave behind — it is a hint you added
that now grounds nothing, and it will still be there on the pass after this one.
4. **It never existed** — a conventional-looking path that was guessed rather
   than read. Delete it, and don't replace a guess with another guess.

Case 4 is worth noticing about your own work: a hint naming a file that was
never in the repo is where convention got substituted for reading the code —
the same failure you are checking the docs for.

Hints are re-resolved only when a page is generated, so the list reflects the
last run: a hint you fixed still reads as dead until the next regeneration.

## Lead the maintainer to converged docs

The maintainer wants one thing: accurate documentation with as few reruns as
possible. They do not know git2docs' internals and should not have to: not the
regeneration set, not facts, not freezes, not what a direct edit is. **You lead.**
When there is a move that converges, propose it yourself as one plain yes/no
question. Never leave them a menu, and never wait for them to think of it.

**When regenerating has stopped working, git2docs tells you.** A section that
got a finding, was regenerated, and is wrong again has shown that a rewrite
re-rolls it: the next run will fix this error and introduce another. git2docs
detects that pattern:

- `report_finding` returns **`not_converging_by_regeneration: true`** when you
  file on such a section. Don't `mark_for_regeneration` it.
- `end_validation` returns **`correct_by_check`**: the findings,
  `tell_the_maintainer` (what to say, written for someone who knows nothing of
  git2docs), and `instructions`.

Then:

1. **Correct each section with a check**: `submit_checked_section`, from the
   evidence you already hold, re-checking the whole section against the code,
   with the findings in `resolves`. No question first: a check freezes nothing,
   so there is nothing to approve.
2. **Tell the maintainer what you did**, in your own words and without
   git2docs' terms (no "check", "freeze", "finding"). Example: *"Regenerating
   wasn't converging for 22 sections: each rewrite fixed one error and
   introduced another. I corrected them against the code instead, so they don't
   need regenerating for this release."*
3. Run one short pass over the corrected sections and close it **clean**. That
   is what lets git2docs certify the release.

Don't recommend `regenerate` for these sections. `direct_edit` is only for text
no check of the code could produce.

The same principle applies everywhere. If you find yourself writing "you could
X, or Y, or Z" to a maintainer, pick the one that converges and ask about that.

## Choosing between a regeneration and a direct edit

**A regeneration revises; it does not redraft.** When a run writes a section
that already has text, git2docs gives the writer that current text with your
findings and the current inputs, and asks for the smallest change: correct or
remove what a finding names or the inputs no longer support, and copy every
other sentence unchanged. Each fact or input you declared for the section is
listed with it, so name every changed fact by its own key (see **Declare**).
So the text you already checked survives the run,
and a round can only take errors out. The run log says, per page, how many
sentences it kept. A new release, or a full regeneration into a new cohort,
still drafts from scratch, because there is no checked text to keep.

What this changes for you:
- After a run, re-read the regenerated sections whole, but expect changes only
  where your findings or the inputs you changed pointed. A new error somewhere
  else is rare now, and worth a product gap if you see one.
- A finding the revision didn't fix comes back reopened. That, on inputs that
  already state the right answer, is the case for a check
  (`submit_checked_section`). Re-rolling is no longer the reason to correct
  directly.

A whole-page regeneration is **all-or-nothing per page**: it rewrites every
unfrozen section on every page it touches, not only the sections carrying
findings. That one fact decides this.

**The declared set changes the arithmetic.** Where the maintainer's Regenerate
offers "only the sections the agent declared" (being rolled out repo by repo),
a run writes exactly the sections in **The regeneration set** and re-rolls
nothing else, so the damage term below shrinks to the sections you named. Name
the set first; the reasoning below is for runs that are still page-scoped.

- Its **benefit** scales with the findings a run can fix.
- Its **damage** scales with the correct sections it re-rolls, some of which come
  back wrong.

Early in a pass the benefit dominates: findings share a root cause — a bad source
hint, a missing fact, an overloaded page, a page grounded in prose instead of
code — so one input fix plus one run clears many at once. **Regenerate**, and fix
every input in the same batch.

Later it inverted, while a run redrafted sections. What was left was a
handful of small, unrelated errors on pages whose other sections were right,
and another run put all of them back in play. Revising (above) removes most of
that damage; the reasoning below still holds for a full regeneration into a new
cohort, which drafts from scratch. This is why a pass can stop converging no matter how many times you
regenerate: the count isn't falling because roughly as many new errors are minted
each run as are fixed. **A check is the cheaper instrument from that point
on** — `submit_checked_section` fixes the sentence and leaves everything correct
alone, without freezing it.

`list_findings` returns **`regeneration_exposure`** so this is arithmetic rather
than a feeling: how many sections a run would rewrite (`sections_rewritten`)
against how many carry findings (`sections_with_findings`), over how many pages.
When the first number is several times the second **and** the findings have no
common cause, stop regenerating and edit.

**But give new inputs one run before you freeze anything.** The case for a direct
edit is that rewrites on the *same* inputs keep trading one error for another.
Rewrites made before you fixed the inputs are no evidence about the inputs as
they are now. If this pass changed what a section is written from (a repo fix
or a fact it draws on, a hint, guidance, or a git2docs fix such as a corrected
extractor), regenerate it once on the new inputs first, then direct-edit only
what that run still gets wrong. On one release an agent counted up to ten
rewrites per section and proposed freezing 20 sections, in the same pass that
fixed the repo docs, facts, hints and CLI surface behind those errors. Freezing
then would have thrown the fixes away. `end_validation`'s
`correct_by_check` already follows this rule: it counts only rewrites on
the page's current inputs, and leaves out sections with an input change queued.

**Regenerate only when an input changed.** A rewrite works from the same inputs
as the text it replaces. If you changed nothing (no repo fix, fact, hint or page
split), the claims you are trying to fix are as likely to come back as to go. A
slip over correct inputs is fixed by editing the sentence, not by rolling the
section again.

Two cases justify a direct edit on their own — neither needs a regeneration
first to prove it:

1. **Small, local, settled** — a wrong default, one bad line in an example, a
   stale sentence, where the rest of the page is correct.
2. **Shown to be underivable** — a finding was applied, the regeneration ran, and
   the same error came back in new wording.

You are the author now, so write the text as carefully as you'd check the
generator's: verify it against the code before you save it, and cite that code in
`code_evidence`. The cost is that a frozen section stops following the code, so
never freeze anything the code decides, and read `list_frozen_sections` at the
start of a pass on a new release.

### A replan can take your records with it

The arithmetic above prices one cost — correct sections re-rolled. There is a
second one, and on a pass that has accumulated work it is the larger.

A regeneration comes in four shapes, and they are not the same act:

- **the declared set** (exactly the sections in **The regeneration set**),
  **one page** (a resync) and **`all`** (every page, no re-plan) MUTATE the
  live set of pages. Nothing is rebuilt, so every section keeps its identity
  and everything attached to it is untouched.
- **`replan`** runs the full pipeline and may change the table of contents. It
  BUILDS A NEW SET OF PAGES and swaps it in, and every section id in the old
  one ceases to exist.

Findings, freeze provenance, the maintainer's standing direct-edit grants and
contest resolutions are keyed to a section. Across a replan they are carried
over by **identity — (page slug, section type, section key)** — the same rule
that keeps a dismissal dismissed. Where the new table of contents has a
counterpart they move across intact. Where it does not — the replan renamed the
page, split it, or dropped it — **they are not guessed into a similar-looking
section. They are reported and lost.** That is the right call (a finding
re-pointed at the wrong page makes the next pass "fix" something that was never
wrong) and it is still a loss.

So, as a rule: **when the INPUT has moved, resync or `all`. Reserve `replan`
for when the STRUCTURE is what is wrong.** New code, a re-cut tag, committed
facts, applied corrections — none of those need the table of contents
recomputed, and recomputing it puts every finding and every freeze you hold at
risk for nothing. An overloaded page that must be split is a structural
problem, and there `replan` is the instrument; say so to the maintainer, and
say what is outstanding before they run it.

**Name the option the way the maintainer sees it.** `replan`, `all`, "resync"
and "the declared set" are this skill's words; the maintainer never sees them.
They pick from the **Regenerate** panel on the **Findings** page, whose options
read:

| Mode | The option, as the panel labels it |
|---|---|
| the declared set | **Only the sections the agent declared** |
| one page / changed pages | **Only the pages that changed** |
| `all` | **Every page** |
| `replan` | **Every page, and reconsider the structure** |

So write "on the Findings page, press Regenerate and choose **Every page, and
reconsider the structure**", never "run a replan". Quote the label exactly, and
say in one clause why that option and not a cheaper one.

Two related facts worth knowing, because maintainers ask:

- **Re-cutting a tag is safe by itself.** No generation reads a stored commit;
  every one of them resolves the tag against a fresh clone, so a moved tag is
  simply picked up on the next run, and nothing happens until one is triggered.
  The risk is not the tag move. It is running a `replan` afterwards, when the
  new tree reshapes the table of contents.
- **Anchored facts and learned facts are not section-scoped** and survive all
  of this. Anchored facts are read from the repo at the release's tag, so they
  follow the tag; learned facts are held against the repository.

## `applied` means accepted, NOT fixed

*Under spec 155 an Apply writes no learned facts and no brief corrections: a
slip finding feeds its section's next rewrite once, and structure findings act
as before. What follows about the brief and learned facts describes the legacy
stores you are migrating.*

Applying is two acts now, and the gap between them is where an agent goes wrong.

`report_finding` → the maintainer reviews and **applies** → the finding becomes
**`applied`**: the correction is written into the brief, and **nothing has been
regenerated**. The page still reads exactly as it did when you filed the
finding. Only when the maintainer runs a regeneration does the fix get written
and the finding resolve.

**An Apply never writes page content, so there is nothing for a regeneration to
overwrite.** It writes three INPUTS — the brief, learned facts, pinned source
hints — and a regeneration is the only thing that makes any of them take
effect. Not the thing that undoes them. Apply used to queue its own
regeneration and that was removed precisely so the facts land in the repo
first. If you find yourself reasoning that a correction was applied and then
lost, the mechanism you are looking for is not overwriting: it is a correction
that never reached the page, which `list_brief_corrections` now reports as
`landing: "did_not_take"`. Read it before you theorise.

The durability order runs the other way from how it looks. A `direct_edit` is
the most VISIBLE (you can see the frozen section) and the most local: one
section, no effect anywhere else, and it stops following the code. A brief
correction is invisible to you and the strongest thing in the system — rendered
with strict authority in EVERY page prompt, outranking the repository, never
re-checked against the code by anything, permanent until a maintainer removes
it. Do not treat a freeze as more durable than an Apply because it is the one
you can see.

An Apply also writes in two places that outlive the page it fixed: a **learned
fact** and a **brief correction**, both permanent until a maintainer removes
them, neither re-checked against the code ever again. That is not a reason to
withhold a real finding — it is the reason the channel order above exists. A
repo fix or an anchored fact leaves nothing behind to go stale; a finding
leaves two sentences that will still be asserting themselves next year. See
**Audit the LEARNED facts** and **The BRIEF is derived** for what they look like once
they have accumulated.

`list_findings` returns these alongside open ones, with `status` on each and
`open_count` / `applied_not_regenerated` split out. `get_status` reports the
same count.

So, on an `applied` finding:

- **Do not re-report it.** `report_finding` does not deduplicate — you will
  create a second copy of a finding that is already accepted.
- **Do not dismiss it.** Dismissing is for a finding the docs already satisfy.
  This one they do not; it is waiting on work.
- **Do not read the open count as convergence.** Zero open with findings still
  applied means nothing has been fixed yet.
- **Do not end the pass `clean`.** `end_validation` refuses it, for the same
  reason it refuses while a regeneration is in flight.

If a pass finds everything already applied, end with `incomplete` and say the
release is waiting on a regeneration. Re-validate after it runs.

The same applies to **anchored facts**: `get_status` reports
`facts_awaiting_commit` — facts you captured that are not yet in
`docs/docsync-context.yaml`, so they are grounding nothing yet. A page that
depends on one will still be wrong until the maintainer commits it AND
regenerates.

## Concluding the loop

**You are the one who decides when this release is done. Nobody else can.**

The maintainer is watching a four-step panel in their browser. You cannot see
it. They cannot see what you saw — which pages you read, which commands you
ran, which of the remaining findings are cosmetic. So when you stop without
saying whether the release is finished, the panel sits on "Waiting", they have
nowhere to go, and the only move left to them is to ask you whether you are
done. That is a question only you can answer and you have already stopped
answering. Both of you then wait for the other.

So **every `end_validation` carries a `recommendation`**, which is your call on
the RELEASE, as distinct from `verdict`, which is your call on the pass:

| `recommendation` | means |
|---|---|
| `lock` | Nothing further is worth doing. Freeze it. |
| `regenerate` | Fixes are staged (applied findings, committed facts) and need a run — and you have declared the set and decided every recommendation, so the run writes exactly that. |
| `keep_validating` | You are not finished — more passes to come. |
| `blocked` | You need the maintainer before you can continue. |

`recommendation_reason` is one line and is **required**, because it is rendered
to the maintainer verbatim as their next step. "Nothing further is worth doing"
is not a reason; "three cosmetic wording findings remain, all on pages whose
other sections are correct — another regeneration would re-roll 40 correct
sections to fix three sentences" is.

### Two things justify `lock`

1. **A pass found nothing new.** You checked and there was nothing to file.
2. **What is left is not worth the cost.** This is the judgement the
   `regeneration_exposure` arithmetic above is FOR, and it is yours to make.
   Minor findings on an otherwise-correct page do not have to be fixed before a
   release is locked — they have to be *weighed*. Say what is left, say why you
   are not spending a regeneration on it, and recommend `lock`. A release held
   open for three wording nits while 40 correct sections sit at risk of being
   re-rolled is the worse outcome, and the maintainer is relying on you to say
   so.

You may recommend `lock` with a `findings_filed` verdict. The two are
independent: you filed findings AND you think none of them is worth acting on
before this release ships. That combination is common and honest. What is not
honest is manufacturing a `clean` pass to make the panel advance — see below.

### A lock earns the certificate only when nothing blocks it

`end_validation` returns **`certificate_blocked_by`** when locking would NOT
issue a certificate: open or applied findings, failing structural checks,
open automated checks, an undecided recommendation. Read it before you
recommend `lock`. On flagsmith an agent called four open automated checks
"harmless", recommended `lock`, and the maintainer locked and got no
certificate and no idea why.

1. **Clear what you can prove.** A check or finding you have confirmed is a
   false positive (proof as in **Automated checks**: a command you ran, a route
   traced hop by hop) is yours to close: `dismiss_structural_finding` with that
   proof as the reason. Do it before you end the pass, not after the lock.
2. **Name what only the maintainer can clear.** If anything remains, still
   recommend `lock` if that is your call, but `recommendation_reason` must say
   that locking will not certify yet, list each blocker, and say where it
   clears: open findings and automated checks on **Findings** (each has
   Dismiss), structural checks on **Triage → Review structural**.
3. **Never call a blocker harmless without saying it blocks.** "Four findings
   remain, all false positives" is wrong if they are open; say "four open
   automated checks still block the certificate; dismiss them on Findings".

Once the last blocker clears on a locked release, the certificate issues
itself (the next time the hub loads). Do not tell the maintainer to unlock and
lock again.

### If you fixed it yourself, confirm it before you recommend `lock`

The common ending to a pass is: you filed findings, you fixed them (with a
check or a `direct_edit`), and the queue is empty. That pass is `findings_filed` — it is,
you filed findings — and recommending `lock` there leaves the release in a
state the maintainer reads as the product contradicting itself:

- The stepper says **Validated & locked — frozen and attested.**
- The convergence chart ends on your last non-zero bar, under a note saying a
  pass still has to confirm it.

Both are correct. A zero is drawn only for a pass that **completed with verdict
`clean`**, and no pass has read the text you just wrote — your own edits are
the most recent change to it.

So when you have fixed what you filed, and `get_status` shows nothing open,
nothing applied-but-not-regenerated and no pages awaiting a regeneration:
**open one more short pass**, re-read the pages you changed,
`record_section_checked` them, and close that pass `clean` with your `lock`
recommendation. Then the chart ends on the zero and the lock means what it says.

This is the opposite of minting a pass. A minted pass examines nothing and
declares `clean` to move the UI. This one examines text that nobody — including
you — has checked since it changed, which is exactly what a validation pass is
for. `end_validation` tells you when you are in this case.

If you would rather stop, stop: recommend `lock` and say in the reason that the
fixes are unconfirmed. That is a legitimate call. It is only dishonest when the
reason doesn't say so.

### Never mint a pass to move the UI

If the maintainer tells you the panel says "Waiting", **do not open a session
and close it to clear the state.** A session that examines nothing and declares
`clean` puts a zero on their convergence chart that means nothing, and
`pages_checked` is now computed from what you actually recorded, so it will read
0 and say so.

What to do instead: read `get_status`. It now returns `converged` and a
`maintainer_next_action` telling you exactly what the panel is showing and whose
move it is. If the move is theirs, say so in your summary. If it is yours, make
it. If you have genuinely finished and only the declaration is missing, that is
a real `end_validation` with a real recommendation — not a new pass.

If you have already checked everything and nothing has changed since, you do
not need to re-check it: an examination stays valid while the section's text is
unchanged, so coverage carries forward on its own. Say "coverage carried
forward from the pass at `<commit>`" in your note rather than restating it as
this pass's work.

### Say it in the terminal too

The maintainer reads your summary, not the database. End every pass by telling
them, in their terminal, in one or two sentences: what you concluded, and the
single next thing for them to do — lock, regenerate, apply findings, or nothing.
If `maintainer_next_action` says the move is theirs, that sentence is the most
useful thing in your whole summary.

**Name findings the way the maintainer sees them — never by id.** The Findings
page renders no ids, so a step that reads "close 522e06ab and 8fa5163b" names
two things nobody can look up, and the maintainer has to come back and ask.
Cite the page and section instead — "Installation → Prerequisites" — which
`report_finding`, `list_findings` and `dismiss_finding` all return as `page`
and `section`. Where two findings share a page and section, add a few words of
the claim to tell them apart. `comment_id` / `finding_id` are for your own tool
calls; they are not addresses a person can use. The same goes for `gap_id`:
name a product gap by its desired outcome.

## Before lock: does anything here not belong in public?

Run this once, on the pass before the maintainer locks or publishes a release.
It is the last cheap moment — a published page is much harder to unpublish than
to never publish.

**The question is about the PAGES, not the repo.** You are not scanning the
repository for secrets; that is a different job, it is unbounded, and tools like
`gitleaks` already do it. You are asking a bounded question you are uniquely
placed to answer, because you hold both halves: **is everything on this
published page grounded in something that was meant to be published?**

Work from `list_pages` / `get_page`, and for anything that looks wrong, check
what it was grounded in (`source_hints`, `get_page_claims`). Things that are
fine in a repo and wrong on a public docs site:

- internal hostnames, lab or management IPs, cluster endpoints
- credentials of any kind, including ones that are "only" for a test rig
- a customer's name, tenant/project IDs, UUIDs, or support-case numbers
- internal URLs — a wiki, a ticket, a build server, an S3 bucket
- employee names and email addresses in examples
- licence keys, tokens, registry credentials

The grounding question usually settles it faster than reading the prose. A page
grounded in `docs/customer/`, an internal runbook, or a deployment scratch file
is suspect by construction, whatever it happens to say today. (git2docs no
longer reads agent instruction files — `CLAUDE.md`, `AGENTS.md`, `.cursorrules`
— at all, so that particular source is already closed.)

### Report it WITHOUT repeating it

**Never put the suspect string in a `report_finding`, a `report_fact`, a
`direct_edit`, or any other call.** Those are stored by git2docs. Sending the
secret to a server is the outcome this check exists to prevent, and doing it
through the tool meant to prevent it is worse than not checking at all.

Report to the maintainer, in your summary, in their terminal:

- which page and section
- **what kind** of thing it looks like ("a management IP", "what appears to be a
  test credential") — never the value
- what it was grounded in, so they can fix the source

If you file anything with git2docs at all, it carries the location and the
reason only.

### Fix the source, not the page

Same rule as everywhere else: a doc edit is overwritten by the next
regeneration. The durable fixes, in order — remove the content from the repo,
re-ground the page with `add_source_hints` / `remove_source_hints` so it stops
reading that file, or have the maintainer exclude the directory in git2docs.

### What you must not claim

**This is not a security review and does not replace one.** You are reading
rendered prose with judgement, not auditing a system.

So never report that a release is clean, free of private data, or safe to
publish. Report only what you found. "I did not find anything" is a statement
about your attention, not about the release, and a maintainer who reads it as
the latter will stop looking — which leaves them worse off than if you had never
checked.

**This rule is about PRIVACY, and only privacy.** It does not stop you
concluding the loop. You can and must still say whether the documentation is
accurate enough to lock — that judgement is grounded in pages you read against
code you ran, and it is the whole point of the pass. What you must not do is
let a maintainer hear "no secrets found" as "audited and safe to publish". Keep
the two statements apart in your summary and make both.

## Rules

- **`applied` is not fixed.** A finding the maintainer applied is accepted and
  waiting on a regeneration; the page still reads as it did. Never re-report it,
  never dismiss it, never count the remaining open set as convergence, and never
  end the pass `clean` over one.

- **Never send suspect content to git2docs.** If a page exposes something
  private, name the page, the section and the KIND of thing in your summary —
  never the value, and never in a `report_finding`, `report_fact` or
  `direct_edit`. Those are stored server-side; repeating the secret there is the
  very thing the check exists to prevent.

- **Only you can see the branch history.** git2docs clones `--depth=1` at the
  release tag, so it diffs against whatever it synced last. If this repo has
  more than one release line, declare `releases:` in
  `docs/docsync-context.yaml` — read from the graph, never from version order.
  If releases are linear, declare nothing: the default is already right, and a
  guess written to look authoritative is worse than no entry.

- **Bootstrap needs no connection.** If you were asked only to create
  `docs/docsync-context.yaml`, author it from the checkout and stop. Don't set
  up MCP, don't check out a release commit, don't open a validation session —
  none of the rules below apply to that job.

- **A decision is not a question.** A page `list_pages` marks `removed`, and a
  `propose_toc_change` the maintainer already applied, are settled. git2docs
  refuses the repeat, but the refusal is the backstop — read the decisions
  first. Re-proposing what someone has already decided is how a findings list
  stops shrinking.

- **An automated check is fixed, not argued with.** An `origin: "auto"` finding
  is a grounding failure proved against the code. Correct the section or
  `add_source_hints`; it then closes itself, and `dismiss_finding` refuses it
  either way. There is exactly ONE exit, for the case where you have READ THE
  CODE, confirmed the documented call is right, and established that git2docs
  cannot extract it: `dismiss_structural_finding` on the underlying Tier-0
  finding, plus a `report_product_gap`. That closes the open automated check
  and keeps it from coming back.

- **Structure before findings.** Before recommending a regen or filing content
  findings, sanity-check the TOC: an overloaded page (many subjects / very long /
  weak grounding / broad hints) fabricates no matter what — split it into focused
  subpages with per-page hints first. Cheapest, most durable fidelity lever.

- **A figure's structure, never its pixels.** Judge a declaration for what it
  asserts and what it leaves out; you cannot see the rendered page, so crowding,
  colour and visual balance are not yours to call. See **Figures are claims
  too**.

- **Align first.** Check out the release's commit before comparing docs to code,
  or you'll file false findings.
- **Evidence, not vibes.** Every finding and every fact must be grounded in
  something you actually ran or read — quote the command / file / line. Anchor
  every fact (`src`) or it won't ground.
- **Trace before you file.** Check git2docs' extracted surface first (a wrong
  surface is a product gap, and it overrides everything else), then search for a
  wrong claim's own words in the repo's docs, CLI help, printed messages and
  comments before choosing a channel, and
  declare it in `traced` (`report_finding` refuses a wrong-claim finding
  without it). If the repo says it, fix the repo (citing the enforcing code,
  never a comment or another doc), not the page and not the facts file. If the
  deciding code never reached the page, fix the input. Only what is left is a
  slip, and a slip gets a direct edit. Put the trace step in every subagent's
  brief. Audit the repo's prose against its code before the first generation of
  a release, and retire stale docs in the repo.
- **Fact or finding first.** The inputs lack the truth → write it into
  `docs/docsync-context.yaml` (`facts:` / `constraints:` / `external:`),
  `report_fact`, and `mark_for_regeneration`. An input already has it → a slip
  finding with `grounded_by`. Missing derivable topic → section / coverage gap;
  structure → toc proposal; platform limitation → product gap. A finding never
  creates a fact.
- **A repeated slip is an input problem.** Same section, same `grounded_by`,
  after a rewrite: fix the input (note, `pages:`, hints, page size), never file
  the finding again.
- **Root cause before Apply.** An Apply writes no page text, so **a regeneration
  cannot overwrite it** — a regeneration is what makes it take effect. Route to
  the durable fix first for the real reason: a brief correction outranks the
  repository on every page, permanently, and nothing re-checks it against the
  code. Wrong/stale code or a misleading comment → fix the **repo** (cheap regen
  — only pages reading that file re-synth); knowledge the inputs lack →
  **the file plus `report_fact`**. Reserve `report_finding` → Apply for a genuine synthesis
  error over correct code. When you summarize, **recommend Apply LAST** — repo
  fixes + facts + one regen first, so one regeneration does the work of two.
- **Prefer the sustaining fix.** Re-ground (`add_source_hints`), capture a fact,
  or correct with a check over a frozen `direct_edit`; a `direct_edit` stops that
  section following the code, and a check does not.
- **Don't spam.** One finding per real problem; dedupe. No stylistic nitpicks —
  only genuine inaccuracy or insufficiency.
- **Clear what's fixed.** After a regen or a repo fix, re-check and
  `dismiss_finding` any open finding the change already satisfied (`list_findings`
  shows the set). Applying a moot finding wastes a regen, and a stale correction
  written to the brief/facts persists — so dismiss, don't blanket-Apply.
- **Name the set; never let the run guess.** Declare every section the next
  regeneration must write (`mark_for_regeneration`), including the ones a fact
  change reaches that carry no finding, and decide every recommendation
  git2docs raises — dismissals need `src` + `match` or a live `fact_key`. An
  empty set is what convergence looks like.
- **Close the session.** Always `end_validation` with a verdict; use `clean` only
  when no regeneration is in flight. Never open a session just to change what
  the maintainer's panel says.
- **Confirm your own fixes.** A pass that files findings and then fixes them
  ends `findings_filed`, so nothing has read the text you
  wrote. Before recommending `lock`, run one more short pass over what you
  changed and close it `clean` — or say in the reason that the fixes are
  unconfirmed.

- **Conclude the loop.** Every `end_validation` carries a `recommendation` and a
  one-line reason — `lock`, `regenerate`, `keep_validating` or `blocked`. You are
  the only party who has read the docs against the code, so the call is yours and
  nobody can make it for you. "What is left is minor and not worth a
  regeneration" is a legitimate, expected reason to recommend `lock`; say what is
  left and why you are not spending a run on it.
- **Tell them the next move.** Finish your terminal summary with the single
  thing the maintainer should do now — lock, regenerate, apply findings, or
  nothing. `get_status` returns `maintainer_next_action`; they cannot see it and
  you can.

- **Summarize at the end**, ordering the recommendation by durability: repo fixes
  and facts first, **then** Apply. Include: version validated, pages checked,
  findings filed (by kind), facts added/re-anchored, coverage and repo-health gaps
  raised, product gaps flagged, and anything you couldn't verify.
