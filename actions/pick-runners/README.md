# pick-runners

Our self-hosted pools first, GitHub-hosted runners only as the backup: a job goes to our pool unless
its expected wait there exceeds its family's threshold (Linux 10 min, Windows 15, macOS 20).

```yaml
jobs:
  runners:
    runs-on: ubuntu-latest # GitHub's image: the pick must not wait in the queue it shortens
    timeout-minutes: 5
    permissions:
      actions: read # the repository's queued / running jobs
    outputs:
      plan: ${{ steps.pick.outputs.plan }}
      hosted: ${{ steps.pick.outputs.hosted }}
      # also: free, blocked, saturated, tripwire, policy, excluded_hosted (see action.yml)
    steps:
      - id: pick
        uses: Brainwires/.github/actions/pick-runners@<full commit sha>
        with:
          jobs: build=linux-x64 test=windows-x64 mac=macos-arm64 gui=linux-arm64-desktop!
          vars: ${{ toJSON(vars) }}

  build:
    needs: runners
    if: ${{ !cancelled() }}
    runs-on: ${{ fromJSON(needs.runners.outputs.plan || '{}').build || 'ubuntu-latest' }}
```

Each job's fallback after `||` is its GitHub image: if the picker job fails, the run still goes.

## The runner policy (`PICK_POLICY`)

Which jobs use our pools need not be a commit in the tested repository: the org variable
`PICK_POLICY` (written by the runner fleet and its Fleet app) overrides the workflow's `jobs:` input.
The action reads it from `vars` (the `toJSON(vars)` every picker already passes), so no workflow
change is needed.

```json
{"v": 1,
 "jobs": {"<owner/repo or glob>": {"<workflow file name or glob, or *>": {"<job key>": "<spec>"}}}}
```

- **Spec**: the `jobs:` input's grammar (`pool`, `pool@image`, `pool!`, `~other`, `+Ng`), or
  `github` (the job takes the GitHub image its workflow gives as the fallback: the plan leaves the
  key out) or `github:<image>` (the plan names that GitHub image).
- **Matching**: the repository is `GITHUB_REPOSITORY`; the workflow is the run's workflow FILE name
  (`ci.yml`), taken from `GITHUB_WORKFLOW_REF`, never the display name. A reusable workflow's picker
  sees its caller's file. `*` globs, case-insensitive.
- **Precedence**, per key, when several entries match (`policy_precedence`): the repository first
  (`owner/repo` over a glob such as `Brainwires/*`, which wins over `*`), then the workflow (`ci.yml`
  over `ci*.yml` over `*`). A tie: the first entry in the document.
- **Merge**: the `jobs:` input stays the default. A policy key the input has REPLACES that key's
  spec (in its place in the priority order); a key the input lacks is ADDED after the input's keys,
  in the policy's own order; `github` removes the key from the plan (and its `~` followers).
- **Failure**: an unset `PICK_POLICY` is the normal state of an org without a policy (no warning);
  an unparsable or other-version one decides exactly as without it, with one warning. An invalid spec: that key keeps the input's spec (or is left out), with a warning
  naming it; the other keys still apply.
- **Transparency**: the step summary's `spec` column and each `pick-runners decision` line's `from`
  say whether a key's spec came from the `workflow` or the `policy`; the `policy` output is the JSON
  `{key: spec}` of the keys the policy decided (`{}` when none). `hosted` includes the keys `github`
  left out of the plan.

Example: rtci's `cargo.yml` runs `video_codecs` on GitHub and gains a `wasm` job on linux-x64; every
Brainwires repository's `release.yml` runs `test_macos` on the Intel Mac:

```json
{"v": 1, "jobs": {
  "Brainwires/rtci": {"cargo.yml": {"video_codecs": "github", "wasm": "linux-x64"}},
  "Brainwires/*": {"release.yml": {"test_macos": "macos-x64"}}
}}
```

```sh
gh variable set PICK_POLICY --org Brainwires --visibility all --body "$(jq -c . policy.json)"
```

