Common configuration patterns for different use cases. Every example uses the current schema: repositories reference
groups, and rulesets are defined once in `config/ruleset/` and assigned by name.

## Directory Structure Overview

```text
config/
├── config.yml                  # Organization settings (single file)
├── repository/                 # Repository definitions
│   ├── frontend.yml
│   ├── backend.yml
│   └── infra/                  # Optional subdirectory, always loaded
│       └── platform.yml
├── group/                      # Configuration groups
│   ├── default-groups.yml
│   └── custom-groups.yml
├── ruleset/                    # Ruleset definitions and templates
│   └── default-rulesets.yml
├── branch-protection/          # Optional
├── team/                       # Optional
├── webhook/                    # Optional
└── membership/                 # Optional
```

## Microservices Organization

```yaml
# config/group/microservice.yml
microservice:
  visibility: private
  has_issues: true
  delete_branch_on_merge: true
  topics:
    - microservice
```

```yaml
# config/repository/services.yml
user-service:
  groups: [microservice]
  description: "User management service"
  topics:
    - users
    - auth

order-service:
  groups: [microservice]
  description: "Order processing service"
  topics:
    - orders
    - payments
```

## Open Source Project

Define the ruleset once, then assign it through a group:

```yaml
# config/ruleset/oss.yml
protect-main:
  target: branch
  enforcement: active
  conditions:
    ref_name:
      include: ["~DEFAULT_BRANCH"]
      exclude: []
  rules:
    - type: deletion
    - type: non_fast_forward
    - type: pull_request
      parameters:
        required_approving_review_count: 2
        dismiss_stale_reviews_on_push: true
```

```yaml
# config/group/oss.yml
oss:
  visibility: public
  has_issues: true
  has_wiki: true
  has_discussions: true
  rulesets:
    - protect-main
  topics:
    - opensource
```

```yaml
# config/repository/my-oss-project.yml
my-oss-project:
  description: "An awesome open source project"
  groups: ["oss"]
  license_template: mit
  topics:
    - community
```

## Monorepo with Multiple Teams

```yaml
# config/repository/platform.yml
platform:
  description: "Platform monorepo"
  groups: ["base"]
  visibility: private
  teams:
    platform-core: admin
    frontend: push
    backend: push
    devops: maintain
  rulesets:
    - protect-main
    - require-ci-checks      # Requires ci/build and ci/test (see default-rulesets.yml)
```

To require different checks, define your own ruleset:

```yaml
# config/ruleset/checks.yml
platform-checks:
  target: branch
  enforcement: active
  conditions:
    ref_name:
      include: ["~DEFAULT_BRANCH"]
      exclude: []
  rules:
    - type: required_status_checks
      parameters:
        strict_required_status_checks_policy: true
        required_checks:
          - context: "build"
          - context: "test"
```

## Private Library with Strict Controls

```yaml
# config/repository/internal-sdk.yml
internal-sdk:
  description: "Internal SDK for all services"
  groups: ["base"]
  visibility: private
  has_issues: true
  delete_branch_on_merge: true
  allow_merge_commit: false
  allow_rebase_merge: false
  allow_squash_merge: true
  teams:
    sdk-maintainers: admin
    developers: pull
  rulesets:
    - template: strict-main     # 2 approvals, code owner review, linear history
```

Rulesets on private repositories need a paid GitHub plan. On `free` they are skipped and reported in the
`subscription_warnings` output.

## Documentation Repository

```yaml
# config/repository/docs.yml
docs:
  description: "Company documentation"
  groups: ["base"]
  visibility: private
  has_issues: true
  has_wiki: false
  has_discussions: true
  homepage_url: "https://docs.example.com"
  topics:
    - documentation
    - internal
  teams:
    everyone: push
    tech-writers: maintain
```

## Internal Tool with Custom Settings

```yaml
# config/repository/internal-tool.yml
internal-tool:
  description: "Internal automation tool"
  groups: ["base", "internal"]
  has_wiki: false          # Override: disable wiki
  has_discussions: true    # Override: enable discussions
  teams:
    platform: admin        # Additional team
```

