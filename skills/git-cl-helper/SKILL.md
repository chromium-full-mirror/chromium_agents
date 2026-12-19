---
name: git-cl-helper
description: Use this skill for the Chromium Gerrit CL workflow with Git - committing changes, uploading CLs, triggering try jobs, waiting for CQ dry runs, and polling presubmit results.
---

# Git CL Helper Skill

This skill assists with the full Chromium Gerrit CL workflow with Git. It
enables creating commits, uploading CLs with various options, starting try jobs,
and polling presubmit results to verify local changes.

## Prerequisites

- **Git**: This skill uses [Git](https://git-scm.com/) to manage changes. Ensure
  that Git is properly configured for your development environment.
- **depot_tools**: The required tools (`git cl`, `bb`, and `vpython3`) are part
  of
  [depot_tools](https://www.chromium.org/developers/how-tos/install-depot-tools/).
  If any tools are missing, ask the user to configure depot_tools in the `PATH`.

## Usage

### Creating a Commit

Before uploading a CL, you must commit your local changes. Follow these steps to
create a commit:

1. **Ensure branch upstream is set**: The `git cl` tools rely on an upstream
   branch being set (e.g. `git branch --set-upstream-to=origin/main`).
2. **Stage changes**: Use `git add <files>` to stage the files you want to
   include in the commit.
   - Use `git add -u` to stage all modified files that are already tracked.
3. **Create commit**: Use `git commit` to create a commit.
   - It is recommended to use `git commit -m "Commit message"` to specify the
     message directly.
   - The first line should be a short summary (up to 72 characters).

Example:

```bash
git add chrome/browser/ui/views/tabs/tab.cc
git commit -m "Fix layout issue in tab"
```

### Uploading a CL

To upload a CL, use `git cl upload`. You should choose appropriate options based
on your task requirements. Here are some common and useful options to make the
process more granular and flexible:

- **Basic upload**: `git cl upload` Use this to upload the current branch as a
  CL.

- **CQ dry run**: `git cl upload -d` or `git cl upload --cq-dry-run` Use this to
  upload the CL and immediately trigger a CQ dry run.

  > [!IMPORTANT] **Do NOT use `-d` or `--cq-dry-run` by default.** Only use them
  > if the user explicitly requests a dry run. If you want to upload the CL
  > *without* triggering any trybots, simply use `git cl upload` without these
  > flags.

- **Resolve presubmit failures**: `git cl upload` may fail if there are
  presubmit check errors. Resolve these before attempting to upload again.
  Follow instructions for how to fix the patch if there are errors.

  For formatting errors, run `git cl format` to automatically apply Chromium
  style formatting to your changes, then amend your CL.

> [!IMPORTANT] **Format Before Uploading**: Always run `git cl format` before
> uploading. If it makes any changes, commit them before proceeding with the
> upload.

- **Skip hooks**: `git cl upload --bypass-hooks` Use this to bypass pre-upload
  hooks. Use this only when necessary (e.g., when hooks are failing due to known
  issues and you need to upload anyway).

- **Set patchset title**: Use `git cl upload -t "Short summary"` (or
  `--title="..."`) to set a short description for the patchset in Gerrit. This
  is used to summarize the changes in this specific patchset (e.g., "Address
  reviewer comments" or "Fix lint errors"). It is typically used for subsequent
  uploads after the initial one to help reviewers track changes. **Using `-t`
  (or `-T`) also avoids interactive prompts that can hang the agent.**

- **Skip Title Prompt**: Use `git cl upload -T` to skip the interactive title
  prompt and use the most recent commit message as the title of the patchset.
  **Use this if you do not need a custom title and want to avoid interactive
  prompts.**

- **Set or update CL description**:

  - **Initial upload**: `git cl upload` automatically uses the git commit
    description (do not pass `--title`). Alternatively the commit message can be
    set like so: `git cl upload --commit-description="Detailed description"`.
  - **Existing CL**: The git commit is not used when uploading new patchsets to
    Gerrit; the description must be explicitly updated. Run
    `git cl description -n +` to set the Gerrit description from the latest git
    commit.

- **Add Reviewers**: `git cl upload -r "reviewer@chromium.org"` Use this to add
  reviewers when uploading the CL. You can specify this flag multiple times.

- **Squash commits**: `git cl upload --squash` Use this to squash multiple local
  commits into a single CL.

- **Skip Editor with `GIT_EDITOR=true`**: Setting `GIT_EDITOR=true` before the
  command helps skip the interactive description editing step, which might
  otherwise hang if no TTY is available or if an editor is not configured.

You should select the minimal set of flags necessary for your task. For a full
list of options, you can run `git cl upload --help`.

### Relanding a Change

When relanding a reverted CL, follow Chromium's two-patchset reland practice
(`docs/contributing.md` — "Relanding a change") so reviewers can diff Patchset 1
against Patchset 2 to inspect only the reland fix:

1. **Create Patchset 1 as an exact copy of the original CL**: Prefer Gerrit's
   **Create Reland** workflow — where the pure reland is Patchset 1 — rather
   than uploading the original change and fix squashed into Patchset 1, and
   rather than reverting the revert CL (which adds a confusing `Revert` badge in
   Gerrit).
2. **Associate your local branch with the reland CL**: Run
   `git fetch origin main` *after* creating Patchset 1 so the local
   `origin/main` tracking ref is at or ahead of Patchset 1's parent
   (`FETCH_HEAD^`) — otherwise `git cl upload --squash` will diff against a
   stale `origin/main` and fold intervening upstream commits into Patchset 2.
   Rebase your branch onto Patchset 1's parent (or `origin/main`), verify
   `git log --oneline origin/main..HEAD` lists only your reland commit, and link
   the branch with `git cl issue <reland_cl_number>`.
3. **Upload the fix as Patchset 2, then update the description**: Upload the fix
   first with `git cl upload -t "<fix summary>"` (adding `-d` only if explicitly
   requested) so the code changes land on Patchset 2, then update the Gerrit
   description (`git cl description -n -`, which creates a new patchset) to
   summarize what changed to make relanding safe.

### Starting Try Jobs

After uploading a CL, you can manually start try jobs to verify your changes.
This is useful if you need to run specific bots or if they are not started
automatically when uploading the CL.

- **Start all default dry run try jobs**: `git cl try` Use this to trigger the
  default set of try jobs for the CL. This is equivalent to triggering a CQ Dry
  Run.

- **Start specific try job**: `git cl try -b <builder_name>` Use this to start a
  try job on a specific builder. You must specify the builder name. You can use
  this flag multiple times to trigger multiple builders.

- **Specify bucket**: `git cl try -B <bucket_name> -b <builder_name>` Use this
  to specify the bucket if it is not the default (usually `luci.chromium.try`).

Example:

```bash
git cl try -b linux-rel -b win-rel
```

#### Forcing Skipped (`ci_only`) Test Suites on Trybots

If a trybot finishes with `SUCCESS` without running the target test suite:

- **GN Analyze Skip**: If the CL only modifies documentation or files outside
  the test binary's build graph, GN `analyze` skips compiling and running the
  suite. Ensure the CL modifies a relevant source, test, or `BUILD.gn` file.
- **`ci_only` Test Suite**: Many heavy or specialized test suites in
  `chromium/src` (`testing/buildbot/*.json` or
  `infra/config/generated/builders/*/*/targets/*.json`) set `"ci_only": true`,
  causing trybots to skip them by default unless overridden by a CL description
  footer.

To force trybots to run `ci_only` suites, add the `Include-Ci-Only-Tests` git
footer to the **last paragraph** of the Gerrit CL description (alongside `Bug:`
and `Change-Id:`, with no blank lines separating the trailers) and re-trigger
the trybot. The builder qualifier before `|` uses the mirrored CI
`<ci_builder_group>:<ci_builder_name>` (not the Buildbucket try bucket), or `*`
as a wildcard:

```text
Include-Ci-Only-Tests: <ci_builder_group>:<ci_builder_name>|<test_target_name>
# Example for a specific mirrored CI builder and suite:
Include-Ci-Only-Tests: chromium.android:android-14-arm64-rel|chrome_public_test_apk
# Or wildcard all builders for a specific suite:
Include-Ci-Only-Tests: *|<test_target_name>
```

First fetch the current remote Gerrit CL description (`git cl description -d`)
so you do not overwrite reviewer edits or existing trailers, then update it
non-interactively via stdin before re-running `git cl try`:

```bash
# Inspect current remote Gerrit CL description:
git cl description -d

# Update remote Gerrit CL description via stdin:
cat << 'EOF' | git cl description -n -
<Existing Title and Body>

Bug: <bug_id>
Include-Ci-Only-Tests: *|<test_target_name>
Change-Id: I...
EOF
```

### Polling Status

To poll the presubmit status of a CL, use the provided Python script
`agents/shared/skills/git-cl-helper/scripts/git_cl_helper.py`. Example usage:
`vpython3 agents/shared/skills/git-cl-helper/scripts/git_cl_helper.py poll --gerrit_url <GERRIT_URL>`

The `GERRIT_URL` can be obtained either from the upload step above, or by
running the `git cl web --print-only` command locally. It needs to be a valid
URL such as `https://crrev.com/c/1234567` or
`https://chromium-review.googlesource.com/1234567`.

This will print the status (e.g., `STATUS: passed`, `STATUS: failed`,
`STATUS: running`) and high-level error logs if any presubmit build failed,
fetched via `bb get`. To investigate failing trybots or test results in detail,
load the `luci` skill if available; otherwise use the `luci-test-results` and
`buildbucket` skills (or `bb` and `rdb` from `depot_tools`).

### Waiting for a CQ Dry Run

To wait for a CQ dry run to finish, run
`vpython3 tools/gerrit/wait_for_cq_dryrun.py` in the foreground (not `--bg`). It
exits non-zero if any builder failed, in which case investigate the failing
tryjobs using the `luci` skill if available, or the `luci-test-results` and
`buildbucket` skills (or `bb` and `rdb`) as above. It triggers a dry run if none
is active.

### Getting and Replying to Comments

Use the `gerrit-cli` skill to read CL feedback; `git cl comments` omits
automated Gerrit findings.

- **Reply to a comment**:
  `git cl comments --reply-to <UUID> -a "Your reply message"` Use this to create
  a draft response to an existing comment.

> [!CAUTION] **NEVER** publish comments or directly reply (e.g. with `--publish`
> or without `--reply-to`) if non-author human reviewers have commented on the
> CL. Using an agent to autonomously reply to a human is a violation of
> Chromium's code of conduct. Instead, only create draft comments and ask the
> user to review and post them.
