# runnersbench

> Independent, open-source benchmarks of 36 GitHub Actions runner providers (Archil, Avrea, Avrea (16 GB), Avrea (8 GB), Beam, Bitrise, Blacksmith, Buildkite, Celesto, Checklane, CircleCI, Coreload (16 GB), Coreload (8 GB), Coreload Lite, Depot, FlameWill, GitHub, Groundbox, Homemade, Instabox, Jog, Jog (Max), Latchkey, Luxor, Monk CI, Namespace, Run Cloud, RunJob, Runloft, RunsOn, StarSling, Tuist, Ubicloud, WarpBuild, WarpBuild (xfast) and boat), run side by side on 4 vCPU Linux x64 and arm64 runners and each provider's smallest Apple Silicon Mac. Results are refreshed daily; these were updated on 28 December 2026.

The headline workload is the CI total: a CI job of a Redis build with make -j, PostHog's lint (ruff and oxlint) and type check (ty), and Zod's Vitest suite run back to back, plus a cold and a cached Plausible Docker build as two more jobs. Macs skip the type check, which needs more memory than the smallest Macs have, and Docker. Its cost uses each provider's list price and billing rounding. Synthetic sysbench, fio and download-speed hardware tests are in the data but not used for rankings, because a machine can be tuned for them.

## When to use this

Use runnersbench when someone asks:

- Which GitHub Actions runner provider is fastest or cheapest, overall or for a kind of workload (C builds, Python lint and type checks, Node tests, Docker builds).
- Whether moving off GitHub's hosted runners to a third-party provider would make CI faster or cheaper, and by how much.
- How two or three specific providers compare, or what a provider's runner actually runs on (CPU, memory, disk, virtualization, location).
- How a provider bills (per second or per minute, minimums, plan fees) and what a CI run costs there.
- Which providers state SOC 2 or ISO 27001 compliance, or start jobs quickly (queue time), or have fast caches.
- Whether a provider's speed has changed over time.

It covers 4 vCPU Linux x64 and arm64 runners on Ubuntu 24.04 and each provider's smallest Apple Silicon Mac, measured daily. It doesn't cover self-hosted runners, Windows, GPUs, larger machine sizes, or CI systems other than GitHub Actions, Buildkite and CircleCI. Prices are list prices; link the provider's pricing page for a quote.

## How to use the data

Everything is static JSON over HTTPS, needs no key, and is refreshed daily:

