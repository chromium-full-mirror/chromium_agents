# Gerrit CLI Workflows (Public)

## 1. Change List Review Workflow

Execute these steps in chronological order to review a Change List (CL) when
provided with a link or ID:

1. **Query CL Metadata**: Retrieve CL details and verify its current status:
   ```bash
   vpython3 agents/shared/skills/gerrit-cli/scripts/gerrit_client_wrapper.py \
     changes \
     --host https://chromium-review.googlesource.com \
     --query "change:<id>"
   ```
2. **Fetch File Contents**: Retrieve the content of specific files modified in
   the CL (or use `--path /COMMIT_MSG` to inspect the commit message):
   ```bash
   vpython3 agents/shared/skills/gerrit-cli/scripts/gerrit_client_wrapper.py \
     content \
     --host https://chromium-review.googlesource.com \
     --project <project> \
     --change <change_id> --revision current --path <file_path>
   ```
3. **Analyze Local Modifications**: Inspect the fetched contents and local diffs
   for any logic or formatting issues.
4. **Add Draft Review Comment**: Create a draft comment containing the review
   findings and ask the user to review and post it in Gerrit (never publish
   comments directly with `addpatchsetcomment` if non-author humans are
   involved). Run one invocation per comment; the command's response is the
   created draft (no need to re-fetch to confirm):
   ```bash
   vpython3 agents/shared/skills/gerrit-cli/scripts/gerrit_client_wrapper.py \
     adddraftcomment \
     --host https://chromium-review.googlesource.com \
     --change <change_id> \
     --revision current \
     -m "Review findings: ..."
   ```
   - For file/line comments, add `--path <file_path>` and
     `--line <line_number>`.
   - Special paths:
     - `/PATCHSET_LEVEL`: Comment on the overall revision (the default if
       `--path` is omitted).
     - `/COMMIT_MSG`: Comment on the commit message. Because Gerrit prepends
       header lines (`Parent:`, `Author:`, etc.), take line numbers from
       `content --path /COMMIT_MSG` rather than counting lines in the local
       commit message.

## 2. Shepherding & Submission Workflow

Execute these steps in chronological order to approve and merge a Change List:

1. **Check Related Changes**: Retrieve the status of all related changes to
   ensure there are no unresolved blockers:
   ```bash
   vpython3 agents/shared/skills/gerrit-cli/scripts/gerrit_client_wrapper.py \
     relatedchanges \
     --host https://chromium-review.googlesource.com \
     --change <change_id> --revision current
   ```
2. **Vote on Review Labels**: Apply the required Code-Review approval vote:
   ```bash
   vpython3 agents/shared/skills/gerrit-cli/scripts/gerrit_client_wrapper.py \
     setlabel \
     --host https://chromium-review.googlesource.com \
     --change <change_id> \
     --label Code-Review 1
   ```
3. **Submit Change**: Merge the change once all CQ presubmits pass and all
   approval requirements are satisfied:
   ```bash
   vpython3 agents/shared/skills/gerrit-cli/scripts/gerrit_client_wrapper.py \
     submitchange \
     --host https://chromium-review.googlesource.com \
     --change <change_id>
   ```

## 3. Creating a Reland Workflow

To create a reland matching Gerrit's **Create Reland** button (so Patchset 1 is
identical to the original CL, retains `cherry_pick_of_change`, and avoids the
confusing `Revert` badge created by `POST /changes/<revert-cl>/revert`):

1. **Cherry-pick the original CL onto `main`**:
   ```bash
   vpython3 agents/shared/skills/gerrit-cli/scripts/gerrit_client_wrapper.py \
     rawapi \
     --host https://chromium-review.googlesource.com \
     --method POST \
     --path "/changes/<original_cl>/revisions/current/cherrypick" \
     --body '{"destination": "main", "message": "Reland \"<original subject>\"\n\nThis is a reland of commit <original_sha>\n\nOriginal change'\''s description:\n> ...\n\nBug: <bug>\n"}' \
     --json_file /tmp/reland.json
   ```
   Only fall back to `POST /changes/<revert_cl>/revert` if cherry-picking the
   original CL fails.
2. **Upload any reland fixes as Patchset 2**: Run `git fetch origin main`
   *after* creating Patchset 1 (so `origin/main` is not behind Patchset 1's
   parent on Gerrit's live `main`), associate your local branch with the
   returned `_number` (`git cl issue <reland_cl>`), verify
   `git log --oneline origin/main..HEAD` contains only your reland commit,
   upload the fix as Patchset 2 so reviewers can diff Patchset 1..2 for just the
   fix, and then update the description to explain what changed in the reland.
