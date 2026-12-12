---
description: Performs the initial code review of a PR and posts Approve / Changes Requested. For new reviews only (use /pr-verify to confirm fixes). In the `dev` / `dev-thorough` / `docs` workflows it is called as the standard review step after the PR is created.
name: review
---

# Review

A skill that performs the **initial code review** of a PR.
It evaluates design document consistency / code quality / test evidence / docs updates, and posts a formal
Approve / Changes Requested with `uv run kaji pr review`.

Write human-readable output in the output language: follow [_shared/output-language.md](../_shared/output-language.md).

> **Important**: This skill is for **new reviews** only. To confirm fixes (convergence check after `/pr-fix`),
> use `/pr-verify`. Mixing the two up keeps the review cycle from converging.

## When to use

| Timing | This skill |
|--------|-----------|
| Initial review right after PR creation (the review step of a workflow / standalone) | ✅ Required |
| Fix confirmation after `/pr-fix` | ❌ Use `/pr-verify` |
| Under `provider.type='github'` | ✅ Accepted (this skill is the standard initial review) |

**Position in the workflow**: i-pr → [PR creation] → **review** → (pr-fix → pr-verify) → close

## Input

### Via the harness (context variables)

| Variable | Type | Description |
|------|-----|------|
| `issue_id` | str | Normalized Issue ID |
| `issue_ref` | str | Human-readable Issue reference |
| `provider_type` | str | `github` (currently the only provider). Used for the Step 0 guard |
| `step_id` | str | Current step ID |

### Manual run (slash command)

```
$ARGUMENTS = <issue_id>
```

### Resolution rules

If the context variable `issue_id` exists, use it. Otherwise use the first argument of `$ARGUMENTS` as
`issue_id`. `pr_id` is looked up from `uv run kaji pr list --search` in Step 1
(same convention as pr-verify).

## Load prerequisite knowledge

Read the following documents with the Read tool before starting work.

1. **Change types and quality gates**: `docs/dev/change-types-and-gates.md`
2. **Testing convention**: `docs/dev/testing-convention.md`
3. **Coding convention**: `docs/reference/python-standards.md`

## Common rules

- [_shared/report-unrelated-issues.md](../_shared/report-unrelated-issues.md) — rules for reporting unrelated problems found during the work
- [_shared/rebuttal.md](../_shared/rebuttal.md) — format of the Remaining items included in a `RETRY` report (§ 1.2)

## Required / optional sources

Sources that **must be read** to issue the initial review decision (Approve / Changes Requested):

| Step | Source | Required/Optional |
|------|--------|-----------|
| Step 3a | `uv run kaji pr view [pr_id]` — PR title / description / state / linked Issue | **Required** |
| Step 3b | `git diff [git_remote]/[default_branch]...HEAD` — the diff under review itself | **Required** |
| Step 3c | `uv run kaji pr review-comments [pr_id]` — existing inline findings (avoid duplicate findings) | **Required** |
| Step 3d | `uv run kaji pr reviews [pr_id]` — history of past Approve / Changes Requested | Optional |
| Step 3e | `uv run kaji pr view [pr_id] --comments` — history of non-inline discussion | Optional |
| Step 4  | `make check` — quality gate (Changes Requested is inevitable on failure) | **Required** |

**A review decision without Step 3a / 3b / 3c / 4 is not allowed**. Step 3d / 3e are supporting information,
not the main input of the review.

## Steps

### Step 0: provider check

This skill is for forge providers only. First resolve `provider_type`; if it is not `github`,
**do not proceed to the following steps; output an ABORT verdict and end**.

1. **Resolve `provider_type`** (priority: harness injection → manual fallback):

   ```bash
   PROVIDER_TYPE="${provider_type:-$(uv run kaji config provider-type 2>/dev/null || true)}"
   ```

2. **Decide and output the verdict**:

   - `PROVIDER_TYPE` is `github` → proceed to Step 1
   - `PROVIDER_TYPE` is anything else → output an ABORT verdict (reason: `review could not resolve
     provider_type`, suggestion: `Add [provider] to .kaji/config.toml.`) and end

### Step 1: Resolve the PR

Resolve the related PR from the Issue number and fix `pr_id` / `pr_ref` (same shape as `pr-verify` Step 1).

```bash
PR_JSON=$(uv run kaji pr list --search "[issue_id]" --json number,title,headRefName --jq '.[0]')
pr_id=$(echo "$PR_JSON" | jq -r '.number')
pr_ref="#${pr_id}"
```

If not found, get the branch name from the `> **Branch**:` line of the Issue body, then:

```bash
PR_JSON=$(uv run kaji pr list --head "[branch_name]" --json number,title --jq '.[0]')
pr_id=$(echo "$PR_JSON" | jq -r '.number')
pr_ref="#${pr_id}"
```

If no PR is found on either path, output an ABORT verdict and end
(`reason`: `no open PR found for issue [issue_ref]`,
`suggestion`: `Create a PR via /i-pr [issue_id] first.`).

### Step 2: Resolve the worktree path

Follow the procedure in [_shared/worktree-resolve.md](../_shared/worktree-resolve.md) to get the absolute worktree path.
Run the following `git diff` / `make check` in `[worktree_dir]`.

### Step 3: Collect the review input

#### 3a. Get the PR overview (required)

```bash
uv run kaji pr view [pr_id]
```

Read the title / description / state / linked Issue and understand the purpose and scope of the PR.

#### 3b. Get the diff itself (required)

```bash
cd [worktree_dir] && git fetch [git_remote] [default_branch]
cd [worktree_dir] && git diff [git_remote]/[default_branch]...HEAD
```

The whole code diff under review. The main input for the decision. If the diff is large, check the main files
individually.

