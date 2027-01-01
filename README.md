# org-state

**The tbxkit org's GitHub repos, declared in OpenTofu.**

Same pattern as `hephaistos-rs/org-state`: flat `.tf` files at the repo
root (one per managed repository), OpenTofu + the `integrations/github`
provider, state in Cloudflare R2, state and plan encryption enforced. See
the vault note `10-repos/hephaistos-rs/org-state.md` for the full pattern
this was copied from, and what differs here.

## Scope of this PR

**Repositories only.** `headless.tf`, `sapling.tf`, `template.tf`,
`tbxkit.tf`, and `org-state.tf` (this repo manages itself) each declare a
`github_repository` + `github_branch_default`, adopted via `import`
blocks, matching live GitHub settings exactly. This PR changes nothing —
applying it should show only imports, `0 to add, 0 to change, 0 to
destroy`.

**Deliberately not managed yet:** members, teams, reviewers, and
`github_repository_ruleset` (branch protection). hephaistos-rs's pattern
computes required PR approvals from `teams.tf`/`reviewers.tf`, which don't
exist here yet — adding a ruleset without that would mean guessing a
review requirement. This is **PR 2**, not this one: it adds branch
protection to every repository and removes the `import` blocks (once
applied, state remembers what it created, so there's nothing left to
import).

## CI

`.github/workflows/tofu.yml`:

- **Every PR:** allowlist, `fmt` and `validate`. No credentials.
- **After merging to `main`:** `plan` runs with a read-only token and shows
  the result in the run summary. If there are changes, `apply` waits for
  Damian's approval and then applies exactly that plan.

The plan is not on the PR on purpose. Producing it needs the app's private
key, and a PR can change the workflow that would use it. Nothing changes on
GitHub until `apply` is approved, so read the plan there first.

`plan` fails if a `github_repository` would be destroyed or replaced. Do that
by hand, after review.

## Credentials

GitHub access goes through the `tbxkit` GitHub App (Administration: read and
write, all repositories). Each run gets its own token, valid for an hour at
most, so there is nothing to renew. The private key does not expire; if it
leaks, generate a new one in the app settings, delete the old one and update
both environments.

| Name | Where | What |
|---|---|---|
| `TBXKIT_APP_CLIENT_ID` | variable, `plan` and `apply` | Client ID of the app |
| `TBXKIT_APP_PRIVATE_KEY` | secret, `plan` and `apply` | Private key of the app |
| `TOFU_STATE_PASSPHRASE` | repo secret | Encrypts state and plan files. Keep a copy in a password manager, GitHub never shows it again |
| `R2_ENDPOINT` | repo secret | `https://<account-id>.r2.cloudflarestorage.com` |
| `R2_READ_*` | repo secrets | R2 token for the `tbxkit-tofu-state` bucket |
| `R2_WRITE_*` | secrets, `apply` | The same R2 token, see `backend.tf` |

**Lost the passphrase?** The state only holds imported settings, so it can be
rebuilt: set a new `TOFU_STATE_PASSPHRASE`, change `key` in `backend.tf` to a name
that isn't in use, and merge. The plan should show only imports and nothing to
add or destroy. Keep the `import` blocks for this.

Both environments only accept `main`; `apply` also needs approval. They were
created through the API and are not managed here. `scripts/bootstrap-secrets.ps1`
sets the R2 values.

## Follow-up (PR 2)

Once this PR is applied and the import blocks are removed:
- Add `members.tf`, `teams.tf`, `reviewers.tf` (tbxkit's own people and
  review requirements — none of hephaistos-rs's transfer).
- Add a `default-branch` `github_repository_ruleset` to every repository,
  computed from the above, same as hephaistos-rs.

## Adding a new repository later

Any new tbxkit repo Damian approves gets its own `<repo-name>.tf` file
here, following the same shape as the existing ones (see
`10-repos/hephaistos-rs/org-state.md` → "How a repo is added" for the
full checklist). New repos are only ever added with explicit permission —
this file doesn't create one speculatively.

## Lifecycle safety policy

Every `github_repository` resource sets:
```hcl
archive_on_destroy = true

lifecycle {
  prevent_destroy = true
}
```
Removing or renaming a resource block produces a blocked plan, not a
deletion — OpenTofu refuses to proceed.