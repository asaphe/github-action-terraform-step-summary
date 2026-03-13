# github-action-terraform-step-summary

A composite GitHub Action that writes a standardized step summary for Terraform workflows with plan/apply awareness.

## Usage

```yaml
- uses: asaphe/github-action-terraform-step-summary@v1
  with:
    title: "RDS Configuration"
    plan_only: "false"
    details: |
      Workspace: production
      Module: devops/terraform/rds
      Var File: vars/production.tfvars
```

### Plan-Only Mode

```yaml
- uses: asaphe/github-action-terraform-step-summary@v1
  with:
    title: "ClickHouse Service"
    plan_only: "true"
    details: |
      Workspace: prod-analytics
      Region: us-east-1
```

## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `title` | Component name for the heading | Yes | - |
| `plan_only` | `true` for dry-run heading, `false` for applied | Yes | - |
| `details` | Multi-line `key: value` pairs (key is bolded in output) | Yes | - |

## Output Format

Generates a GitHub Step Summary with:
- `### {Title} Plan (dry-run)` or `### {Title} Summary` heading
- Bulleted list with bolded keys from the details input

## License

Apache 2.0 - See [LICENSE](LICENSE) for details.