#### 3c. Get existing inline findings (required)

```bash
uv run kaji pr review-comments [pr_id]
```

Check the inline findings already made by other reviewers / sessions and **do not write the same finding
twice**. Even in a new review, do not override existing findings by others.

#### 3d. Existing review state (optional)

```bash
uv run kaji pr reviews [pr_id]
```

History of past Approve / Changes Requested. Supporting information to avoid reversing decisions or duplicate Approves.

#### 3e. Top-level comments (optional)

```bash
uv run kaji pr view [pr_id] --comments
```

History of non-inline discussion. In an initial review the diff (3b) is the center of the information, but follow
any policy already settled in the discussion.

### Step 4: Quality check

```bash
cd [worktree_dir] && source .venv/bin/activate && make check
```

If `make check` fails, the result is, as a rule, **Changes Requested**. Include the failure in the review
body.

### Step 5: Evaluate the review aspects

Inherit the review aspects of `issue-review-code`:

1. **Design document consistency**: does the diff match `draft/design/issue-[issue_id]-*.md`?
2. **Code quality**: naming / separation of responsibilities / removal of duplication / error handling
3. **Test evidence**: was the verification defined in the design document's "Test strategy" performed?
4. **Docs updates**: were the items marked "yes" in the design document's "Affected documents" updated?
5. **Scope mixing**: are there changes beyond the scope boundary of the design document?

Judge each aspect as ✅ / ⚠️ / ❌, and list the items with ❌ or ⚠️ as Must Fix / Should Fix.

### Step 6: Post the formal review

Depending on the decision, update the formal review state with `uv run kaji pr review`.

#### For Approve

```bash
uv run kaji pr review [pr_id] --approve --body-file - <<'EOF'
## Initial code review result

### Primary sources consulted

| Source | Result |
|--------|----------|
| `uv run kaji pr view [pr_id]` | ✅ PR purpose / scope checked |
| `git diff [git_remote]/[default_branch]...HEAD` | ✅ Full diff checked |
| `uv run kaji pr review-comments [pr_id]` | ✅ No existing inline findings / no duplicates |
| `make check` | ✅ PASS |

### Aspect evaluation

| Aspect | Result | Basis |
|------|------|------|
| Design document consistency | ✅ | (quote) |
| Code quality | ✅ | (quote) |
| Test evidence | ✅ | (quote) |
| Docs updates | ✅ | (quote) |
| Scope mixing | ✅ | (quote) |

### Decision

[x] Approve
[ ] Changes Requested

### Next step

Merge the PR and clean up with `/issue-close [issue_id]`.
EOF
```

#### For Changes Requested

```bash
uv run kaji pr review [pr_id] --request-changes --body-file - <<'EOF'
## Initial code review result

### Primary sources consulted

| Source | Result |
|--------|----------|
| `uv run kaji pr view [pr_id]` | ✅ |
| `git diff [git_remote]/[default_branch]...HEAD` | ✅ |
| `uv run kaji pr review-comments [pr_id]` | ✅ |
| `make check` | ✅ / ❌ |

### Aspect evaluation

| Aspect | Result | Basis |
|------|------|------|
| Design document consistency | ✅ / ⚠️ / ❌ | (quote) |
| Code quality | ✅ / ⚠️ / ❌ | (quote) |
| Test evidence | ✅ / ⚠️ / ❌ | (quote) |
| Docs updates | ✅ / ⚠️ / ❌ | (quote) |
| Scope mixing | ✅ / ⚠️ / ❌ | (quote) |

### Findings (Must Fix)

- [ ] **Finding 1**: (the specific fix) — basis: (primary source)

### Remaining items

<!-- Make each Must Fix item one `Finding N` row. For items raised as an inline comment, put that comment ID in the basis. `/pr-fix` takes only this table as input (_shared/rebuttal.md § 1.2) -->

| ID | Summary | Basis | Origin |
|----|------|------|------|
| Finding 1 | (the fix requested) | (path:line and commit SHA; inline comment ID) | `Initial` |

### Suggestions (Should Fix)

- (the specific fix)

### Decision

[ ] Approve
[x] Changes Requested

### Next step

Please address the findings with `/pr-fix [issue_id]`.
EOF
```

> **Rule compliance**: Do not write an auto-close hazard pattern (`Clos(e[sd]?|ing)` / `Fix(e[sd]|ing)?` /
> `Resolv(e[sd]?|ing)` / `Implement(s|ing|ed)?` directly followed by `#[0-9]`) in the body.
> Refer to findings uniformly as `Finding N` / `point N` / `Must Fix item N`
> ([`docs/dev/shared_skill_rules.md`](../../../docs/dev/shared_skill_rules.md) § auto close keyword avoidance rule).

### Step 7: Completion report

```
## Initial code review complete

| Item | Value |
|------|-----|
| PR | [pr_ref] |
| Issue | [issue_ref] |
| Decision | Approve / Changes Requested |

### Next step

- Approve: merge the PR and clean up with `/issue-close [issue_id]`
- Changes Requested: address the findings with `/pr-fix [issue_id]`
```

## Verdict output

After finishing, output the verdict in the following format **to stdout**.

```
---VERDICT---
status: PASS
reason: |
  Posted the initial review of the PR as Approve
evidence: |
  All aspects ✅, make check PASS, uv run kaji pr review --approve posted
suggestion: |
  Proceed to merge with /issue-close [issue_id]
---END_VERDICT---
```

### Status selection criteria

| status | Condition |
|--------|------|
| PASS | Approve posted |
| RETRY | Changes Requested posted (the signal to proceed to pr-fix) |
| ABORT | A fatal problem such as provider mismatch in Step 0 / no PR found in Step 1 |
