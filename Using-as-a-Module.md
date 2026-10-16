This repository is a reusable Terraform module published as
[`gjed/config-as-yaml/github`](https://registry.terraform.io/modules/gjed/config-as-yaml/github). You keep your per-org YAML
configuration and a short `main.tf` in your own repository.

## Minimal `main.tf`

```hcl
terraform {
  required_version = ">= 1.5"
  required_providers {
    github = {
      source  = "integrations/github"
      version = ">= 6.12.0, < 7.0.0"
    }
  }
}

provider "github" {
  owner = "your-org-name"
}

module "github_org" {
  source  = "gjed/config-as-yaml/github"
  version = "~> 3.0"

  config_path = "${path.root}/config"
}
```

The module itself requires Terraform >= 1.5 (it uses `check` blocks) and `integrations/github` >= 6.12.0.

## Consumer directory layout

```text
your-org-configs/
├── main.tf
├── outputs.tf          # optional — pass-through of module outputs
├── backend.tf          # optional — remote state (see below)
└── config/
    ├── config.yml
    ├── group/
    │   └── *.yml
    ├── repository/
    │   ├── *.yml
    │   └── <subdir>/*.yml   # optional, one level, always loaded
    ├── ruleset/
    │   └── *.yml
    ├── webhook/
    │   └── *.yml       # optional
    ├── team/
    │   └── *.yml       # optional
    ├── branch-protection/
    │   └── *.yml       # optional
    └── membership/
        └── *.yml       # optional, needs membership_management_enabled
```

A ready-to-copy starting point is in
[`examples/consumer/`](https://github.com/gjed/terraform-github-config-as-yaml/tree/main/examples/consumer).

## Module variables

| Variable                        | Type          | Required | Default | Description                                               |
| ------------------------------- | ------------- | -------- | ------- | --------------------------------------------------------- |
| `config_path`                   | `string`      | yes      | —       | Absolute path to the `config/` directory.                 |
| `webhook_secrets`               | `map(string)` | no       | `{}`    | Webhook secrets for `env:VAR_NAME` patterns. Sensitive.   |
| `archive_on_destroy`            | `bool`        | no       | `true`  | Archive repositories instead of deleting them on destroy. |
| `membership_management_enabled` | `bool`        | no       | `false` | Manage organization members from `config/membership/`.    |

> **Important:** `config_path` must be a static string — e.g. `"${path.root}/config"`.
> Computed values (data sources, locals with unknown values) are not supported because
> `file()` and `fileset()` are evaluated at plan time.
>
> **Warning:** `membership_management_enabled = true` removes anyone not listed in `config/membership/` from the
> organization on apply. Do not enable it if you use SCIM or an IdP for provisioning. See [[Configuration-Reference]].

## Module outputs

| Output                           | Description                                                                        |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| `organization`                   | GitHub organization read from `config.yml`                                         |
| `subscription_tier`              | Subscription tier from `config.yml`                                                |
| `repositories`                   | Map of `{ name, url, ssh_url, visibility }` per repository                         |
| `repository_count`               | Number of managed repositories                                                     |
| `subscription_warnings`          | Non-null when repository rulesets are skipped on a private repo (free tier)        |
| `skipped_branch_protections`     | Non-null when branch protections are skipped on private repos (free tier)          |
| `skipped_org_rulesets`           | Non-null when organization rulesets are skipped (free/pro tier)                    |
| `organization_settings_warnings` | Non-null when enterprise-only organization settings are skipped                    |
| `duplicate_key_warnings`         | Non-null when duplicate keys appear across config files (later file wins entirely) |
| `managed_teams`                  | Map of team slug to `{ id, slug }`                                                 |
| `team_count`                     | Number of managed teams (0 for personal accounts)                                  |
| `managed_members`                | Map of managed members to their role                                               |
| `managed_member_count`           | Number of managed members                                                          |
| `security_manager_teams`         | Sorted list of teams holding the security manager role                             |
| `org_webhooks`                   | Map of organization webhook name to URL (sensitive)                                |

Reference outputs in your root module:

```hcl
output "repositories" {
  value = module.github_org.repositories
}
```

## Provider configuration

The module does **not** configure the GitHub provider. Declare it in your consumer root with `owner` set to your
organization name:

```hcl
provider "github" {
  owner = "your-org-name"

  # Optional: rate limiting for large organizations (100+ repos)
  # read_delay_ms  = 0
  # write_delay_ms = 100
}
```

The provider is configured before Terraform evaluates the module, so the org name from `config.yml` is not available at
that stage — set it explicitly here. For large organizations see the
[Scaling Guide](https://github.com/gjed/terraform-github-config-as-yaml/blob/main/docs/scaling.md).

## Remote state

Store state remotely for team use. Copy
[`examples/consumer/backend.tf.example`](https://github.com/gjed/terraform-github-config-as-yaml/blob/main/examples/consumer/backend.tf.example)
to `backend.tf` and uncomment the relevant block:

```hcl
# S3 (AWS)
terraform {
  backend "s3" {
    bucket  = "your-terraform-state-bucket"
    key     = "github-org/terraform.tfstate"
    region  = "us-east-1"
    encrypt = true
  }
}
```

## Onboarding and offboarding scripts

`scripts/onboard-repos.sh`, `scripts/offboard-repos.sh`, and `scripts/migrate-state.sh` run Terraform in the directory
that contains `scripts/` and read `config/` next to it. Copy the `scripts/` directory into your consumer repository, and
pass `--module-path` so they target the wrapped state addresses:

```bash
# List repositories in your organization
./scripts/onboard-repos.sh --list

# Generate a YAML entry, add it to config/repository/, then import into state
./scripts/onboard-repos.sh --generate-yaml --groups base my-repo
./scripts/onboard-repos.sh --module-path "module.github_org." --import my-repo

# Preview any operation first
./scripts/onboard-repos.sh --dry-run --module-path "module.github_org." --import my-repo

# List repositories in state
./scripts/offboard-repos.sh --module-path "module.github_org." --list

# Remove a repository from state without touching GitHub (add --remove-config to drop the YAML entry too)
./scripts/offboard-repos.sh --module-path "module.github_org." my-repo
```

The YAML entry must exist before importing, and a plan after import should be empty. Offboard before deleting a YAML
entry: removing the entry alone makes Terraform archive the live repository.

## Migrating an existing fork

If you currently use this repository directly as a Terraform root, move the state under a wrapped module:

1. Create a consumer directory with the minimal `main.tf` shown above.

1. Generate the `terraform state mv` commands with the migration helper:

   ```bash
   # Preview (safe — no changes)
   ./scripts/migrate-state.sh

   # Execute
   ./scripts/migrate-state.sh --execute
   ```

1. Add a `provider "github"` block to your new `main.tf`.

1. Run `terraform init` and `terraform plan` to verify the state migration.

Back up state first: `terraform state pull > backup.tfstate`.

## Upgrading

- **v2.0.0** — Terraform >= 1.5 is required. The `repository_partitions` input was removed: delete it from module calls.
  All files under `config/repository/` and its subdirectories are always loaded. To shard a large organization, split
  `config/repository/` across separate root modules, each with its own state.
- **v3.0.0** — Repositories removed from configuration are now **archived** instead of deleted
  (`archive_on_destroy` defaults to `true`). See [[Troubleshooting]] for how to delete one permanently.
