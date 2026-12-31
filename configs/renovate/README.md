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

## Changes

Projects read these files from `main` each time Renovate runs, so a change here applies to all of them at once, with no PR.
