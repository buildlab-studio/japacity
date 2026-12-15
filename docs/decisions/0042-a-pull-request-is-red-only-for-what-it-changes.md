# 0042. A pull request is red only for what it changes

Status: Accepted

## Context

Most red runs of the check on pull requests came from something the pull request did not change:

- **The audit.** The quick tier ran `pnpm audit --prod --audit-level=high` over the whole lockfile (decision 0040). An advisory published against any dependency, even one only the teaser uses, failed every open pull request until a separate change updated the package.
- **Dependabot's updates.** Dependabot changes `package.json` and the lockfile only. Three things follow the dependencies: the Worker's generated types (`worker-configuration.d.ts`, checked by `pnpm check:types`), the open source notices (`NOTICES.md`, checked by the notices test), and the Wrangler version the deploy workflows named. An update of Wrangler, the Workers types or a client package failed until someone wrote them again by hand.
- **A slow runner.** The server's tests on Postgres sometimes passed Vitest's five-second limit on a busy runner.

## Decision

- **On a pull request, the check reviews only the dependencies it adds or changes,** with GitHub's dependency review action, and fails on a high or critical advisory in one the game ships. This replaces the audit in the quick tier of decision 0040.
- **The whole audit runs each night and by hand,** in its own workflow (`audit.yml`), on `main`. A new advisory fails it there. The fix is a pull request that updates or overrides the package; Dependabot's security updates open one when they can.
- **A workflow writes the generated files again on Dependabot's pull requests** (`dependabot-fixup.yml`): the Worker's types and the notices, committed to the branch when they changed. A push made with a workflow's own token starts no workflow, so it then starts the check on that commit by hand.
- **The deploys run the Wrangler the install puts in `apps/server`,** the lockfile's version, and name no version of their own.
- **The server's tests have a thirty-second limit.**

## Consequences

- A pull request turns red for its own change. An advisory against a dependency nobody touched shows as a red nightly run on `main`, which mails the maintainer.
- A Dependabot pull request may carry a second commit from the fixup workflow. Dependabot does not rebase a branch someone else pushed to; `@dependabot recreate` starts it again.
- The check started by hand on a Dependabot branch runs the full tier, simulated play included.
- The fixup workflow installs the updated dependencies with a token that can push to the pull request's branch. It runs only for Dependabot's pull requests on this repository, the branch still needs the check and the maintainer's merge, and `main` takes nothing but through the merge queue.

## Alternatives

- **Keep the audit in the check.** Every advisory blocks every pull request until it is fixed.
- **Generate the Worker types and the notices at install or build time and keep them out of git.** No commit to make, but the notices are the repository's account of the code it ships and are read in the repository, and the committed types are what the check holds each `wrangler.jsonc` to.
- **A GitHub App token for the fixup push,** so the push itself starts the check. One more secret to keep for the same result.
