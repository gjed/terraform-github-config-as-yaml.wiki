Common issues and their solutions.

## Common Issues

### Using the wrong GitHub provider

**Cause**: Using the deprecated HashiCorp GitHub provider instead of the community-maintained one.

**Solution**: Use the `integrations/github` provider, not `hashicorp/github`:

```hcl
terraform {
  required_providers {
    github = {
      source  = "integrations/github"  # Correct
      # source = "hashicorp/github"    # Wrong - deprecated
      version = ">= 6.12.0, < 7.0.0"
    }
  }
}
```

### Terraform version errors

**Cause**: The module uses `check` blocks, which older Terraform versions cannot parse.

**Solution**: Use Terraform 1.5 or later.

### "An argument named repository_partitions is not expected"

**Cause**: The `repository_partitions` input was removed in v2.0.0.

**Solution**: Delete the argument from your module call. All files under `config/repository/` and its subdirectories are
always loaded.

### "Resource not found" errors

**Cause**: The GitHub token doesn't have access to the organization or repository.

**Solution**: Ensure your token has the correct scopes and organization access:

- For personal repos: `repo` scope
- For org repos: `repo` + `admin:org` scopes
- Check if SSO is required and authorize the token

### "Ruleset not supported" errors

**Cause**: Rulesets on private repositories require GitHub Pro, Team, or Enterprise.

**Solution**: Either:

- Use a public repository (rulesets work on the Free tier)
- Upgrade to GitHub Pro/Team
- Remove ruleset configuration for private repos on the Free tier

With `subscription: free` in `config.yml` the module skips these rulesets for you and lists the affected repositories in the
`subscription_warnings` output. The same applies to branch protections on private repositories
(`skipped_branch_protections`) and to organization rulesets on `free` and `pro` (`skipped_org_rulesets`).

### My config disappeared after a second file defined the same key

**Cause**: Repositories, groups, rulesets, branch protections, and members are merged shallowly across files. When two files
define the same key, the later file (alphabetically) replaces the whole definition.

**Solution**: Check the `duplicate_key_warnings` output, and keep each entity in a single file.

### Unknown key warning, and the setting has no effect

**Cause**: `validate-config.py` warns about keys in groups and repositories that Terraform does not read, for example
`require_linear_history`. They are silently ignored at apply time.

**Solution**: Use the keys in the [[Configuration-Reference]]. For linear history, add a `required_linear_history` rule to a
ruleset or set `required_linear_history: true` in a branch protection.

### "Invalid template references found"

**Cause**: A `template:` name does not exist in `config/ruleset/default-rulesets.yml`. Terraform only reads templates from
that file.

**Solution**: Define the template there, or assign a ruleset from another file by plain name instead of with `template:`.

### "Undefined branch protection references found"

**Cause**: A `branch_protections:` entry names a protection that is not defined in `config/branch-protection/`.

**Solution**: Define it there, or fix the name.

### Repository Actions `409 Conflict`

**Cause**: The organization sets `allowed_actions: selected`, and a repository or group also has an `actions:` block. GitHub
rejects every repository-level Actions permission once the organization uses `selected`.

**Solution**: Remove the `actions:` block from the repository and its groups. They inherit the organization's allowed list.

### Team plan or check failures

- **"Duplicate top-level team slugs"**: the same slug is defined in two files under `config/team/`
- **"Duplicate team slugs detected"**: a slug is used twice in the hierarchy
- **"users in both members and maintainers"**: a user can have only one role per team
- **"nesting exceeds maximum depth"**: teams nest at most three levels

### "security_manager role was not found"

**Cause**: The organization is not on the Team or Enterprise plan, or the role is not available.

**Solution**: Check `subscription` and your GitHub plan. On `free` and `pro` the module skips security managers.

### Required reviewer team not found

**Cause**: A `required_reviewers` entry uses a `slug` that is neither in `config/team/` nor an existing team.

**Solution**: Create the team, define it in `config/team/`, or use a numeric `id`. The team also needs write access to the
repository.

### Terraform state conflicts

**Cause**: Multiple people running Terraform simultaneously.

**Solution**: Use a remote backend for state storage, which provides locking. See [[Customization]].

### Rate limiting

**Cause**: GitHub API rate limit exceeded (5,000 requests/hour for a personal access token).

**Solution**:

- Use `terraform plan -refresh=false` on pull request plans, and a scheduled full plan for drift detection
- Set `read_delay_ms` and `write_delay_ms` on the `provider "github"` block
- Use a GitHub App token for organizations with 500+ repositories (15,000 requests/hour)
- Use `-parallelism=1` to slow down API calls
- Wait for the rate limit to reset

