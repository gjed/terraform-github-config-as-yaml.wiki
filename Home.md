Manage your GitHub organization's repositories, teams, and settings as code using Terraform and YAML configuration.

## Quick Navigation

- [[Quick-Start]] - Get up and running quickly
- [[Configuration-Reference]] - Complete reference for all configuration options
- [[Using-as-a-Module]] - Module inputs, outputs, state migration, and onboarding scripts
- [[Customization]] - How to extend the module
- [[Examples]] - Common configuration patterns
- [[Troubleshooting]] - Common issues and solutions

## Features

- **YAML-based configuration** - Human-readable repository definitions
- **Configuration groups** - Share settings across multiple repositories (DRY)
- **Repository rulesets** - Enforce branch and tag rules, with reusable templates and required reviewers
- **Organization rulesets** - Apply rules across many repositories by name pattern (Team/Enterprise)
- **Branch protections** - Classic branch protection rules, assigned like rulesets
- **Teams** - Nested team hierarchies (up to three levels) with members, maintainers, and review delegation
- **Organization settings** - Profile, member privileges, Dependabot, and GHAS defaults
- **Organization membership** - Opt-in member and admin management
- **GitHub Actions permissions** - Organization-wide and per-repository policy
- **Webhook management** - Repository webhooks and organization webhooks as code
- **Security managers** - Designate teams with org-wide access to security alerts (Team/Enterprise)
- **Subscription-aware** - Skips features your GitHub plan does not support and reports what was skipped
- **Archive on destroy** - Removed repositories are archived, not deleted
- **Onboarding scripts** - Import existing repositories, release repositories from management, migrate state

## How It Works

```text
                                    ┌─────────────────────┐
                                    │       GitHub        │
                                    │                     │
┌─────────────────┐                 │  ┌──────────────┐   │
│ config/         │                 │  │ tf-modules   │   │
│  repository/    │                 │  └──────────────┘   │
│   *.yml         │    Terraform    │  ┌──────────────┐   │
│  group/ *.yml   │ ──────────────> │  │ api-gateway  │   │
│  ruleset/ *.yml │                 │  └──────────────┘   │
│  team/ *.yml    │                 │  ┌──────────────┐   │
│                 │                 │  │ docs-site    │   │
└─────────────────┘                 │  └──────────────┘   │
                                    └─────────────────────┘
```

You keep the YAML in your own repository and call this module from a small `main.tf`. See [[Quick-Start]].

## Requirements

- [Terraform](https://www.terraform.io/downloads.html) >= 1.5
- `integrations/github` provider >= 6.12.0
- GitHub Personal Access Token with `repo` and `admin:org` scopes

## Quick Commands

Run these in your consumer repository (the one containing `main.tf` and `config/`):

```bash
terraform init    # Download the module and provider
terraform plan    # Preview changes
terraform apply   # Apply changes
```

To check the YAML before planning, run the validator from a checkout of this repository:

```bash
python scripts/validate-config.py --config-dir=/path/to/your/config
```

See [[Troubleshooting]] for what it reports.

## GitHub Subscription Tiers

| Feature                                                 | Free | Pro | Team | Enterprise |
| ------------------------------------------------------- | ---- | --- | ---- | ---------- |
| Repository rulesets on public repos                     | Yes  | Yes | Yes  | Yes        |
| Repository rulesets on private repos                    | No   | Yes | Yes  | Yes        |
| Branch protections on private repos                     | No   | Yes | Yes  | Yes        |
| Organization rulesets                                   | No   | No  | Yes  | Yes        |
| Security manager teams                                  | No   | No  | Yes  | Yes        |
| Actions permissions                                     | Yes  | Yes | Yes  | Yes        |
| Organization settings (profile, privileges, Dependabot) | Yes  | Yes | Yes  | Yes        |
| GHAS and internal-repository organization settings      | No   | No  | No   | Yes        |

The module skips unsupported features based on `subscription` in `config/config.yml` and reports them in the
`subscription_warnings`, `skipped_branch_protections`, `skipped_org_rulesets`, and `organization_settings_warnings`
outputs. Teams, organization webhooks, and membership have no tier gating, but they only apply when
`is_organization: true`.