So that the policy can move a job later without a commit, route every job through the plan, even
one the workflow sends to GitHub today (leave it out of `jobs:`; the policy may add it):

```yaml
  wasm:
    needs: runners
    if: ${{ !cancelled() }}
    runs-on: ${{ fromJSON(needs.runners.outputs.plan || '{}').wasm || 'ubuntu-latest' }}
```

A job whose `runs-on` is a literal image cannot be moved by the policy.

## Excluding GitHub-hosted runners (the reverse spill)

The rule below spills our pools → GitHub-hosted, never the reverse. On 2026-12-07 GitHub's hosted macOS
arm64 capacity failed three times: jobs routed to `macos-15` / `macos-latest` sat ~30 min and GitHub
cancelled them ("The job was not acquired by Runner of type hosted even after multiple attempts") while
our mac-arm pool could have run them (Brainwires/rtci run 47841443344; Brainwires/laufey run 47884236523
"webview / aarch64-apple-darwin"; Brainwires/deno run 47896869340 "macos-15 / test node_compat (2/2)").
A family whose GitHub-hosted runners are **excluded** never gets a hosted image where our pool can take
the job: the job takes our pool and queues there while it is busy (`ours (waits)`, no depth limit),
past the threshold, the spill bound and the macOS cap, on an unhealthy or paused pool too, and with
stale health. Two sources:

- **The input `exclude_hosted`**: a comma (or space) list of `macos`, `windows`, `linux` (`ubuntu` is
  accepted too), or `all`, case-insensitive; an unknown entry is ignored with a warning. Empty, the
  picker reads a `workflow_dispatch` run's own `inputs.exclude_hosted` from the event payload, so a
  workflow that declares that dispatch input needs no `with:` line:

  ```yaml
  on:
    workflow_dispatch:
      inputs:
        exclude_hosted:
          description: "GitHub-hosted families to avoid (macos, windows, linux, all)"
          required: false
          default: ""
  ```

  The action's own input wins over the payload. Only a fresh dispatch can pass it: a GitHub re-run
  keeps the inputs of the original run (use `PICK_POLICY` for re-runs).
- **`PICK_POLICY`'s `hosted_saturation`**, written by the fleet watchdog (denext-internal
  `ops/runners/lib/hosted_saturation.sh`) when it sees GitHub-hosted macOS saturated: an org job on a
  hosted macOS image queued 10+ min, or one that ended cancelled / failed with no runner and GitHub's
  "not acquired by Runner of type hosted" annotation.

  ```json
  {"v": 1, "jobs": {},
   "hosted_saturation": {"macos": {"since": 1796644800, "last_seen": 1796646630, "expires": 1796648430,
                                   "reason": "a job queued 31 min on GitHub's macos-15 (Brainwires/deno run 47896869340)",
                                   "runs": [{"repo": "Brainwires/rtci", "run_id": 47841443344, "seen": 1796646630}]}}}
  ```

  Keys: `macos` | `windows` | `linux`. A family is excluded for EVERY run while its `expires` (epoch
  seconds; the watchdog sets the last sighting + 30 min) is in the future, and for a run its `runs` list
  names (`repo`, case-insensitive, and `run_id` equal to `GITHUB_RUN_ID`) whatever `expires` says, so a
  re-run of an affected run never goes back to the hosted queue. `since` / `last_seen` / `reason` are
  informational. A malformed entry or an unknown key is ignored with a warning; no key, an unset or
  unparsable policy, or another version: nothing excluded. GitHub fixes `vars` when a run (attempt)
  starts: an entry written later reaches the next run or re-run.

