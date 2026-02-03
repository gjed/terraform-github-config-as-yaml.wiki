# Troubleshooting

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
      version = "~> 6.0"
    }
  }
}
```

### "Resource not found" errors

**Cause**: The GitHub token doesn't have access to the organization or repository.

**Solution**: Ensure your token has the correct scopes and organization access:

- For personal repos: `repo` scope
- For org repos: `repo` + `admin:org` scopes
- Check if SSO is required and authorize the token

### "Ruleset not supported" errors

**Cause**: Rulesets require GitHub Pro, Team, or Enterprise for private repositories.

**Solution**: Either:

- Use a public repository (rulesets work on Free tier)
- Upgrade to GitHub Pro/Team
- Remove ruleset configuration for private repos on Free tier

### Terraform state conflicts

**Cause**: Multiple people running Terraform simultaneously.

**Solution**: Use a remote backend for state storage:

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "github-repos/terraform.tfstate"
    region = "us-east-1"
  }
}
```

### Rate limiting

**Cause**: GitHub API rate limit exceeded (~5000 requests/hour).

**Solution**:

- Reduce the number of repositories managed in a single run
- Use `-parallelism=1` to slow down API calls
- Wait for the rate limit to reset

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

- Verify organization name in `config/config.yml`
- Ensure token has access to the organization
- Check if organization requires SSO authorization

### Rulesets not applied to private repos

**Cause**: GitHub Free tier limitation.

**Solution**:

- This is expected on GitHub Free tier
- Upgrade to Pro/Team for private repo rulesets
- The template automatically skips rulesets for private repos on Free tier

### Repository already exists error

**Cause**: Trying to create a repository that already exists.

**Solution**: Import the existing repository:

```bash
cd terraform
terraform import \
  'module.repositories["repo-name"].github_repository.this' \
  org-name/repo-name
```

Or use the onboarding script:

```bash
./scripts/onboard-repos.sh --import repo-name
```

### Teams not found

**Cause**: Team slug doesn't match actual team name.

**Solution**:

- Team slugs are lowercase with hyphens
- Check team slug in GitHub organization settings
- Example: "Platform Team" becomes `platform-team`

### Webhook secret not working

**Cause**: Secret not passed to Terraform correctly.

**Solution**:

```bash
# Pass via environment variable
export TF_VAR_webhook_secrets='{"MY_SECRET":"actual-value"}'
terraform apply

# Or via command line
terraform apply -var='webhook_secrets={"MY_SECRET":"actual-value"}'
```

## FAQ

### Can I import existing repositories?

Yes, use `terraform import` or the onboarding script:

```bash
# Using script (recommended)
./scripts/onboard-repos.sh --generate-yaml --import repo-name

# Manual import
terraform import 'module.repositories["my-repo"].github_repository.this' my-repo
```

### What happens if I remove a repository from config?

By default, the repository is archived (not deleted). Set `archive_on_destroy = false` to delete instead.

### Can I manage repositories across multiple organizations?

Currently, this template manages one organization at a time. For multiple orgs, use separate instances with different state files.

### How do I handle sensitive repository settings?

Use Terraform variables or environment variables for sensitive values. Never commit tokens to the repository.

### How do I rename a repository?

1. Update the repository name in YAML config
2. Run `terraform plan` to see the change
3. Run `terraform apply` to rename

Note: Renaming creates a redirect from old name to new name on GitHub.

### How do I archive a repository?

Remove it from your config files. By default, removed repositories are archived (not deleted).

### How do I delete a repository?

1. Remove from config
2. Set `archive_on_destroy = false` in the module (if not already)
3. Run `terraform apply`

**Warning**: This permanently deletes the repository!

## Debugging Tips

### View Parsed Configuration

```bash
cd terraform
terraform console

# In console:
> local.repositories
> local.merged_configs["repo-name"]
> local.effective_rulesets["repo-name"]
```

### Debug YAML Parsing

```bash
# Validate YAML syntax
python -c "import yaml; yaml.safe_load(open('config/repositories.yml'))"

# Pretty print parsed config
python -c "
import yaml
import json
config = yaml.safe_load(open('config/repositories.yml'))
print(json.dumps(config, indent=2))
"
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
