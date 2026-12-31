# Renovate

Configuration files for [Renovate](https://www.mend.io/renovate/) to automate dependency updates.

## Base

`base.json` is a preset with the settings my projects share. To use it, give the [Renovate GitHub App](https://github.com/apps/renovate) access to the project and add this `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>AndrewWeinmann/tool-chest//configs/renovate/base"]
}
```

It extends Renovate's [`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices), opens update PRs on Fridays, and groups minor and patch updates. Lock file refreshes keep the best-practices schedule, early on Mondays.

## Automerge shared CI

`automerge-shared-ci.json` is the base preset, plus automerge for updates to the shared workflows in [AndrewWeinmann/workflows](https://github.com/AndrewWeinmann/workflows). To use it, extend this instead of `base`:

```json
"extends": ["github>AndrewWeinmann/tool-chest//configs/renovate/automerge-shared-ci"]
```

Only use it if the workflow that calls the shared CI is the only thing that reports checks on the project, or if its jobs are required status checks on `main`. GitHub's free plan only offers required checks on public repositories. A workflow that fails to start reports no check, so a passing check from anything else, such as Cloudflare or a second GitHub Actions workflow, would be enough for Renovate to merge a broken update.

Required checks are the safer option, and should include the pipeline's last jobs. GitHub creates a job's check only when the jobs it needs have finished, so without required checks there's a moment, about a second per run, when every visible check has passed but later jobs, such as E2E tests, haven't appeared. If Renovate looks then, it merges without them.

## Changes

Projects read these files from `main` each time Renovate runs, so a change here applies to all of them at once, with no PR. CI validates them first; run `npm run check:renovate` to do the same locally. The validator doesn't check that the presets named in `extends` exist.
