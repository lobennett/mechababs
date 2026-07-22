<!--
docs/TODO.md — shared, low-friction feedback + wishlist for mechababs docs and UX.

This is a FRICTION LOG: the practice (from DevRel) of jotting every point of
friction or confusion the moment you hit it, so the rough spots become a
prioritized issue list instead of evaporating. Here it doubles as a fast-capture
scratchpad for a working session, so we can move through a lot of material without
stopping to file issues mid-flow. BE SLOPPY: the moment something's off or missing
— in the docs, or in how mechababs works — jot it here, half-formed, no
investigation. (In a Claude Code session, let your agent dump it.)

It is deliberately TEMPORARY. The real destination is filed con/mechababs GitHub
issues: we drain this into proper issues soon after the session, and the good notes
become real, tracked work. Don't let items rot here.

How to add an item (for you or your agent):
  - one quick bullet — what's off or wanted, and roughly where. Don't polish it.
  - both kinds welcome: doc feedback, and things that need solving.
  - just capture it; the issue-filing happens in the drain pass, not now.
  - a "— <name>" suffix is welcome so we know who to ask.

Committed to git so it's shared between us across sessions — an inbox to drain into
issues, not an archive.
-->

# mechababs — TODO / feedback inbox

- **Auto-generate `docs/reference.md`.** The CLI reference is hand-maintained,
  copied out of the README; it should be generated from the argparse definitions
  (and the pipeline/cluster YAML schema) so it can't drift from the code.

- **`datalad` is listed as a manual "On PATH" prereq but it's really a mechababs
  dependency** (installation.md). Bootstrap uses the venv's datalad (`VENV/bin/datalad`,
  brought by the mechababs pin), and the e2e driver venv installs it too — so unlike
  `git-annex` (a standalone binary you genuinely must install by hand), you don't hand-install
  datalad. The one exception is `tmp-repronim-container-shim.sh`, which runs *before* any venv
  exists and so needs datalad ambient. Maybe: drop datalad from the PATH list and note it's
  only needed ambient for the pre-bootstrap shim (or reorder so the shim can use a venv's
  datalad). — Logan

- **Sherlock: the group `datalad` module needs `python/3.12.1` loaded for its libpython.**
  Fresh login shell: `datalad`/`datalad-installer` die with `libpython3.12.so.1.0: cannot open
  shared object file` until `ml load python/3.12.1`. (russpold `datalad-uv-module`.) Login-node
  friction hit during setup; not a mechababs bug, but a Sherlock-profile setup note. — Logan

- **BLOCKER — bootstrap's isolated campaign venv can't build on a CentOS 7 (glibc 2.17)
  login node like Sherlock.** `run_on_cluster.sh` / `conftest.py` assume "a real cluster
  leaves MECHABABS_E2E_SYSTEM_SITE_PACKAGES unset and builds prod's isolated venv" — true
  only if the node's glibc is new enough for modern wheels. On Sherlock's login node uv had
  to compile scipy / scikit-learn / scikit-image / pillow **from source** (their current
  versions — pulled by `babs → niworkflows 1.14.4 → scikit-image 0.26.0 → pillow 12.3.0` —
  publish only `manylinux_2_28` wheels; glibc 2.17 is too old), and pillow's source build
  died on missing libjpeg headers. The e2e's whole reason for the container rung (CentOS7
  can't build new wheels) applies to Sherlock's login node too. Options to resolve: (a)
  document a CentOS-7-cluster path (`--system-site-packages` onto a base env that already
  has the scientific stack as binaries — a Sherlock py-* module stack or conda); (b) resolver
  constraints to glibc-2.17-wheel versions; (c) run the campaign on a container/newer-OS
  node. Needs a decision — parity vs. effort. Also: the failed run compiled heavy packages
  ON THE LOGIN NODE (SRC forbids this) — the setup should build on a compute node
  (sh_dev/salloc) regardless. — Logan

- **e2e test bug (general, upstreamable): `test_full_run` hardcoded the output-RIA
  branch as `master`.** `test_runs.py` listed the merged derivative with `git ls-tree
  ... master`, but the RIA repo's default branch follows `init.defaultBranch` — modern
  git (and this box) default to `main` — so the assertion failed with git exit 128 even
  though scaffold→submit→job→merge all succeeded and the derivative landed. Fixed to query
  `HEAD` (branch-agnostic). NOT Sherlock-specific — send this one upstream. — Logan

- **babs jobs need git >= 2.25 (`git sparse-checkout`) on the compute node; CentOS 7
  system git is 1.8.** The babs participant job runs `git sparse-checkout init --cone`;
  on a compute node with only CentOS 7's system git (1.8.3.1) it dies with "sparse-checkout
  is not a git command" and the job fails. The cluster profile must put a modern git on the
  job PATH — the login-node `git/2.45.1` module doesn't reach the job. On Sherlock we route
  both git and git-annex through the conda-forge base env (git 2.55) the venv is built on.
  Worth a general note in installation.md / the tutorial: "compute nodes need a modern git on
  PATH," since old-OS clusters won't by default. — Logan

- **No cluster-axis lever for SLURM partition (concrete Sherlock hit; this is #3 /
  config-composition-axes).** Sherlock (Stanford SRC) mandates `-p` on every job, but
  partition lives only in each pipeline's `cluster_resources.customized_text`, not the
  cluster profile. Can't set it once per cluster; hardcoding in the *shared* simbids
  pipeline is cross-cluster-unsafe — `normal` (Sherlock default) is not `cpu` (Unity
  default), so a shared `-p normal` would break Unity's e2e. Worked around fork-locally
  by adding `#SBATCH --partition=normal` to both SimBIDS pipelines (marked "do not send
  upstream"). Real fix = move partition to the cluster axis. — Logan

- **Stale "set BABS_SPEC until babs#387 lands" note.** `run_on_cluster.sh` (prereqs
  comment) and `CONTRIBUTORS.md` say to point `BABS_SPEC` at a branch with `babs status
  --json` until PennLINC/babs#387 is in main. That issue is now **closed** and babs `main`
  already exposes `--json` (`babs/cli.py`), so the default `PennLINC/babs@main` bootstrap
  ref suffices — drop the "BABS_SPEC required" framing from both. — Logan

- **Campaign-native cluster validation — drop the e2e env-var setup.** Validating a
  cluster today means `pip install -e '.[test]'`, `export MECHABABS_E2E_WORKDIR=...`,
  `export BABS_SPEC=...`, unset site-packages, and running pytest from a repo
  checkout. Since a user bootstraps a campaign first anyway, make it a campaign
  operation instead — e.g. `mechababs test-cluster --cluster your-site.yaml` run from
  the campaign venv. The campaign already carries the pinned babs (no `BABS_SPEC`),
  the isolated venv (no pip install / no site-packages flag), the vendored test
  suite (`code/mechababs/tests/e2e`), and a natural workdir (no
  `MECHABABS_E2E_WORKDIR`). Only the one-time container shim would remain.
