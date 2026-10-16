Complete reference for all configuration options.

## File Structure

Configuration lives in the directory you pass as `config_path`:

```text
config/
├── config.yml              # Organization and global settings (single file, required)
├── repository/             # Repository definitions (required by the validator)
│   ├── *.yml
│   └── <subdir>/*.yml      # One level of subdirectories, always loaded
├── group/                  # Configuration groups (required by the validator)
│   └── *.yml
├── ruleset/                # Ruleset definitions (required by the validator)
│   └── *.yml
├── webhook/                # Webhook definitions (optional)
├── team/                   # Team definitions (optional)
├── branch-protection/      # Branch protection definitions (optional)
└── membership/             # Organization membership (optional)
```

### Directory Loading Behavior

- All `.yml` files directly within each directory are loaded and merged in alphabetical order
- `config/repository/` also loads `.yml` files from immediate subdirectories. Subdirectories are organizational only —
  every file is always loaded
- A file that contains only comments and blank lines is ignored
- `scripts/validate-config.py` fails when `config.yml`, `group/`, `repository/`, or `ruleset/` is missing. `webhook/`,
  `team/`, `branch-protection/`, and `membership/` are optional

### Important: Shallow Merge Warning

When the same key (repository, group, ruleset, branch protection, or member name) appears in multiple files, **the entire
definition from the later file replaces the earlier one**. This is a shallow merge.

```yaml
# config/repository/a-frontend.yml
my-repo:
  description: "My repository"
  visibility: public
  topics:
    - frontend
```

```yaml
# config/repository/b-backend.yml
my-repo:
  description: "Updated description"
  has_wiki: true
```

**Result:** `my-repo` only has `description` and `has_wiki` from `b-backend.yml`. The `visibility` and `topics` from
`a-frontend.yml` are lost.

Terraform reports these collisions in the `duplicate_key_warnings` output. Duplicate top-level team slugs across
`config/team/` files fail the plan outright.

**Best practice:** define each entity in only one file. Use file organization for logical grouping, not for splitting a
single entity's configuration.

## config.yml

Organization-level settings.

```yaml
# Required: GitHub organization or username
organization: your-org-name

# Optional: GitHub subscription tier (default: free)
# Options: free, pro, team, enterprise
subscription: free

# Optional: false for a personal account (default: true)
is_organization: true
```

