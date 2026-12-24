# Work plan: Skills

## Increment 01: Adopt the shared workflow

Selected by the user for this bootstrap. One focused setup PR will contain the
submodule, root settings, and collection documentation. The user approved a
bootstrap-only setup-gate bypass and the proposed project settings.

- [x] 01.1 Pin the shared workflow as `.agent-workflow` and reference it explicitly
  from root instructions. Verify: submodule HEAD matches the staged gitlink and
  its configured URL points to `mongilyov/agents.md`.
- [x] 01.2 Configure repository settings and protect the local bot key-path file.
  Depends on 01.1. Verify: settings have no placeholders; path file is ignored
  and untracked, and the key remains outside this repository.
- [x] 01.3 Document the collection structure and contribution workflow.
  Depends on 01.1. Verify: local Markdown links resolve and `git diff --check` passes.
- [x] 01.4 Verify bot access and deliver the setup PR for review by `mongilyov`.
  Depends on 01.1–01.3. Verify: fetch succeeds, PR is ready, reviewer is requested,
  and available CI results are inspected (or access limitations are reported).

### Verification and delivery

Pinned the merged upstream workflow commit
`c31451e4729b316301125da652dd6e8894678c91` (previous bootstrap candidate:
`50366279dcd683d2a030cb31efbcec462da4727b`). Their file trees are identical;
the new pin records the accepted upstream merge, including project-local ignored
bot key-path support already configured here.

Bot authentication and required permissions are verified. Both repositories were
fetched through the trusted helper. Local Markdown links, submodule URL and pin,
ignored/untracked key-path handling, and whitespace checks pass.

The user explicitly authorized publishing only the existing initial README
commit as `master` to initialize the empty remote repository. All setup changes
are delivered on `codex/adopt-agent-workflow` for review against that base.

Delivery: [PR #1](https://github.com/mongilyov/skills/pull/1) is ready for review
against `master`; GitHub confirmed the review request for `mongilyov`. Local
checks pass. CI lookup was attempted twice but network/TLS timeouts prevented
retrieving results; no passing CI result is claimed.

## Increment 02: Publish the C programming skill

- [x] 02.1 Add the existing `c-programming` skill and link it from the README.
  Depends on 01.1–01.4. Verify the YAML frontmatter, local links, and whitespace.

## Increment 03: Publish the C++ programming skill

- [x] 03.1 Add a standalone `cpp-programming` skill structured like the C skill
  and link it from the README. Depends on 02.1 for the skill structure. Verify
  the YAML frontmatter, local links, workflow pin, and whitespace. Compile and
  exercise the standard-library examples.

## Increment 04: Publish the unit-testing skill

- [x] 04.1 Add a language-agnostic `unittest` skill and link it from the README.
  Verify the frontmatter, local links, workflow pin, and whitespace. Review the
  guidance and example for portability across test frameworks and languages.
