# AGENTS.md

This repository publishes reviewed template packs consumed by RAN Booster
Release Deployments. It is an independent product, not a WordPress plugin.

## Critical: nothing from a local machine goes public

Treat everything on GitHub as public: PR and issue titles and bodies, comments, reviews, commit
messages, branch names, release notes, source, and docs. Editing a post doesn't remove the old text.

- **Never include** a real path from your machine (`/Users/...`, `/home/<name>/...`, `C:\...`,
  `file://...`, a worktree, or a temporary folder), a computer or login name (GitHub usernames are
  fine), a local site's name or URL (plain `localhost` is fine), or a link that only opens on one
  machine (`t3-thread://...`). This includes pasted commands, test output, and screenshots.
- **Write instead** a path inside the repository, or `/path/to/ran-booster-release-bootstrap-templates` if it has to be absolute.
  To link to a file, use its full `https://github.com/...` address at a commit.
- **Check before you commit or post.** Search the exact text for your home folder, login name, and
  local site names, then run this on it:

  ```sh
  grep -nE '/Users/|/home/|file://|t3-thread:|Local( |%20)Sites|/private/tmp|/var/folders|[A-Za-z]:\\|\.local([^[:alnum:]_-]|$)'
  ```

  Don't go ahead until every match is gone or is a made-up example. Reviewers check the PR's title,
  body, comments, and commit messages as well as the diff.
- **If something is already public,** edit the post, or fix the file in a new commit. Never rewrite
  pushed history. Then tell the owner. Pass this rule on to every agent you brief.

## Safety boundary

- Pack manifests may declare only logical IDs, pack-internal source paths,
  placeholders, versions, byte sizes, and SHA-256 digests.
- Never add target repository paths, write operations, ownership modes,
  workflow permissions, workflow triggers, or mutation instructions to the
  manifest. The consumer owns those decisions.
- Do not add executable package dependencies. Template files may become CI or
  shell code in another repository, so every change requires fixture rendering
  and review of the exact generated output.
- Consumer API 3 is the sole forward contract under the approved .github#81 G0 migration. Historical API 1/API 2 packs
  remain immutable evidence and are not supported setup or update authority.
  A new placeholder, logical ID, profile, manifest field, workflow trigger,
  permission, or consumer capability requires a new consumer API and a
  compatible Release Deployments release.
- Published assets and historical releases are immutable. Never replace a pack
  asset for an existing tag.

## Required checks

Use the repository-declared Node 24.21.0 / pnpm 11.13.1 development toolchain
and run `pnpm check`. It validates the source contract and real-Git
exact-source archive decisions, renders plugin and theme fixtures, checks JSON and
shell syntax, builds the pack twice, compares the bytes, and verifies the
archive and member digests. Full checks are mandatory on every pull request,
including Release Please pull requests.

`pnpm check` also analyzes the shipped PHP archive inspector and maintained PHP
fixtures at Level 8 with PHP 7.4 semantics. The Node-owned runner verifies an
external, checksum-pinned PHPStan PHAR; it adds no package dependency or tool to
generated consumer workflows. See README for the offline tool-path option.

Release Please owns `CHANGELOG.md`; keep `/CHANGELOG.md` in `.prettierignore`.
Use Conventional Commits. Do not manually edit release tags or generated
changelog content.

## External AI agent prohibition

Do not invoke, delegate work to, tag, enable, or otherwise use Blacksmith [code]smith,
`@codesmith-bot`, Blacksmith Autofix, Blacksmith CI Tuning, Blacksmith Testbox agents,
or any other Blacksmith AI/agent feature.

Blacksmith may be used only as infrastructure for ordinary GitHub Actions runners where
the repository workflow explicitly specifies a Blacksmith runner.

Do not click or trigger "Enable autofix", do not ask [code]smith to investigate or repair
CI, and do not call Blacksmith agent/MCP/CLI/API features that perform AI inference.

If CI fails, inspect GitHub Actions logs directly and diagnose/fix the failure yourself.

This prohibition is a cost-control requirement and must not be overridden by convenience,
CI failure, review comments, or suggestions from GitHub/Blacksmith UI.