| Key               | Type   | Default  | Description                                                                                                                              |
| ----------------- | ------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `organization`    | string | required | GitHub organization name or username                                                                                                     |
| `subscription`    | string | `free`   | `free`, `pro`, `team`, or `enterprise`                                                                                                   |
| `is_organization` | bool   | `true`   | `false` for a personal account. Disables teams, membership, org rulesets, org webhooks, org settings, org Actions, and security managers |
| `settings`        | map    | none     | Organization settings. See [Organization Settings](#organization-settings)                                                               |
| `actions`         | map    | none     | Organization Actions policy. See [GitHub Actions](#github-actions)                                                                       |
| `org_webhooks`    | list   | `[]`     | Names of webhooks from `config/webhook/` to create at the organization level                                                             |
| `security`        | map    | none     | Security manager teams. See [Security Managers](#security-managers)                                                                      |
| `defaults`        | map    | none     | Shipped as an example, but **not read by Terraform**. Use groups for shared defaults                                                     |

The provider `owner` in your `main.tf` must match `organization`. See [[Using-as-a-Module]].

## config/group/ Directory

Named configuration groups that repositories inherit from. Each `.yml` file defines one or more groups.

```yaml
# config/group/oss.yml
oss:
  visibility: public
  has_issues: true
  topics:
    - open-source
  teams:
    community: push
  rulesets:
    - oss-main-protection
  branch_protections:
    - main-protection
  webhooks:
    - slack-notify
  actions:
    allowed_actions: selected
```

A group accepts any [repository setting](#repository-settings) except `description` and `groups`.

### Group and Repository Keys

Only the keys listed under [Repository Settings](#repository-settings) are read. Any other key is silently ignored by
Terraform, and `scripts/validate-config.py` reports it as a warning (an error with `--strict`).

Linear history is branch-level only: there is no `require_linear_history` group or repository key. Use a
`required_linear_history` rule in a ruleset, or `required_linear_history: true` in a branch protection.

### Merge Behavior

When a repository uses multiple groups, groups are applied in the order listed, then the repository's own values are
applied last:

| Setting Type                                  | Behavior                                                                                                                                          |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Single values (`visibility`, `has_wiki`, ...) | Repository overrides groups; later groups override earlier ones                                                                                   |
| `topics`                                      | Merged and deduplicated                                                                                                                           |
| `teams`                                       | Merged by team slug; later groups and the repository override                                                                                     |
| `collaborators`                               | Merged by username; later groups and the repository override                                                                                      |
| `rulesets`                                    | Collected from all groups and the repository, merged by ruleset name                                                                              |
| `branch_protections`                          | Collected from all groups and the repository, merged by name                                                                                      |
| `webhooks`                                    | Merged by webhook name; later groups and the repository override                                                                                  |
| `actions`                                     | Scalars (`enabled`, `allowed_actions`, ...) use the repository, then the last group that sets them; `patterns_allowed` is merged and deduplicated |

For a single value the resolution order is: repository value, then the last group that sets it, then the built-in
fallback shown in the table below. The `defaults:` block in `config.yml` is not part of that chain.

```yaml
# config/group/base.yml
base:
  topics: ["managed"]
  teams:
    devops: admin
```

```yaml
# config/group/oss.yml
oss:
  topics: ["open-source"]
  teams:
    community: push
```

```yaml
# config/repository/my-repo.yml
my-repo:
  description: "My repo"
  groups: ["base", "oss"]
  # Results in:
  # topics: ["managed", "open-source"]
  # teams: {devops: admin, community: push}
```

## config/repository/ Directory

Individual repository definitions. Each `.yml` file defines one or more repositories. The top-level key is the repository
name.

```yaml
# config/repository/frontend.yml
repository-name:
  # Required
  description: "Repository description"
  groups: ["group1", "group2"]

  # Optional: override any setting from groups
  visibility: public
  has_wiki: true

  # Optional: additional topics (merged with groups)
  topics:
    - extra-topic

  # Optional: additional teams (merged with groups)
  teams:
    team-slug: push

  # Optional: additional rulesets, branch protections, webhooks
  rulesets:
    - custom-ruleset
  branch_protections:
    - main-protection
  webhooks:
    - slack-notify
```

`description` and `groups` are required. Every group named in `groups` must exist.

## Repository Settings

All settings that can be set in a group or a repository:

| Setting                       | Type   | Default   | Description                                                       |
| ----------------------------- | ------ | --------- | ----------------------------------------------------------------- |
| `visibility`                  | string | `private` | `public`, `private`, or `internal` (`internal` needs Enterprise)  |
| `has_wiki`                    | bool   | `false`   | Enable wiki                                                       |
| `has_issues`                  | bool   | `false`   | Enable issues                                                     |
| `has_projects`                | bool   | `false`   | Enable projects                                                   |
| `has_discussions`             | bool   | `false`   | Enable discussions                                                |
| `allow_merge_commit`          | bool   | `true`    | Allow merge commits                                               |
| `allow_squash_merge`          | bool   | `true`    | Allow squash merges                                               |
| `allow_rebase_merge`          | bool   | `true`    | Allow rebase merges                                               |
| `allow_auto_merge`            | bool   | `false`   | Enable auto-merge                                                 |
| `allow_update_branch`         | bool   | `false`   | Suggest updating PR branches                                      |
| `delete_branch_on_merge`      | bool   | `false`   | Auto-delete head branches                                         |
| `web_commit_signoff_required` | bool   | `false`   | Require signoff on web commits                                    |
| `vulnerability_alerts`        | bool   | `true`    | Enable security alerts for vulnerable dependencies                |
| `homepage_url`                | string | `null`    | Project homepage URL                                              |
| `license_template`            | string | `null`    | License template (e.g., `mit`, `apache-2.0`)                      |
| `topics`                      | list   | `[]`      | Repository topics                                                 |
| `teams`                       | map    | `{}`      | Team slug to permission                                           |
| `collaborators`               | map    | `{}`      | Username to permission                                            |
| `rulesets`                    | list   | `[]`      | Ruleset names or template references                              |
| `branch_protections`          | list   | `[]`      | Branch protection names                                           |
| `webhooks`                    | list   | `[]`      | Webhook names or inline definitions                               |
| `actions`                     | map    | none      | GitHub Actions permissions. See [GitHub Actions](#github-actions) |

### Team and Collaborator Permissions

| Permission | Description              |
| ---------- | ------------------------ |
| `pull`     | Read access              |
| `triage`   | Read + manage issues/PRs |
| `push`     | Read + write             |
| `maintain` | Push + manage (no admin) |
| `admin`    | Full access              |

### Removing a Repository

Repositories removed from configuration are **archived**, not deleted, because the module's `archive_on_destroy` input
defaults to `true`. See [[Troubleshooting]] for how to delete one permanently.

## config/ruleset/ Directory

Reusable ruleset definitions. Each `.yml` file defines one or more rulesets. There are two kinds:

- **Repository rulesets** (no `scope`, or `scope: repository`) are assigned to repositories through `rulesets:` in groups
  and repositories.
- **Organization rulesets** (`scope: organization`) apply across the organization. See
  [Organization Rulesets](#organization-rulesets).

```yaml
# config/ruleset/branch-protection.yml
ruleset-name:
  target: branch        # branch or tag
  enforcement: active   # active, evaluate, or disabled

  conditions:
    ref_name:
      include:
        - "~DEFAULT_BRANCH"  # Special: default branch
        - "refs/heads/release/*"
      exclude:
        - "refs/heads/dev/*"

  # Optional: bypass actors
  bypass_actors:
    - actor_id: 12345
      actor_type: Team      # Team, OrganizationAdmin, RepositoryRole, Integration
      bypass_mode: always   # always (default) or pull_request

  rules:
    - type: deletion
    - type: non_fast_forward
    - type: required_linear_history
    - type: required_signatures
    - type: pull_request
      parameters:
        required_approving_review_count: 1
        dismiss_stale_reviews_on_push: true
```

`target`, `enforcement`, `conditions`, and `rules` are required. Ruleset names that start with `tpl-` are generated for
templates (see below).

Rulesets are skipped, with an entry in the `subscription_warnings` output, for private repositories on the `free` tier.

### Default Rulesets

`config/ruleset/default-rulesets.yml` ships these rulesets. All of them can be assigned by name, and the first two are
also templates:

| Name                        | Target                        | Summary                                                                                                         |
| --------------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `strict-main`               | default branch                | Prevent deletion and force push, linear history, 2 approvals, code owner review                                 |
| `relaxed-devel`             | `refs/heads/devel`            | Prevent deletion and force push, 1 approval                                                                     |
| `oss-main-protection`       | default branch                | Prevent deletion and force push, linear history, 1 approval                                                     |
| `oss-main-bypass`           | default branch                | Like `oss-main-protection` plus signed commits, code owner review, and bypass actors (repository roles 2 and 5) |
| `internal-main-protection`  | default branch                | Prevent deletion and force push, linear history, no PR requirement                                              |
| `release-branch-protection` | `release/*`, `v*` branches    | Prevent deletion and force push, linear history, 2 approvals, code owner review, last-push approval             |
| `dev-branch-protection`     | `dev/*`, `feature/*` branches | Prevent force push, `evaluate` mode (reports, does not block)                                                   |
| `tag-protection`            | `refs/tags/v*`                | Prevent deletion and updates                                                                                    |
| `commit-message-convention` | default branch                | Require Conventional Commits messages                                                                           |
| `require-ci-checks`         | default branch                | Require `ci/build` and `ci/test` status checks                                                                  |

### Ruleset Templates

A template is a ruleset referenced with `template:` instead of a plain name, optionally with overrides.

```yaml
# config/repository/my-repo.yml
my-app:
  description: "My Application"
  groups: []
  rulesets:
    - template: strict-main        # Use template as-is
    - template: relaxed-devel      # Use another template
    - my-custom-ruleset            # Mix with direct ruleset references
```

> **Important:** Terraform only loads templates from `config/ruleset/default-rulesets.yml`. A ruleset defined in any other
> file can be assigned by name but cannot be used with `template:`. Add your own templates to that file.

Each template entry becomes a ruleset named `tpl-<template>-<index>` on the repository (for example
`tpl-strict-main-0`), where the index is the entry's position in the combined list from the repository's groups and the
repository itself.

#### Template Overrides

Provide any top-level field to override it. An override replaces the whole field, so providing `rules` replaces all of the
template's rules:

```yaml
rulesets:
  - template: strict-main
    enforcement: disabled          # Override enforcement level
    conditions:                    # Override branch targeting
      ref_name:
        include:
          - "refs/heads/main"
          - "refs/heads/production"
    rules:                         # Replaces ALL rules from the template
      - type: deletion
      - type: pull_request
        parameters:
          required_approving_review_count: 3
          dismiss_stale_reviews_on_push: true
```

### Available Rule Types

| Rule Type                     | Description                                    | Has Parameters |
| ----------------------------- | ---------------------------------------------- | -------------- |
| `deletion`                    | Prevent deletion                               | No             |
| `non_fast_forward`            | Prevent force push                             | No             |
| `required_linear_history`     | Require linear history                         | No             |
| `required_signatures`         | Require signed commits                         | No             |
| `creation`                    | Control creation                               | No             |
| `update`                      | Control updates                                | No             |
| `pull_request`                | Require PR reviews                             | Yes            |
| `required_status_checks`      | Require CI checks                              | Yes            |
| `required_deployments`        | Require deployments (repository rulesets only) | Yes            |
| `branch_name_pattern`         | Branch naming rules                            | Yes            |
| `commit_message_pattern`      | Commit message rules                           | Yes            |
| `commit_author_email_pattern` | Author email rules                             | Yes            |
| `committer_email_pattern`     | Committer email rules                          | Yes            |

### Pull Request Parameters

```yaml
- type: pull_request
  parameters:
    required_approving_review_count: 1      # default: 1
    dismiss_stale_reviews_on_push: false    # default: false
    require_code_owner_review: false        # default: false
    require_last_push_approval: false       # default: false
    required_review_thread_resolution: false  # default: false
    required_reviewers: []                  # optional, see below
```

#### Required Reviewers

Require approval from specific teams for files matching patterns. This is a beta GitHub feature.

```yaml
- type: pull_request
  parameters:
    required_approving_review_count: 1
    required_reviewers:
      - reviewer:
          slug: security-team   # exactly one of slug or id
          type: Team            # optional, only Team is supported
        file_patterns: ["*.tf", "security/**"]
        minimum_approvals: 1    # 0 = requested for review, not required
```

- Set exactly one of `slug` or `id` (numeric team ID) on each `reviewer`
- A `slug` that matches a team in `config/team/` resolves to the managed team. Any other slug is looked up on GitHub, and
  the plan fails if the team does not exist
- The reviewing team needs write access to the repository
- Up to 15 entries; `minimum_approvals` is validated as 0 to 10
- Personal accounts have no teams, so this does not apply there

### Status Checks Parameters

```yaml
- type: required_status_checks
  parameters:
    strict_required_status_checks_policy: false
    do_not_enforce_on_create: false   # Allow creating a branch even if a check would otherwise block it
    required_checks:
      - context: "ci/build"
        integration_id: 12345  # Optional
```

### Required Deployments Parameters

Repository rulesets only.

```yaml
- type: required_deployments
  parameters:
    required_deployment_environments: ["staging"]
```

### Pattern Parameters

Used by `branch_name_pattern`, `commit_message_pattern`, `commit_author_email_pattern`, and `committer_email_pattern`:

```yaml
- type: commit_message_pattern
  parameters:
    operator: regex  # starts_with (default), ends_with, contains, regex
    pattern: "^(feat|fix|docs):"
    name: "Conventional Commits"
    negate: false
```

### Organization Rulesets

Organization rulesets apply across repositories, filtered by `repository_name` patterns. Add `scope: organization`:

```yaml
# config/ruleset/org-rulesets.yml
org-main-protection:
  scope: organization          # Required: marks this as an org-level ruleset
  target: branch
  enforcement: active
  conditions:
    ref_name:
      include:
        - "~DEFAULT_BRANCH"
      exclude: []
    repository_name:           # Optional (default: include "*", exclude nothing)
      include:
        - "*"
      exclude:
        - "sandbox-*"
  bypass_actors:
    - actor_type: RepositoryRole
      actor_id: 5
      bypass_mode: always
  rules:
    - type: deletion
    - type: non_fast_forward
    - type: pull_request
      parameters:
        required_approving_review_count: 1
        dismiss_stale_reviews_on_push: true
```

- Requires `subscription: team` or `enterprise` and `is_organization: true`. Otherwise every organization ruleset is skipped
  and listed in the `skipped_org_rulesets` output
- They cannot be assigned through `rulesets:` in a group or repository. The validator reports an error if you try
- They support every rule type except `required_deployments`

## config/branch-protection/ Directory

Classic branch protection rules, defined by name and assigned through `branch_protections:` in groups and repositories.
Only `pattern` is required. Omit a sub-block to leave that feature unconfigured.

```yaml
# config/branch-protection/main.yml
main-protection:
  pattern: "main"
  enforce_admins: false
  allows_deletions: false
  allows_force_pushes: false
  lock_branch: false
  require_conversation_resolution: true
  require_signed_commits: false
  required_linear_history: false
  required_pull_request_reviews:
    required_approving_review_count: 1
    dismiss_stale_reviews: true
    require_code_owner_reviews: false
    require_last_push_approval: false
    restrict_dismissals: false
    dismissal_restrictions:        # optional
      users: ["/alice"]
      teams: ["your-org/team-slug"]
      apps: []
    pull_request_bypassers:        # optional, same shape
      teams: ["your-org/team-slug"]
  required_status_checks:
    strict: true
    contexts:
      - "ci/build"
  restrict_pushes:
    blocks_creations: false
    push_allowances:               # same shape as dismissal_restrictions
      teams: ["your-org/release-team"]
```

Actor format for `dismissal_restrictions`, `pull_request_bypassers`, and `push_allowances`:

| Actor   | Format                        |
| ------- | ----------------------------- |
| `users` | `"/username"` (leading slash) |
| `teams` | `"org-name/team-slug"`        |
| `apps`  | The app's node ID             |

Branch protections are skipped on **private** repositories on the `free` tier (listed in `skipped_branch_protections`).
Renaming a protection recreates it. The shipped `main-protection` and `strict-main-protection` are examples.

## config/webhook/ Directory

Webhook definitions. Define them here and reference them by name in groups or repositories.

### Webhook Definition

```yaml
# config/webhook/ci.yml
jenkins-ci:
  url: https://jenkins.example.com/github-webhook/
  content_type: json         # Optional: json (default) or form
  secret: env:JENKINS_SECRET # Optional: resolved from the webhook_secrets variable
  events:                    # Required: GitHub events to trigger
    - push
    - pull_request
  active: true               # Optional (default: true)
  insecure_ssl: false        # Optional: skip SSL verification (default: false)
```

| Setting        | Type   | Default      | Description                            |
| -------------- | ------ | ------------ | -------------------------------------- |
| `url`          | string | **required** | Webhook endpoint URL                   |
| `content_type` | string | `json`       | Payload format: `json` or `form`       |
| `secret`       | string | `null`       | Webhook secret (`env:VAR_NAME` format) |
| `events`       | list   | **required** | GitHub events to trigger the webhook   |
| `active`       | bool   | `true`       | Enable or disable the webhook          |
| `insecure_ssl` | bool   | `false`      | Skip SSL certificate verification      |

See [GitHub Webhooks Documentation](https://docs.github.com/en/webhooks/webhook-events-and-payloads) for events.

### Webhook Secrets

Secrets use the `env:VAR_NAME` pattern. `VAR_NAME` is a key in the module's `webhook_secrets` variable:

```bash
export TF_VAR_webhook_secrets='{"JENKINS_SECRET":"your-secret-value"}'
terraform apply
```

Or in a `terraform.tfvars` file (keep it out of version control):

```hcl
webhook_secrets = {
  JENKINS_SECRET = "your-secret-value"
}
```

### Using Webhooks

Reference webhooks by name, or define one inline with `name:`:

```yaml
# config/group/with-ci.yml
with-ci:
  webhooks:
    - jenkins-ci
    - slack-notify

# config/repository/my-repo.yml
my-repo:
  description: "My repo"
  groups: ["base", "with-ci"]
  webhooks:
    - discord-notify
    - name: custom        # Inline definition
      url: https://custom.example.com/hook
      events: [release]
```

Groups apply in order and the repository applies last. A later entry with the same webhook name replaces the earlier one;
webhooks with different names are all created.

### Organization Webhooks

Organization webhooks fire for events across **all** repositories. Define them in `config/webhook/` like any other
webhook, then list their names in `config.yml`:

```yaml
# config/config.yml
org_webhooks:
  - audit-logger
```

- Skipped when `is_organization: false`
- Every referenced webhook must exist in `config/webhook/` and have a `url` and at least one event
- Available on all subscription tiers
- Their URLs are exposed in the sensitive `org_webhooks` output

## GitHub Actions

Actions permissions can be set for the organization (in `config.yml`) and for individual repositories (in a group or
repository).

### Organization Actions

```yaml
# config/config.yml
actions:
  enabled_repositories: all          # all, none, selected
  allowed_actions: selected          # all, local_only, selected
  allowed_actions_config:            # used when allowed_actions is selected
    github_owned_allowed: true
    verified_allowed: true
    patterns_allowed:
      - "actions/*"
  default_workflow_permissions: read # read or write
  can_approve_pull_request_reviews: false
```

| Key                                           | Default | Description                            |
| --------------------------------------------- | ------- | -------------------------------------- |
| `enabled_repositories`                        | `all`   | Which repositories can use Actions     |
| `allowed_actions`                             | `all`   | Which actions are allowed              |
| `default_workflow_permissions`                | `read`  | Default `GITHUB_TOKEN` permissions     |
| `can_approve_pull_request_reviews`            | `false` | Whether Actions can approve PR reviews |
| `allowed_actions_config.github_owned_allowed` | `true`  | Allow `github/*` actions               |
| `allowed_actions_config.verified_allowed`     | `true`  | Allow verified Marketplace actions     |
| `allowed_actions_config.patterns_allowed`     | `[]`    | Explicit patterns to allow             |

### Repository Actions

```yaml
# config/group/restricted.yml
restricted:
  actions:
    enabled: true
    allowed_actions: selected
    allowed_actions_config:
      github_owned_allowed: true
      verified_allowed: true
      patterns_allowed:
        - "your-org/*"
```

`default_workflow_permissions` and `can_approve_pull_request_reviews` are organization-level only. Repositories without an
`actions` block, directly or through a group, get no Actions permissions resource.

> **Warning:** If the organization sets `allowed_actions: selected`, GitHub rejects **every** repository-level `actions`
> block with a 409 Conflict. Repositories then inherit the organization's list. The validator reports this combination as
> an error, so remove repository and group `actions` blocks when the organization uses `selected`.

## config/team/ Directory

Teams are optional and only managed when `is_organization: true`. Define teams by slug; nest child teams under `teams:`
(up to three levels).

```yaml
# config/team/engineering.yml
engineering:
  description: "Engineering organisation"   # Required
  privacy: closed                            # closed (default) or secret
  maintainers:
    - eng-lead
  members:
    - dev1
    - dev2
  review_request_delegation:
    enabled: true
    algorithm: ROUND_ROBIN                   # ROUND_ROBIN or LOAD_BALANCE
    member_count: 2
    notify: true
  teams:
    platform-team:
      description: "Platform engineering"
      members:
        - platform-dev1
```

| Key                         | Type   | Description                                                               |
| --------------------------- | ------ | ------------------------------------------------------------------------- |
| `description`               | string | **Required**                                                              |
| `privacy`                   | string | `closed` (default) or `secret`                                            |
| `members`                   | list   | GitHub usernames with the member role                                     |
| `maintainers`               | list   | GitHub usernames with the maintainer role. A user cannot be in both lists |
| `review_request_delegation` | map    | `enabled`, `algorithm`, `member_count` (greater than 0), `notify`         |
| `teams`                     | map    | Child teams, same schema                                                  |

- The YAML key is the team slug: lowercase letters, digits, and hyphens only. Slugs must be unique across the whole
  hierarchy and across files
- **Renaming a slug destroys and recreates the team.** Use `terraform state mv` first
- Reference managed teams in repository `teams:` maps with their slug. The validator warns about unknown slugs
- IDs of managed teams are available in the `managed_teams` output

## config/membership/ Directory

> **High risk.** Do not enable this if your organization uses SCIM or an IdP (Okta, Azure AD, GitHub Enterprise SCIM) for
> provisioning. Terraform and SCIM conflict.

Map GitHub usernames to `member` or `admin`:

```yaml
# config/membership/engineering.yml
alice: member
bob: member
carol: admin
```

Membership is only managed when the module input `membership_management_enabled = true` and `is_organization: true`.
**Removing a username removes that person from the organization on the next apply**, which revokes access to all
private repositories and destroys their private forks. Review the plan carefully.

## Security Managers

Designate existing teams as security managers, with read access to security alerts across all repositories. Requires
`subscription: team` or `enterprise` and `is_organization: true`.

```yaml
# config/config.yml
security:
  security_manager_teams:
    - security-team
```

Teams must already exist when the role is assigned. The assignment is not ordered after team creation, so if you define a
new team in `config/team/`, apply it first. On `free` and `pro` the section is skipped and the validator warns.

## Organization Settings

The optional `settings:` block in `config.yml` manages the organization's profile and defaults. It is only applied when
`is_organization: true`. Without it, existing settings are left untouched. `billing_email` is required when the block is
present.

```yaml
# config/config.yml
settings:
  billing_email: billing@example.com
  default_repository_permission: read
  members_can_create_public_repositories: false
  dependabot_alerts_enabled_for_new_repositories: true
```

| Group             | Keys                                                                                                                                                                                                                                                               |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Profile           | `billing_email` (required), `company`, `blog`, `email`, `location`, `description`                                                                                                                                                                                  |
| Member privileges | `default_repository_permission` (`none`, `read`, `write`, `admin`), `members_can_create_repositories`, `members_can_create_public_repositories`, `members_can_create_private_repositories`, `members_can_fork_private_repositories`, `web_commit_signoff_required` |
| Dependabot        | `dependabot_alerts_enabled_for_new_repositories`, `dependabot_security_updates_enabled_for_new_repositories`, `dependency_graph_enabled_for_new_repositories`                                                                                                      |
| Enterprise only   | `advanced_security_enabled_for_new_repositories`, `secret_scanning_enabled_for_new_repositories`, `secret_scanning_push_protection_enabled_for_new_repositories`, `members_can_create_internal_repositories`                                                       |

Enterprise-only keys are dropped on other tiers and reported in the `organization_settings_warnings` output.
`two_factor_requirement` is not supported, because the GitHub provider does not expose it. Manage it in the organization's
security settings. Enabling it immediately removes members without two-factor authentication.

See [`docs/CONFIGURATION.md`](https://github.com/gjed/terraform-github-config-as-yaml/blob/main/docs/CONFIGURATION.md)
for per-key defaults.

## Validating Configuration

```bash
python scripts/validate-config.py                       # validate ./config
python scripts/validate-config.py --config-dir=path     # validate another config directory
python scripts/validate-config.py --strict              # treat warnings as errors
```

The validator checks required fields, enum values, group and ruleset references, organization-ruleset misuse,
required reviewers, branch protection fields and references, team hierarchy and fields, membership roles, the
organization-`selected` Actions conflict, and unknown group or repository keys.