Still GitHub, with the row saying the family was excluded (a rule that comes first): a fork's pull
request (never our runners), a pool variable that is unset or names a GitHub image (no pool of ours), a
same-repo pull request on a pool that refuses one (it would never start), a job that needs more memory
than our pool holds, a `PICK_POLICY` `github:<image>` key (a warning), and a label the previous attempt
stalled on (the fleet's watchdog moved the job off our pool) or the fleet does not list. The picker-error
fallback also keeps an excluded job on our pool when its pool variable names our label. Pinned jobs are
unchanged.

Logged: the row's `why` says `GitHub-hosted <family> is excluded (<source>)`; each `pick-runners
decision` line has `"excluded": "<source>" | null`; the step summary lists the excluded families; the
`excluded_hosted` output is `{"macos"|"windows"|"linux": "<source>"}` (`{}` when none). An excluded job
is never a tripwire (it is on our pool).

## The rule

For each pool the jobs use, taken slots = `max(busy, running + queued)` out of `healthy_slots`, from
the org variable `DENEXT_POOL_HEALTH` (the fleet watchdog publishes it about every 2 min), where
`queued` is the larger of the fleet's org-wide count and this repository's other runs' queued jobs
(fresher). `busy` and `running + queued` overlap (a booting runner's job is both), so they are never
added. Then, in the order given: pinned jobs (`!`) take our pool regardless; every other job takes
our pool unless its **expected wait** there exceeds its family's threshold, else its GitHub image.

**Expected wait.** With `cap` slots of which `taken` are held or queued (this run's own earlier
placements included: each job placed joins the queue the next is measured against), a job that
finds no room starts in wave `ceil((taken + 1 − cap) / cap)`, and waits `(waves − 0.5) × minutes`:
the first wave frees after half a job on average, since the picker cannot see how far the running
jobs are. The binding constraint is the worst of the job's label, its parent label (the fast
Windows label's slot is one of `denext-windows-x64`'s) and its host group (the Linux host's three
shared slots; the Mac host's 16 GB, a job weighing its pool's GB). `minutes` is a per-label estimate
of how long one job holds a slot (`POOL_JOB_MINUTES`, deliberately conservative, from the fleet's
7-day history): linux-x64 / -2204 / -docker 10, windows-x64 20, windows-x64-fast 60 (long jobs only),
windows-arm64 30, macos-arm64 20, macos-x64 30, linux-arm64 30, linux-arm64-desktop 15; a host group
uses its slowest pool's. Example (the 4.20.1 gate, 12 Linux jobs, the host's 3 slots idle): 3 start,
3 wait ~5 min, the other 6 would wait 15+ min and take `ubuntu-latest`.

**Live ETAs.** When the health value is fresh (at most 10 min old) and a label's entry carries
`live`, the label's wait comes from the fleet's per-slot ETAs instead of the table:

- `live`: `[[start_epoch, eta_epoch], ...]`, one pair per busy slot of the label (merged across the
  pools that share it), sorted by eta; `eta` is when the slot is expected to free (its start plus the
  job's own median duration by name, else the label's). `[]` when no slot is busy.
- `job_s`: the label's rolling median job duration in seconds (launch to slot free), for the jobs
  queued ahead that have no ETA yet. Optional.

Each free slot frees at 0, each busy slot with an ETA at `max(eta − now, 60 s)` (a job past its ETA
ends soon, not now), each busy slot beyond `len(live)` at half a job. Every job ahead (queued on the
label, and this run's own earlier placements) takes the earliest free time and holds the slot one job
(`job_s`, else the table's minutes); the job's wait is the earliest time left. The same applies to the
parent label. The host groups (the Linux host's shared slots, the Mac host's memory) keep the table.
An aged or stale value, or a label without `live` (an older publisher, or a malformed list), uses the
table rule above, unchanged. The decision's `why` says which (`live, ~N min/job` or
`table, ~N min/job`) and the `pick-runners decision` line carries `"source": "live" | "table"`.

**Spill bound** (jobs never wait unboundedly on our pools). The expected wait counts a label's merged
slots, so a slot a routing rule holds looks free (2026-11-20: two `denext-windows-x64` jobs waited 87 min
while brain ran a long job and the VM sat idle under `onlyWhenIdle: ["mac-x64"]` behind an Intel Mac
job). A queued job can then only be moved by cancelling its whole run, which a default / protected
branch never allows, so the bound is applied at pick time: when the health is fresh and the job's
routing class (the first published class that fits its label, repository and workflow) may use GitHub,
the picker estimates when the job can START on the class's `order` pools, host by host, and a job whose
estimate, OR whose expected wait, exceeds the class's `spillAfterMinutes` (default **20**; `0`: never)
takes its GitHub image: the more pessimistic of the two numbers decides, never the more optimistic.

- Hosts (the health's `hosts`): one that is not ok, paused (disabled included), or `down` / `paused` in
  the scheduler's pool-state (`state`, optional) starts nothing. One under an `onlyWhenIdle` rule (the
  routing's `pools.<p>.onlyWhenIdle`, optional) starts jobs once every pool it names is idle: their
  busy slots' live ETAs (at least 1 min) and then their queue (a paused pool's does not count) drained
  through their slots at `job_s` each. The scheduler's `blocked` / `intel-first` is that rule.
- Slots: the label's live ETAs go to the available hosts' busy slots, earliest first (the optimistic
  split); each slot frees at the later of its ETA and its host's release, a free slot at its host's
  release. The jobs ahead (the label's queue and this run's own earlier placements) take the earliest
  slot for a conservative job length each, the larger of the label's median `job_s` and the pool's
  `POOL_JOB_MINUTES` (the median is far too short for a gate's queue: denext run 44854176122 read
  linux-x64's 148 s median, estimated 13 min for 16 coverage / integration jobs ahead on 3 slots, and
  waited over an hour); the estimate is the earliest time left.
- An unknown estimate keeps ours unless the expected wait alone is past the bound (fail toward our
  runners, never toward unbounded GitHub): no live ETAs, a busy slot without an ETA, a host the health
  does not list, a held pool's release that cannot be computed, or a host `blocked` by any other gate
  (disk, RAM, …: no known end). No bound applies at all (ours) with an aged or stale value, no `routing`
  or `hosts`, or no class with GitHub for the label.
- The other limits still apply past the bound: the `github_off` switch and GitHub saturation keep the
  job on our pool (`ours (waits)`), so does the macOS cap; fork and refused-pull-request rules come
  first. A spilled job takes no slot, so the next job is measured without it.
- Logged: the row's `why` starts with `spill:` and names the estimate, the held hosts and the bound;
  each decision line has `"spill": {class, after, estimate, over, by?, held, why}` (`by`: `"estimate"`
  or `"wait"`, what tipped a spill; `estimate: null` with
  `over: true`: no pool of the class can start it at all; `spill: null`: no bound applied); the step
  summary lists the spilled jobs. A spilled job is never a tripwire (its expected wait may read 0).

The watchdog's own overflow by waiting (denext-internal ops/runners, `spillAfterMinutes`) still moves
a job that has queued that long off a feature branch; this bound keeps it from queueing there at all.
The fleet publishes `spillAfterMinutes`, `pools.<p>.onlyWhenIdle` and the hosts' `state` / `code` once
its publisher carries them; until then every class with GitHub takes 20 and no host is seen as held
by a rule (paused / down / unhealthy hosts already are).

**Thresholds** (`max-wait`: any subset of `linux=10 windows=15 macos=20`, the defaults; `0` restores
the old free-slot-or-GitHub rule). A family ops turned off (`github_off`) never goes to GitHub.

**Each decision is logged**: the table's `why` names the pool, the binding constraint, the expected
wait, the threshold and the verdict (`ours`, `ours (waits)`, `GitHub`), and one
`pick-runners decision {...}` JSON line per job carries the pool's slots / busy / queued at pick time.

**Tripwire.** A job placed on GitHub while its pool was healthy (in use, ok, not paused) with an
expected wait within the threshold, or by the picker-error fallback, is an
`::error title=pick-runners tripwire::` annotation naming the run, the job, the pool's slots / busy /
queued and the wait, a `TRIPWIRE` line in the step summary, and an entry of the `tripwire` output.
The rule never does that; the check is independent of it, so a regression is loud.

**Label equivalence is not assumed.** `denext-linux-x64` and `denext-linux-x64-2204` are the SAME
three job containers on one host with another image (Ubuntu 24.04 with Chrome and the Android
platform, vs 22.04 for jobs pinned to the 22.04 glibc floor), and `denext-linux-x64-docker` is one of
those three with a Docker daemon. An idle `-2204` label is therefore no free capacity for a
`linux-x64` job (the shared group bounds both), and a job never moves to another label's image.

- `ok: false`, `paused: true` or a label the value does not list: 0 free.
- GitHub fixes a run's `vars` when the run (attempt) starts, so a picker that runs later (a leg's
  picker after its build, 30 min in) reads an old value however often the fleet publishes. A value
  that was at most 10 min old when the run started and is at most 90 min old now is used for the
  pools' states (ok, paused, slots, `mem_gb`; an unhealthy pool stays blocked), with the jobs counted
  by the picker itself (the org's busy runners with `runner-token`, else the published load as well);
  its `github` queue is ignored. One extra API call (the run's `run_started_at`), only then.
- The value missing, unparsable, already stale when the run started, or older than 90 min: at most
  1 job per pool (fail open toward speed: the load, so the wait, cannot be seen).
- Same-second siblings: workflows dispatched together (a release gate, a fork train's tests and
  runtime runs) would each count the pools before the other has queued its jobs. A run waits
  (polling every 5 s, at most `settle`, default 90 s) while an EARLIER run of the same repository,
  created up to 2 min before it, is still starting or still has a picker job queued or running
  (`pick … runners`, `<leg> / pick … runners`, or `<job>: pick … runners` for a job that also
  picks); it counts only after 15 s with no sibling picking (which bridges a sibling between two
  pickers: the jobs API lists a job only once its `needs` are done). The later run always yields, so two pickers never wait
  for each other. Across repositories the fleet's `queued` count (published every ~1-5 min) is
  the only signal.
- Routing rules: the health's optional `routing` (`{"v": 1, "classes": [{"labels": [...], "repo"?,
  "workflow"?, "github": true|false, "order": [our pools], "spillAfterMinutes"?}], "pools"?: {"<pool>":
  {"onlyWhenIdle": [pools]}}}`, published by the fleet watchdog from the
  user's `routing.json`, which Fleet's Routing form edits) says which job classes may use GitHub at
  all. Classes are checked in order; the first one that fits a job's label (and this run's repository
  and workflow file, `*` globs) decides. `github: false` keeps every job of the label on our pool
  (`ours (routing)`): no threshold, no depth limit, even on an unhealthy pool or when the job may not
  fit, since the user said "not at all". `github: true` (GitHub as the last entry of the order) is the
  rule above, unchanged. `order` is our pools, most preferred first: which of them takes a job is the
  fleet scheduler's decision (a label's runners are interchangeable to GitHub), so the picker only
  names it in the decision's `why`. Like `github_off` the rules hold in a value frozen at run start
  for up to 6 h; no `routing`, another version, or anything malformed: nothing changes. A fork's pull
  request still never runs on our runners. Classes that match on a job's NAME are not published: a
  picker runs before the jobs exist under names it could check.
- Fork pull requests (and any `pull_request_*` but `pull_request` itself): GitHub images only,
  pinned jobs included, no API call.
- Same-repo pull requests: only pools whose label is in the health's `pull_request_labels` (the
  runs-on labels, aliases included, whose pools the fleet scheduler hands a `pull_request`: its
  policy's `widened_labels`, published by the watchdog) take them. Every other pool's jobs, pinned
  ones and routing-held ones included, take their GitHub image (the scheduler would refuse them,
  and they would queue until GitHub drops them), and those labels are in `blocked`. With no
  well-formed `pull_request_labels` (an older watchdog, or a value more than 6 h old) every pool
  counts as refusing: all of the run's jobs take GitHub.
- macOS: of the jobs past the threshold, at most `macos-cap` (default 3) per run go to GitHub (its
  ~5 org-wide macOS slots); the rest wait for our pool.
- Re-runs: a pool whose job the previous attempt cancelled before any runner took it gets 0 free;
  a GitHub macOS job that went the same way sets the macOS cap to 0.
- GitHub saturated: when the health's optional `github.<family>` (`macos`, `windows`, `ubuntu`:
  the org's jobs queued on GitHub's images of that family, `{"queued": n, "oldest_at": epoch}`)
  shows a job queued for at least 3 min, a job past the threshold that would overflow to an image of that family
  waits for our pool instead (`ours (waits)`), but only when the pool is merely busy (never an
  unhealthy, paused, unlisted or stalled one). It does not count against the macOS cap. Stale
  health or no `github` key: ignored. The step summary lists the saturated families, and the
  `saturated` output is them as a JSON array.
- Memory: an entry may state its job's memory need after the image and before `!`:
  `build=linux-arm64@ubuntu-22.04-arm+16g`, `t=macos-arm64+12g!` (1-999 GB). A job that needs more
  than its pool holds takes its image whatever is free (`needs 16 GB, denext-linux-arm64 holds 8`);
  a pinned one stays pinned with a warning. A pool holds its health entry's optional `mem_gb` (the
  most one job on the label can use, swap included) when the health is fresh, else a default:
  linux-x64 / -2204 / -docker 7, windows-x64 / -fast / windows-arm64 8, macos-arm64 8, macos-x64 16,
  linux-arm64 8, linux-arm64-desktop 10.
- The Mac host's memory: `macos-arm64`, `windows-arm64` and `linux-arm64` have their own slots but
  share one RAM budget (16 GB; the variable `RUNNER_MINI_MEM_GB` overrides it). A job takes 8, 8 and
  6 GB of it, counted like slots (the busy runners, the running and the queued jobs of the three
  labels; a pool that is not ok or paused counts nothing), and the host's memory is one of the
  wait's constraints: two macOS VMs running, a Linux arm64 job's wait is half the host's slowest job
  (~15 min, past Linux's 10: GitHub's arm64 image), a macOS job's the same (within macOS's 20: it
  waits). Stale health: one job for the whole host.
- The pool variables (`RUNNER_WINDOWS_X64`, …): unset → the GitHub image; a GitHub image
  (`windows-latest`) → that image (a job's own `@image` wins); our label (`["self-hosted","denext-windows-x64"]`) → our pool
  with overflow.

Pools: `linux-x64`, `linux-x64-2204`, `linux-x64-docker` (one Linux host, shared capacity),
`windows-x64`, `windows-x64-fast` (long jobs: only the fast Windows host, label
`denext-windows-x64-fast`; it shares `windows-x64`'s slots, and when that host's wait is past the
threshold the job goes to GitHub, never to the slow host), `windows-arm64`, `macos-arm64`, `macos-x64`, `linux-arm64` (Linux arm64
containers on the Mac host, variable `RUNNER_LINUX_ARM64`, label `denext-linux-arm64`; overflow `ubuntu-24.04-arm`, so a job
that needs GitHub's 22.04 ARM image on overflow writes `key=linux-arm64@ubuntu-22.04-arm`), `linux-arm64-desktop` (the Pi; pinned
jobs only). See `pick_runners.py` for the full rules; tests: `python3 -I pick_runners_test.py`.

Dry run (no API call), e.g. against the live value:

```sh
PICK_DRY_RUN=true PICK_JOBS="a=windows-x64 b=windows-x64" \
PICK_VARS="$(jq -n --arg h "$(gh variable get DENEXT_POOL_HEALTH --org Brainwires)" \
  '{DENEXT_POOL_HEALTH: $h, RUNNER_WINDOWS_X64: "[\"self-hosted\",\"denext-windows-x64\"]"}')" \
python3 -I actions/pick-runners/pick_runners.py
```
