This guide walks you through setting up GitHub As YAML as a Terraform module in your own repository.

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) >= 1.5
- A GitHub organization or personal account
- A GitHub Personal Access Token

## Step 1: Create Your Config Repository

Copy the consumer example into a new repository:

```bash
git clone https://github.com/gjed/terraform-github-config-as-yaml.git
cp -r terraform-github-config-as-yaml/examples/consumer my-github-config
cd my-github-config
git init
```

The example contains:

```text
my-github-config/
├── main.tf                 # Provider block + module call
├── outputs.tf              # Pass-through of module outputs
├── backend.tf.example      # Remote state templates
└── config/
    ├── config.yml          # Organization name and subscription tier
    ├── group/base.yml      # Shared settings
    ├── repository/example.yml
    ├── ruleset/            # Ruleset definitions (empty by default)
    └── team/engineering.yml
```

## Step 2: Create a GitHub Token

1. Go to [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
1. Click "Generate new token (classic)"
1. Select scopes:
   - `repo` - Full control of private repositories
   - `admin:org` - Full control of orgs and teams
1. Copy the token

For organization settings, teams, and organization rulesets, the token owner needs organization owner permissions.

## Step 3: Configure Environment

Export the token. Never commit it:

```bash
export GITHUB_TOKEN="ghp_your_token_here"
```

## Step 4: Point the Provider at Your Organization

Edit `main.tf`. The provider `owner` must be set here, because provider configuration is evaluated before the module reads
`config.yml`:

```hcl
provider "github" {
  owner = "your-org-name"
}

module "github_org" {
  source  = "gjed/config-as-yaml/github"
  version = "~> 3.0"

  config_path = "${path.root}/config"
}
```

`config_path` must be a static string.

## Step 5: Configure Your Organization

Edit `config/config.yml`:

```yaml
organization: your-org-name   # Must match the provider owner
subscription: free            # free, pro, team, or enterprise
# is_organization: false      # Set to false for a personal account (default: true)
```

## Step 6: Define Configuration Groups

Edit `config/group/base.yml` (one or more `.yml` files in `config/group/`):

```yaml
base:
  visibility: private
  has_issues: true
  delete_branch_on_merge: true
  teams:
    your-team: push

oss:
  visibility: public
  has_issues: true
```

## Step 7: Add Your Repositories

Edit or add files in `config/repository/`. Each top-level key is a repository name, and `groups` is required:

```yaml
my-first-repo:
  description: "My first managed repository"
  groups: ["base", "oss"]
  topics:
    - terraform
    - managed

my-private-tool:
  description: "Internal tooling"
  groups: ["base"]
```

## Step 8: Validate, Initialize, and Plan

Validate the YAML with the script from this repository (it needs Python and PyYAML):

```bash
python /path/to/terraform-github-config-as-yaml/scripts/validate-config.py --config-dir=./config
```

Then:

```bash
terraform init
terraform plan -out=tfplan   # Safe - no modifications
```

Review the plan before applying. Pay particular attention to visibility changes, destroys, and team permission changes.

## Step 9: Apply

```bash
terraform apply tfplan
```

## Step 10: Verify

After applying:

1. Check your GitHub organization for the new repositories
1. Verify settings match your configuration
1. Check the `subscription_warnings`, `skipped_branch_protections`, and `skipped_org_rulesets` outputs for features your
   plan tier skipped

## Next Steps

- Read [[Configuration-Reference]] for all available options
- Read [[Using-as-a-Module]] for module inputs, outputs, and remote state
- Import existing repositories with the onboarding scripts (see [[Using-as-a-Module]])
- Browse [[Examples]] for common patterns
- Use `terraform plan -refresh=false` on PR plans for large organizations, and a scheduled full-refresh plan for drift
  detection

## Troubleshooting

### "401 Unauthorized" error

- Verify your `GITHUB_TOKEN` is set correctly
- Check the token has the required scopes
- Ensure the token has not expired

### "404 Not Found" for organization

- Verify `owner` in the `provider "github"` block and `organization` in `config/config.yml`
- Ensure the token has access to the organization

### Rulesets not applied to private repos

- This is expected on the GitHub Free tier
- Upgrade to Pro/Team for private repo rulesets

### Repository already exists

Import the existing repository, with the YAML entry already in place:

```bash
terraform import 'module.github_org.module.repositories["repo-name"].github_repository.this' repo-name
```

See [[Troubleshooting]] for more solutions.