See the [Scaling Guide](https://github.com/gjed/terraform-github-config-as-yaml/blob/main/docs/scaling.md).

### "401 Unauthorized" error

**Cause**: Token is invalid, expired, or not set correctly.

**Solution**:

- Verify your `GITHUB_TOKEN` environment variable is set
- Check the token hasn't expired
- Ensure token has required scopes (`repo`, `admin:org`)
- If using SSO, authorize the token for the organization

### "404 Not Found" for organization

**Cause**: Organization name is incorrect or token lacks access.

**Solution**:

- Verify `owner` in the `provider "github"` block and `organization` in `config/config.yml`
- Ensure token has access to the organization
- Check if organization requires SSO authorization

### Organization features have no effect

**Cause**: `is_organization: false` is set, or the feature is gated by tier.

**Solution**: Teams, membership, organization settings, organization Actions, organization webhooks, organization rulesets,
and security managers only apply when `is_organization` is `true`. Organization rulesets and security managers also need
the Team or Enterprise plan.

### Repository already exists error

**Cause**: Trying to create a repository that already exists.

**Solution**: Add its YAML entry, then import it. The import ID is the repository name:

```bash
terraform import \
  'module.github_org.module.repositories["repo-name"].github_repository.this' \
  repo-name
```

Or use the onboarding script:

```bash
./scripts/onboard-repos.sh --module-path "module.github_org." --import repo-name
```

### Teams not found

**Cause**: Team slug doesn't match the actual team.

**Solution**:

- Team slugs are lowercase with hyphens
- Check the team slug in GitHub organization settings
- Example: "Platform Team" becomes `platform-team`
- The validator warns about slugs that are not defined in `config/team/` (they may be managed outside this module)

### Webhook secret not working

**Cause**: The secret was not passed to the module.

**Solution**: Declare a variable in your root module and pass it to the module's `webhook_secrets` input:

```hcl
variable "webhook_secrets" {
  type      = map(string)
  sensitive = true
}

module "github_org" {
  # ...
  webhook_secrets = var.webhook_secrets
}
```

```bash
export TF_VAR_webhook_secrets='{"MY_SECRET":"actual-value"}'
terraform apply
```

The key must match the `VAR_NAME` in `secret: env:VAR_NAME`.

## FAQ

### Can I import existing repositories?

Yes, use `terraform import` or the onboarding script:

```bash
# Using script (recommended): print the YAML, add it to config/repository/, then import
./scripts/onboard-repos.sh --generate-yaml --groups base repo-name
./scripts/onboard-repos.sh --module-path "module.github_org." --import repo-name

# Manual import (import ID is the repository name)
terraform import 'module.github_org.module.repositories["my-repo"].github_repository.this' my-repo
```

### What happens if I remove a repository from config?

The repository is **archived**, not deleted. The module's `archive_on_destroy` input defaults to `true`, so Terraform
archives repositories that leave its view.

### How do I stop managing a repository without archiving it?

Remove it from state first, then remove the YAML entry:

```bash
./scripts/offboard-repos.sh --module-path "module.github_org." --remove-config my-repo
```

Deleting the YAML entry alone makes Terraform archive the live repository.

### How do I delete a repository permanently?

1. Remove the YAML entry and run `terraform apply`. The repository is archived
1. Drop it from state: `./scripts/offboard-repos.sh --module-path "module.github_org." my-repo`
1. Delete the archived repository manually in the GitHub UI or API

Only set `archive_on_destroy = false` for throwaway repositories. It must be applied before the entry is removed, and it
applies to every repository the module manages.

### Can I manage repositories across multiple organizations?

No. Each root module manages one organization. Use separate directories and state files. See [[Customization]].

### How do I handle sensitive repository settings?

Use Terraform variables or environment variables for sensitive values such as webhook secrets. Never commit tokens to the
repository.

### How do I rename a repository?

The YAML key is part of the resource address, so changing it plans to archive the old repository and create a new, empty
one. Move the state first:

1. Move the state:
   `terraform state mv 'module.github_org.module.repositories["old"]' 'module.github_org.module.repositories["new"]'`
1. Rename the key in YAML
1. Run `terraform plan` and confirm it shows an in-place rename, not a destroy and create
1. Run `terraform apply`

GitHub redirects the old name to the new one.

### How do I rename a team?

Same as a repository: the slug is the resource address, so renaming it destroys the team. Use `terraform state mv` first.

## Debugging Tips

### Validate Configuration

```bash
python scripts/validate-config.py --config-dir=./config
```

### View Parsed Configuration

From a checkout of this repository:

```bash
export TF_VAR_config_path="$(pwd)/config"
terraform console

# In console:
> local.repositories
> local.merged_configs["repo-name"]
> local.effective_rulesets["repo-name"]
```

### Debug YAML Parsing

```bash
# Validate YAML syntax
python -c "import yaml; yaml.safe_load(open('config/repository/my-repos.yml'))"
```

### Enable Terraform Debug Logging

```bash
export TF_LOG=DEBUG
terraform plan
```

### Check GitHub API Rate Limit

```bash
curl -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/rate_limit
```

## Related Documentation

- [Terraform GitHub Provider](https://registry.terraform.io/providers/integrations/github/latest/docs)
- [GitHub Repository Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- [GitHub API Rate Limits](https://docs.github.com/en/rest/overview/resources-in-the-rest-api#rate-limiting)