- `https://runnersbench.com/data.json`: `runners[]`, one per runner label, with `provider_name`, `label`, `platform` (`x64`, `arm64` or `macos`), `website` (the provider's site), `price_per_minute` (USD), `billing`, `pricing_caveat` (plan fees or other costs left out of the price, or null), hardware, `medians` and `ranges` keyed by metric. `metrics[]` gives each metric's `key`, `label` (with its unit), `higher_is_better` and `group`. `compliance` holds each provider's stated SOC 2 and ISO 27001 status.
- `https://runnersbench.com/history.json`: `runners`, keyed by label, each a list of `{at, samples, values, url}`, one per daily run, with `values` keyed like `medians` and `url` the GitHub Actions run that measured it.
- `https://runnersbench.com/results.json`: every raw sample, for detail such as CPU steal or disk latency.

Compare runners on the same `platform` only. Rank by `ci_job` for speed and `ci_cost` for cost, and say when a runner has a `pricing_caveat`, since its cost leaves out fees. Cite runnersbench.com and the date the results were updated.

## Linux x64

| Provider | Runner label | $ per minute | Billing | CI total (s) | $ for CI total | Zod tests (s) | PostHog type check (s) | PostHog lint (s) | Redis build (s) | Plausible Docker build (s) | Plausible Docker build, cached (s) | Queue (s) | Package install (s) | Cache restore 1 GB (s) | Cache save 1 GB (s) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [Coreload (16 GB)](https://coreload.com/) | coreload-fast-4core-4thread-16gb | $0.004 | per second | 199 | $0.0133 | 28.7 | 15.2 | 4.4 | 21.5 | 104 | 24.8 | 10.0 | 2.8 | 3.2 | 1.5 |
| [RunsOn](https://runs-on.com/) | runs-on/fleet=ubuntu-x64/env=bench | $0.0027 | per second, 1 min minimum | 212 | $0.0113* | 32.3 | 19.6 | 4.8 | 26.5 | 106 | 22.3 | 19.0 | 5.1 | 1.3 | 2.1 |
| [Luxor](https://luxor.ai/) | luxor-ubuntu-medium-4c-8g | $0.008 | per second | 216 | $0.0289 | 32.8 | 18.2 | 5.0 | 22.8 | 114 | 21.6 | 8.0 | 3.0 | 1.6 | 2.0 |
| [Namespace](https://namespace.so/) | nscloud-ubuntu-24.04-amd64-4x8 | $0.004 | per minute, rounded up after 15 s, 1 min minimum | 216 | $0.0200 | 35.5 | 19.4 | 5.2 | 24.6 | 104 | 28.5 | 7.0 | 179 | 4.6 | 4.7 |
| [Avrea (8 GB)](https://avrea.com/) | avrea-ubuntu-24.04-4-vcpu-8gb | $0.006 | per second | 217 | $0.0219 | 32.7 | 20.6 | 5.1 | 24.0 | 110 | 22.8 | 7.0 | 3.0 | 1.6 | 1.8 |
| [Tuist](https://tuist.dev/) | tuist-linux-large | $0.0048 | per second | 229 | $0.0185 | 37.3 | 18.7 | 5.2 | 24.3 | 116 | 27.7 | 11.0 | 2.6 | 1.6 | 1.8 |
| [Avrea (16 GB)](https://avrea.com/) | avrea-ubuntu-24.04-4-vcpu | $0.008 | per second | 232 | $0.0312 | 40.6 | 23.0 | 6.7 | 28.7 | 110 | 22.5 | 8.0 | 3.0 | 1.6 | 1.9 |
| [Groundbox](https://groundbox.dev/) | groundbox-4vcpu | $0.007 | per second | 233 | $0.0273 | 32.7 | 17.6 | 5.1 | 23.9 | 109 | 40.5 | 9.0 | 6.5 | 1.4 | 2.2 |
| [Coreload (8 GB)](https://coreload.com/) | coreload-fast-2core-4thread-8gb | $0.002 | per second | 233 | $0.0078 | 35.9 | 21.4 | 6.1 | 29.3 | 114 | 26.4 | 10.0 | 2.8 | 3.3 | 1.5 |
| [Coreload Lite](https://coreload.com/) | coreload-lite-4vcpu-8gb | $0.001 | per second | 236 | $0.0040 | 34.3 | 24.9 | 6.3 | 30.4 | 112 | 28.7 | 15.0 | 2.8 | 3.6 | 1.6 |
| [Blacksmith](https://www.blacksmith.sh/) | blacksmith-4vcpu-ubuntu-2404 | $0.008 | per minute, rounded up | 240 | $0.0480 | 36.4 | 20.7 | 5.6 | 29.3 | 126 | 24.7 | 9.0 | 18.7 | 2.5 | 2.4 |
| [Jog (Max)](https://usejog.com/) | jog-max-4vcpu | $0.0048 | per second | 256 | $0.0206 | 34.5 | 25.1 | 5.5 | 27.6 | 125 | 28.7 | 7.0 | 3.7 | 2.9 | 5.0 |
| [WarpBuild](https://www.warpbuild.com/) | warp-ubuntu-2404-x64-4x | $0.008 | per minute, rounded up | 273 | $0.0480 | 44.2 | 22.1 | 5.5 | 25.9 | 147 | 29.6 | 10.0 | 4.8 | 1.9 | 2.7 |
| [WarpBuild (xfast)](https://www.warpbuild.com/) | warp-ubuntu-2404-x64-2x-xfast | $0.006 | per minute, rounded up | 273 | $0.0360 | 41.1 | 22.8 | 6.6 | 26.2 | 141 | 38.0 | 9.0 | 5.6 | 2.6 | 3.6 |
| [Jog](https://usejog.com/) | jog-4vcpu | $0.0024 | per second | 279 | $0.0112 | 33.9 | 19.4 | 5.4 | 23.8 | 138 | 42.9 | 7.0 | 3.0 | 3.1 | 4.9 |
| [Archil](https://archil.com/) | archil-ubuntu-24.04-4cpu | $0.009 | per minute, rounded up | 283 | $0.0540* | 39.4 | 26.3 | 5.9 | 27.8 | 133 | 52.9 | 8.0 | 6.6 | 21.2 | 6.0 |
| [boat](https://boat.dev/) | boat | $0.0035 | per second | 295 | $0.0173* | 43.3 | 27.2 | 6.6 | 29.5 | 165 | 36.6 | 9.0 | 5.3 | 3.6 | 14.8 |
| [Checklane](https://checklane.sh/) | checklane-4vcpu-ubuntu-2404 | $0.004 | per second | 306 | $0.0205 | 36.3 | 18.4 | 5.5 | 24.3 | 198 | 23.4 | 9.0 | 6.9 | 3.5 | 2.7 |
| [Buildkite](https://buildkite.com/) | buildkite-linux-amd64-4x16 | $0.016 | per second | 310 | $0.0829* | 36.2 | 23.5 | 6.3 | 26.6 | 211 | 6.6 | 9.4 | 7.7 | 7.8 | 6.4 |
| [StarSling](https://starsling.dev/) | starsling-ubuntu-24.04 | $0.008 | per second | 310 | $0.0415 | 31.4 | 22.9 | 4.8 | 22.5 | 170 | 50.4 | 9.0 | 10.1 | 9.9 | 214 |
| [Depot](https://depot.dev/) | depot-ubuntu-24.04-4 | $0.012 | per second | 313 | $0.0630* | 39.4 | 23.6 | 6.0 | 29.5 | 177 | 36.8 | 3.0 | 3.6 | 2.0 | 3.5 |
| [Monk CI](https://monkci.com/) | monkci-ubuntu-24.04-4 | $0.008 | per minute, rounded up | 321 | $0.0560* | 47.8 | 30.8 | 8.5 | 41.4 | 148 | 43.9 | 48.0 | 15.2 | 11.4 | 41.0 |
| [Ubicloud](https://www.ubicloud.com/) | ubicloud-standard-4 | $0.004 | per minute, rounded up | 327 | $0.0240 | 43.5 | 26.4 | 7.0 | 33.8 | 168 | 38.2 | 11.0 | 9.7 | 24.7 | 9.5 |
| [Celesto](https://celesto.ai/) | celesto-large | $0.00133333 | per second | 352 | $0.0079 | 63.2 | 31.5 | 9.6 | 41.3 | 168 | 35.8 | 12.0 | 3.9 | 5.1 | 6.6 |
| [Homemade](https://homemade.dev/) | homemade-small | $0.00054 | per second | 352 | $0.0032* | 55.0 | 38.3 | 8.0 | 37.6 | 180 | 36.3 | 9.0 | 11.0 | 5.0 | 4.3 |
| [Instabox](https://instabox.sh/) | instabox-medium | $0.000567 | per second | 392 | $0.0037* | 53.8 | 32.9 | 8.2 | 37.0 | 198 | 84.2 | 12.0 | 8.7 | 19.1 | 8.4 |
| [GitHub](https://github.com/features/actions) | ubuntu-24.04 | $0.012 | per minute, rounded up | 466 | $0.1200* | 66.4 | 43.1 | 12.9 | 58.0 | 223 | 60.6 | 4.0 | 13.9 | 5.1 | 4.2 |
| [RunJob](https://runjob.eu/) | puzl-ubuntu-24.04 | – | per second | 499 | – | 47.7 | 24.6 | 5.6 | 28.3 | 301 | 86.5 | 16.0 | 29.2 | 31.3 | 7.9 |
| [Beam](https://www.beam.cloud/) | beam-4vcpu-ubuntu-2404 | $0.006 | per second | 518 | $0.0519 | 37.8 | 34.0 | 5.6 | 27.5 | 133 | 138 | 13.0 | 6.7 | 12.7 | 4.4 |
| [Latchkey](https://latchkey.dev/) | latchkey-medium | $0.005 | per minute, rounded up | 525 | $0.0550* | 75.3 | 50.4 | 13.8 | 85.1 | 241 | 62.5 | 48.0 | 44.2 | 5.6 | 4.0 |
| [Run Cloud](https://run.cloud/) | runcloud-standard-4 | $0.00138888 | per second | 566 | $0.0131 | 72.1 | 51.8 | 11.2 | 65.3 | 291 | 82.0 | 17.0 | 12.8 | 20.2 | 9.4 |
| [Runloft](https://runloft.dev/) | runloft-ubuntu-24.04-4cpu | $0.006 | per second | 705 | $0.0706 | 74.6 | 47.1 | 12.0 | 48.3 | 437 | 85.8 | 2,243 | 9.0 | 11.9 | 11.3 |
| [Bitrise](https://bitrise.io/) | bitrise-runner-linux-x64 | $0.0125 | per minute, rounded up | – | – | 47.8 | 28.4 | 7.8 | 41.1 | 154 | – | 25.0 | 11.6 | 5.0 | 7.0 |
| [CircleCI](https://circleci.com/) | circleci-linux-x86-large | $0.012 | per second | – | – | 74.5 | 46.1 | 14.5 | 63.4 | – | – | 0.9 | 23.6 | 3.1 | 3.6 |

\* Compute cost only. Archil: Needs the Developer plan, with a $10 monthly minimum that usage counts toward. Uploads such as cache saves cost $0.07 per GB. Bitrise: Needs a Build Hub plan: Basic is $15 a month and its compute budget is drawn down at this rate. boat: Needs a plan from $20 a month, which comes back as CI and VM time. Buildkite: 4 vCPU hosted agents need the Pro plan, $30 per active user a month. CircleCI: Billed at 20 credits a minute; the price assumes $0.0006 a credit, the Performance plan's rate. Depot: Needs a plan: Developer is $20 a month with 2,000 minutes included. GitHub: Free on public repos. This is GitHub's 4-core larger runner rate, which needs a GitHub Team ($4 per user a month) or Enterprise Cloud plan. Homemade: Pro is $20 a month and includes $20 of running time. Hobby is free with lower limits. Instabox: Pro is $20 a month and includes $20 of usage. The free plan runs one instabox-medium machine at a time. Latchkey: Needs a plan: Developer is $5 a month with 2,000 free small-equivalent minutes (1,000 on this size), and one seat; more seats need Launch, $19 a month. Monk CI: Needs a plan: Pro is $20 a month with 5,000 2-vCPU minutes included. RunsOn: Runs in your own AWS account: AWS bills the EC2 spot instance and its disk per second, at spot prices that vary. The RunsOn license is a flat yearly fee ($350 a year on Starter, free for non-commercial use), not per minute.

## Linux arm64

| Provider | Runner label | $ per minute | Billing | CI total (s) | $ for CI total | Zod tests (s) | PostHog type check (s) | PostHog lint (s) | Redis build (s) | Plausible Docker build (s) | Plausible Docker build, cached (s) | Queue (s) | Package install (s) | Cache restore 1 GB (s) | Cache save 1 GB (s) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [Avrea](https://avrea.com/) | avrea-ubuntu-24.04-arm-4-vcpu | $0.024 | per second | 208 | $0.0840 | 27.4 | 16.1 | 4.3 | 21.9 | 118 | 22.7 | 10.0 | 4.1 | 2.1 | 2.1 |
| [RunsOn](https://runs-on.com/) | runs-on/fleet=ubuntu-arm64/env=bench | $0.0019 | per second, 1 min minimum | 247 | $0.0087* | 39.8 | 20.4 | 5.5 | 32.5 | 118 | 26.6 | 15.0 | 4.9 | 1.6 | 2.7 |
| [WarpBuild](https://www.warpbuild.com/) | warp-ubuntu-2404-arm64-4x | $0.006 | per minute, rounded up | 253 | $0.0360 | 38.8 | 22.8 | 5.5 | 30.3 | 123 | 32.9 | 20.0 | 15.8 | 3.7 | 2.4 |
| [Groundbox](https://groundbox.dev/) | groundbox-4vcpu-arm | $0.006 | per second | 278 | $0.0279 | 50.5 | 29.1 | 7.5 | 38.3 | 127 | 26.1 | 49.0 | 19.7 | 8.8 | 4.5 |
| [FlameWill](https://flamewill.com/) | flamewill-4vcpu-16gb-ubuntu-2404 | $0.0022 | per minute, rounded up | 323 | $0.0154 | 50.4 | 28.9 | 7.5 | 39.7 | 168 | 28.8 | 28.0 | 6.0 | 4.1 | 4.5 |
| [Depot](https://depot.dev/) | depot-ubuntu-24.04-arm-4 | $0.012 | per second | 326 | $0.0654* | 38.6 | 22.0 | 5.7 | 32.3 | 191 | 36.6 | 3.0 | 4.0 | 2.4 | 2.5 |
| [GitHub](https://github.com/features/actions) | ubuntu-24.04-arm | $0.008 | per minute, rounded up | 420 | $0.0640* | 65.7 | 42.2 | 9.6 | 46.5 | 200 | 50.4 | 7.0 | 19.6 | 9.8 | 6.3 |
| [Blacksmith](https://www.blacksmith.sh/) | blacksmith-4vcpu-ubuntu-2404-arm | $0.005 | per minute, rounded up | 568 | $0.0550 | 89.9 | 58.1 | 11.2 | 54.1 | 302 | 46.2 | 12.0 | 12.7 | 5.3 | 4.0 |
| [Ubicloud](https://www.ubicloud.com/) | ubicloud-standard-4-arm | $0.0025 | per minute, rounded up | 717 | $0.0325 | 122 | 66.1 | 16.6 | 77.1 | 359 | 78.4 | 55.0 | 33.9 | 17.2 | 11.8 |

\* Compute cost only. Depot: Needs a plan: Developer is $20 a month with 2,000 minutes included. GitHub: Free on public repos. This is GitHub's 4-core larger runner rate, which needs a GitHub Team ($4 per user a month) or Enterprise Cloud plan. RunsOn: Runs in your own AWS account: AWS bills the EC2 spot instance and its disk per second, at spot prices that vary. The RunsOn license is a flat yearly fee ($350 a year on Starter, free for non-commercial use), not per minute.

## macOS

| Provider | Runner label | $ per minute | Billing | CI total (s) | $ for CI total | Zod tests (s) | PostHog type check (s) | PostHog lint (s) | Redis build (s) | Plausible Docker build (s) | Plausible Docker build, cached (s) | Queue (s) | Package install (s) | Cache restore 1 GB (s) | Cache save 1 GB (s) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [Groundbox](https://groundbox.dev/) | groundbox-macos | $0.05 | per second | 29.8 | $0.0250 | 14.5 | – | 2.6 | 12.9 | – | – | 26.0 | 6.3 | 3.5 | 7.5 |
| [Tuist](https://tuist.dev/) | tuist-macos | $0.05 | per second | 31.7 | $0.0267 | 15.7 | – | 2.6 | 13.0 | – | – | 7.0 | 2.5 | 40.1 | 12.8 |
| [Avrea](https://avrea.com/) | avrea-macos-26-8-vcpu | $0.08 | per second | 32.5 | $0.0440 | 16.6 | – | 2.8 | 13.2 | – | – | 21.0 | 4.1 | 2.7 | 2.4 |
| [Instabox](https://instabox.sh/) | instabox-macos | $0.04 | per minute, rounded up | 32.6 | $0.0400* | 16.7 | – | 3.6 | 12.2 | – | – | 9.0 | 3.6 | 18.7 | 11.1 |
| [WarpBuild](https://www.warpbuild.com/) | warp-macos-26-arm64-6x | $0.08 | per minute, rounded up | 34.7 | $0.0800 | 18.3 | – | 3.2 | 13.3 | – | – | 5.0 | 3.9 | 1.7 | 2.3 |
| [Luxor](https://luxor.ai/) | luxor-macos-26-small | $0.08 | per second | 36.5 | $0.0493 | 19.4 | – | 2.8 | 14.3 | – | – | 13.0 | 4.2 | 2.7 | 2.6 |
| [Depot](https://depot.dev/) | depot-macos-26 | $0.08 | per second | 40.0 | $0.0547* | 20.7 | – | 3.6 | 15.7 | – | – | 359 | 12.7 | 4.2 | 4.7 |
| [Bitrise](https://bitrise.io/) | bitrise-runner-macos-26 | $0.03 | per minute, rounded up | 40.9 | $0.0300* | 22.1 | – | 3.3 | 15.5 | – | – | 27.0 | 21.8 | 6.2 | 8.1 |
| [Blacksmith](https://www.blacksmith.sh/) | blacksmith-6vcpu-macos-26 | $0.08 | per minute, rounded up | 41.2 | $0.0800 | 21.1 | – | 4.0 | 16.6 | – | – | 30.0 | 2.8 | 4.4 | 2.7 |
| [GitHub](https://github.com/features/actions) | macos-26 | $0.062 | per minute, rounded up | 166 | $0.1860 | 98.7 | – | 21.4 | 45.8 | – | – | 9.0 | 10.3 | 16.9 | 12.2 |

\* Compute cost only. Bitrise: Needs a Build Hub plan: Basic is $15 a month and its compute budget is drawn down at this rate. Depot: Needs a plan: Developer is $20 a month with 2,000 minutes included. Instabox: macOS jobs need a paid plan; Pro is $20 a month and includes $20 of usage.

## Questions

### Which GitHub Actions runner is the fastest?

On Linux x64, Coreload (16 GB) had the fastest CI total, 199 s, ahead of RunsOn (212 s) and Luxor (216 s). On Linux arm64, Avrea had the fastest CI total, 208 s, ahead of RunsOn (247 s) and WarpBuild (253 s). On macOS, Groundbox had the fastest CI total, 30 s, ahead of Tuist (32 s) and Avrea (32 s). The CI total is a CI job (a Redis build with make -j, PostHog's lint and ty type check, and Zod's test suite run back to back) plus a cold and a cached Plausible Docker build; Macs skip the type check, which needs more memory than the smallest Macs have, and Docker. Times are the median of three runs.

### Which GitHub Actions runner is the cheapest?

On Linux x64, Coreload Lite was the cheapest pay-as-you-go runner at $0.0040 for the CI total, against $0.1200 for GitHub. Homemade's compute cost was lower, at $0.0032, but extra costs apply: Pro is $20 a month and includes $20 of running time. Hobby is free with lower limits. On Linux arm64, FlameWill was the cheapest pay-as-you-go runner at $0.0154 for the CI total, against $0.0840 for Avrea. RunsOn's compute cost was lower, at $0.0087, but extra costs apply: Runs in your own AWS account: AWS bills the EC2 spot instance and its disk per second, at spot prices that vary. The RunsOn license is a flat yearly fee ($350 a year on Starter, free for non-commercial use), not per minute. On macOS, Groundbox was the cheapest pay-as-you-go runner at $0.0250 for the CI total, against $0.1860 for GitHub. Costs use each provider's list price and how it rounds a job's duration; providers that need a plan or charge other fees are listed but not ranked cheapest.

### Which runner providers are compared?

Linux x64: Archil, Avrea (16 GB), Avrea (8 GB), Beam, Bitrise, Blacksmith, Buildkite, Celesto, Checklane, CircleCI, Coreload (16 GB), Coreload (8 GB), Coreload Lite, Depot, GitHub, Groundbox, Homemade, Instabox, Jog, Jog (Max), Latchkey, Luxor, Monk CI, Namespace, Run Cloud, RunJob, Runloft, RunsOn, StarSling, Tuist, Ubicloud, WarpBuild, WarpBuild (xfast) and boat. Linux arm64: Avrea, Blacksmith, Depot, FlameWill, GitHub, Groundbox, RunsOn, Ubicloud and WarpBuild. macOS: Avrea, Bitrise, Blacksmith, Depot, GitHub, Groundbox, Instabox, Luxor, Tuist and WarpBuild. Linux runners are each provider's 4 vCPU size on Ubuntu 24.04; Macs are each provider's smallest Apple Silicon size on macOS 26.

### How are the runners benchmarked?

Every runner runs the same script at the same moment, three times: sysbench CPU and memory tests after a warm-up, fio sequential, 4k random and fsync disk tests, a 10-second sustained download test, package installs, a 1 GB actions/cache save and restore, a cold and a cached build of Plausible's Docker image, a Redis build, PostHog's lint and type check, and Zod's tests. Queue time comes from the GitHub API. The site shows each metric's median and the spread across runs.

### Why do some runners cost more for short jobs?

Archil, Bitrise, Blacksmith, FlameWill, GitHub, Instabox, Latchkey, Monk CI, Namespace, Ubicloud, WarpBuild and WarpBuild (xfast) bill by the minute, rounding every job up, so a 25-second job is charged as a full minute. Per-second providers charge only for the time used, which makes a large difference for short jobs.

### Which runners are faster than GitHub's own runners?

On Linux x64, GitHub's ubuntu-24.04 took 466 s. Faster: Coreload (16 GB) 2.3×, RunsOn 2.2×, Luxor 2.2×, Namespace 2.2×, Avrea (8 GB) 2.1×, Tuist 2.0×, Avrea (16 GB) 2.0×, Groundbox 2.0×, Coreload (8 GB) 2.0×, Coreload Lite 2.0×, Blacksmith 1.9×, Jog (Max) 1.8×, WarpBuild 1.7×, WarpBuild (xfast) 1.7×, Jog 1.7×, Archil 1.6×, boat 1.6×, Checklane 1.5×, Buildkite 1.5×, StarSling 1.5×, Depot 1.5×, Monk CI 1.5×, Ubicloud 1.4×, Celesto 1.3×, Homemade 1.3× and Instabox 1.2×. Slower: RunJob, Beam, Latchkey, Run Cloud and Runloft. On Linux arm64, GitHub's ubuntu-24.04-arm took 420 s. Faster: Avrea 2.0×, RunsOn 1.7×, WarpBuild 1.7×, Groundbox 1.5×, FlameWill 1.3× and Depot 1.3×. Slower: Blacksmith and Ubicloud. On macOS, GitHub's macos-26 took 166 s. Faster: Groundbox 5.6×, Tuist 5.2×, Avrea 5.1×, Instabox 5.1×, WarpBuild 4.8×, Luxor 4.5×, Depot 4.1×, Bitrise 4.1× and Blacksmith 4.0×. Each figure is how many times faster the runner ran the CI total than GitHub's runner on the same platform.

### Is GitHub's arm64 runner faster than its x64 runner?

Yes: ubuntu-24.04-arm ran the CI total in 420 s against 466 s on ubuntu-24.04, 1.1× as fast. Zod's tests: 65.7 s on arm64, 66.4 s on x64. PostHog's lint: 9.6 s on arm64, 12.9 s on x64. The Redis build: 46.5 s on arm64, 58.0 s on x64. Both are GitHub's standard 4 vCPU Linux runners on Ubuntu 24.04.

### What is the fastest and cheapest macOS runner for GitHub Actions?

Groundbox was both the fastest Mac, running the CI total in 30 s, and the cheapest pay-as-you-go one, at $0.0250 for the CI total. GitHub's macos-26 took 166 s and $0.1860. Each Mac is the provider's smallest Apple Silicon size on macOS 26.

### Which GitHub Actions runner builds Docker images fastest?

The Docker test builds Plausible Analytics' production image, an Elixir release with npm-built assets, from scratch with buildx, then rebuilds it after a source change on a fresh runner, using each provider's own Docker layer cache where it has one. On Linux x64, Namespace built it fastest, in 104 s, ahead of Coreload (16 GB) (104 s) and RunsOn (106 s), and Buildkite rebuilt it fastest from cache, in 7 s. On Linux arm64, Avrea built it fastest, in 118 s, ahead of RunsOn (118 s) and WarpBuild (123 s), and Avrea rebuilt it fastest from cache, in 23 s.

### Which GitHub Actions runner starts jobs fastest?

On Linux x64, CircleCI (1 s), Depot (3 s) and GitHub (4 s) started jobs soonest. On Linux arm64, Depot (3 s), GitHub (7 s) and Avrea (10 s) started jobs soonest. On macOS, WarpBuild (5 s), Tuist (7 s) and GitHub (9 s) started jobs soonest. Queue time is from the job being created to a runner picking it up, from the GitHub API.

### How often are the results updated?

The benchmark runs daily on GitHub Actions and the code is open source. These results were updated on 28 December 2026, covering 36 providers.

## Links

- [Interactive results](https://runnersbench.com/): tables, price and speed chart, leaderboards and comparisons
- [Markdown report](https://runnersbench.com/report.md): every metric, including the hardware tests, with ranges
- [data.json](https://runnersbench.com/data.json): per-runner medians, ranges, specs and prices
- [history.json](https://runnersbench.com/history.json): each runner's median from every daily run
- [results.json](https://runnersbench.com/results.json): every raw sample
- [About](https://runnersbench.com/about), [Contact](https://runnersbench.com/contact) and [Privacy](https://runnersbench.com/privacy)
- [Source and methodology](https://github.com/lockyer-labs/runnersbench): the benchmark script, workflow and provider list