## Repository with Multiple Rulesets

```yaml
# config/repository/critical-service.yml
critical-service:
  description: "Critical production service"
  groups: ["base", "internal"]
  rulesets:
    - internal-main-protection
    - release-branch-protection
    - tag-protection
```

## Using Ruleset Templates

Templates must be defined in `config/ruleset/default-rulesets.yml`. Overrides replace whole fields:

```yaml
# config/repository/my-app.yml
my-app:
  description: "My Application"
  groups: ["base"]
  rulesets:
    - template: strict-main                # Use template as-is
    - template: relaxed-devel
      enforcement: evaluate                # Override one field
```

## Requiring Review from a Team on Specific Files

```yaml
# config/ruleset/security-review.yml
security-review:
  target: branch
  enforcement: active
  conditions:
    ref_name:
      include: ["~DEFAULT_BRANCH"]
      exclude: []
  rules:
    - type: pull_request
      parameters:
        required_approving_review_count: 1
        required_reviewers:
          - reviewer:
              slug: security-team
            file_patterns: ["*.tf", "security/**"]
            minimum_approvals: 1
```

The `security-team` slug resolves from `config/team/` when it is defined there. The team needs write access to each
repository that uses the ruleset.

## Organization-Wide Ruleset

Needs `subscription: team` or `enterprise`:

```yaml
# config/ruleset/org-rulesets.yml
org-main-protection:
  scope: organization
  target: branch
  enforcement: active
  conditions:
    ref_name:
      include: ["~DEFAULT_BRANCH"]
      exclude: []
    repository_name:
      include: ["*"]
      exclude: ["sandbox-*"]
  rules:
    - type: deletion
    - type: non_fast_forward
```

Do not list this ruleset in any `rulesets:` field.

## Branch Protection Instead of Rulesets

```yaml
# config/branch-protection/main.yml
main-protection:
  pattern: "main"
  require_conversation_resolution: true
  required_pull_request_reviews:
    required_approving_review_count: 1
    dismiss_stale_reviews: true
  required_status_checks:
    strict: true
    contexts: ["ci/build"]
```

```yaml
# config/group/classic.yml
classic:
  branch_protections:
    - main-protection
```

## Teams

```yaml
# config/team/engineering.yml
engineering:
  description: "Engineering organisation"
  maintainers: [eng-lead]
  members: [dev1, dev2]
  teams:
    platform-team:
      description: "Platform engineering"
      members: [platform-dev1]
```

```yaml
# config/repository/platform-tools.yml
platform-tools:
  description: "Platform tooling"
  groups: ["base"]
  teams:
    platform-team: admin     # Slug of a managed team
```

## Repository with Webhooks

```yaml
# config/webhook/ci.yml
jenkins-ci:
  url: https://jenkins.example.com/github-webhook/
  secret: env:JENKINS_WEBHOOK_SECRET
  events: [push, pull_request]
slack-notify:
  url: https://hooks.slack.com/services/YOUR/WEBHOOK/URL
  events: [release]
```

```yaml
# config/repository/api-service.yml
api-service:
  description: "API service with CI/CD integration"
  groups: ["base", "internal"]
  webhooks:
    - jenkins-ci           # Reference webhook from config/webhook/
    - slack-notify
    - name: custom-hook    # Inline webhook definition
      url: https://custom.example.com/hook
      events: [release]
```

Pass the secret to the module with `webhook_secrets = { JENKINS_WEBHOOK_SECRET = "..." }`.

## Restricted GitHub Actions

Only works when the organization's `allowed_actions` is not `selected`. See [[Configuration-Reference]].

```yaml
# config/group/restricted-actions.yml
restricted-actions:
  actions:
    enabled: true
    allowed_actions: selected
    allowed_actions_config:
      github_owned_allowed: true
      verified_allowed: false
      patterns_allowed:
        - "your-org/*"
```
