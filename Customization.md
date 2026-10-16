How to extend the module and tailor your configuration.

Most customization needs no code changes: new groups, rulesets, templates, and teams are all YAML. The code-level
sections below apply when you work in a fork or a checkout of this repository, because a module installed from the
registry cannot be edited in place.

## Creating Custom Groups

Design groups around your organization's needs and compose them per repository:

```yaml
# config/group/custom-groups.yml

# Team-specific groups
frontend:
  topics:
    - frontend
    - react
  teams:
    frontend-team: push

backend:
  topics:
    - backend
    - api
  teams:
    backend-team: push

# Environment groups
production:
  rulesets:
    - template: strict-main
    - tag-protection

# Compliance groups
sox-compliant:
  web_commit_signoff_required: true
  rulesets:
    - release-branch-protection
```

```yaml
# config/repository/payment-service.yml
payment-service:
  description: "Payment processing service"
  groups: ["base", "backend", "production", "sox-compliant"]
```

Groups merge in the listed order. See [[Configuration-Reference]] for the exact rules.

## Creating Custom Rulesets and Templates

Add rulesets under `config/ruleset/`. To make one usable with `template:`, define it in
`config/ruleset/default-rulesets.yml`, because that is the only file Terraform reads templates from:

```yaml
# config/ruleset/default-rulesets.yml
feature-branches:
  target: branch
  enforcement: active
  conditions:
    ref_name:
      include:
        - "refs/heads/feature/*"
      exclude: []
  rules:
    - type: pull_request
      parameters:
        required_approving_review_count: 1
```

## Adding New Repository Settings

This requires editing the module, so do it in a fork. To add a setting such as `new_setting`:

### 1. Add a module variable

`modules/repository/variables.tf`:

```hcl
variable "new_setting" {
  description = "Description of new setting"
  type        = bool
  default     = false
}
```

### 2. Use it in the resource

`modules/repository/main.tf`:

```hcl
resource "github_repository" "this" {
  # ... existing settings
  new_setting = var.new_setting
}
```

### 3. Pass it from the root module

`main.tf`, in `module "repositories"`:

```hcl
module "repositories" {
  # ... existing arguments
  new_setting = each.value.new_setting
}
```

### 4. Read it from YAML

`yaml-config.tf`, in the `repositories` local:

```hcl
repositories = {
  for repo_name, repo_config in local.repos_yaml : repo_name => {
    # ... existing settings
    new_setting = lookup(repo_config, "new_setting",
      lookup(local.merged_configs[repo_name], "new_setting", false))
  }
}
```

### 5. Register the key with the validator

Add `"new_setting"` to `VALID_GROUP_KEYS` in `scripts/validate-config.py`. Without it, the validator warns that the key is
unknown. Repository entries accept every group key automatically.

### 6. Use it in YAML

```yaml
# config/group/oss.yml
oss:
  new_setting: true

# config/repository/my-repo.yml
my-repo:
  description: "My repo"
  groups: ["oss"]
  new_setting: true
```

## Adding New Resources

To manage a per-repository resource, for example the default branch:

```hcl
# modules/repository/main.tf
resource "github_branch_default" "this" {
  count      = var.default_branch != null ? 1 : 0
  repository = github_repository.this.name
  branch     = var.default_branch
}
```

```hcl
# modules/repository/variables.tf
variable "default_branch" {
  description = "Default branch name"
  type        = string
  default     = null
}
```

Then wire the variable through `main.tf` and `yaml-config.tf`, and register the key as shown above.

## Remote State Backend

Copy [`examples/consumer/backend.tf.example`](https://github.com/gjed/terraform-github-config-as-yaml/blob/main/examples/consumer/backend.tf.example)
to `backend.tf` in your consumer repository and uncomment one block.

### AWS S3

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "your-terraform-state-bucket"
    key            = "github-org/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

### Terraform Cloud

```hcl
terraform {
  cloud {
    organization = "your-org"
    workspaces {
      name = "github-config"
    }
  }
}
```

### Google Cloud Storage

```hcl
terraform {
  backend "gcs" {
    bucket = "your-terraform-state"
    prefix = "github-org"
  }
}
```

## Importing Existing Repositories

Use `scripts/onboard-repos.sh` (see [[Using-as-a-Module]] for `--module-path` and setup):

```bash
# List all repos in your organization, optionally filtered
./scripts/onboard-repos.sh --list
./scripts/onboard-repos.sh --list --filter "api-"

# Generate YAML entries for specific repos (printed to stdout)
./scripts/onboard-repos.sh --generate-yaml --groups "base,oss" repo1 repo2

# Import repos into Terraform state (add the YAML entries first)
./scripts/onboard-repos.sh --import repo1 repo2

# Dry run
./scripts/onboard-repos.sh --dry-run --import repo1 repo2
```

After importing, `terraform plan` should show no changes. If it does, fix the YAML to match the live repository.

### Manual Import

The import ID is the repository name, not `org/name`:

```bash
terraform import \
  'module.github_org.module.repositories["repo-name"].github_repository.this' \
  repo-name
```

Drop the `module.github_org.` prefix if you use this repository directly as the root module.

## Multiple Organizations

The module manages one organization per root module. Use one directory and state per organization:

```text
organizations/
├── org1/
│   ├── main.tf        # provider owner = "org1"
│   └── config/
└── org2/
    ├── main.tf        # provider owner = "org2"
    └── config/
```

Workspaces with a shared `config/` do not work, because `config.yml` names a single organization.

## Validation

### Validate Before Planning

```bash
python scripts/validate-config.py --config-dir=./config
```

The repository's `.pre-commit-config.yaml` runs this as the `validate-config` hook. See
[[Configuration-Reference]] for what it checks. Add `--strict` to fail on warnings, such as unknown keys.

### Extending the Validator

Add a function to `scripts/validate-config.py` that returns a list of error strings, and call it from `main()`:

```python
def validate_team_references(repos, teams):
    """Ensure every repository team is defined in config/team/."""
    errors = []
    for repo_name, repo in repos.items():
        for team in repo.get("teams", {}):
            if team not in teams:
                errors.append(f"repositories: '{repo_name}' references unknown team '{team}'")
    return errors
```

## CI/CD

The module itself does not ship workflows for your configuration repository. A common setup:

- Run `terraform plan -refresh=false` on pull requests, which cuts API usage by 70-80% on typical changes
- Run a full `terraform plan` on a schedule for drift detection
- Apply from the default branch only

See the [Scaling Guide](https://github.com/gjed/terraform-github-config-as-yaml/blob/main/docs/scaling.md) for rate limits
and example workflows.

### Add Manual Approval

```yaml
# .github/workflows/terraform.yml
jobs:
  plan:
    # ... plan job

  approval:
    needs: plan
    runs-on: ubuntu-latest
    environment: production  # Requires approval
    steps:
      - run: echo "Approved"

  apply:
    needs: approval
    # ... apply job
```

## Debugging

### View Parsed Configuration

From a checkout of this repository, point `config_path` at your configuration and open a console:

```bash
export TF_VAR_config_path="$(pwd)/config"
terraform console

# In console:
> local.repositories
> local.merged_configs["repo-name"]
> local.effective_rulesets["repo-name"]
```

From a consumer repository, use `terraform plan` and the module outputs instead.

### Debug YAML Parsing

```bash
# Validate YAML syntax
python -c "import yaml; yaml.safe_load(open('config/repository/my-repos.yml'))"

# Pretty print parsed config
python -c "
import yaml
import json
config = yaml.safe_load(open('config/repository/my-repos.yml'))
print(json.dumps(config, indent=2))
"
```
