# Discord Build Notifications Action

A GitHub Action that sends beautiful build status notifications to Discord webhooks with rich embeds.

## Features

- **Rich Discord Embeds** - Color-coded notifications with status indicators
- **Build Status Tracking** - Support for started, success, and failure states
- **Smart Linking** - Direct links to commits and workflow runs
- **Error Details** - Includes error information for failed builds
- **Graceful Degradation** - Skips notifications when webhook URL is not provided
- **Zero Dependencies** - Pure shell script, no external dependencies

## Usage

### Basic Usage

```yaml
- name: Notify build started
  uses: opper-ai/discord-build-notifications@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: 'started'
    service: 'my-app'

- name: Notify build success
  if: success()
  uses: opper-ai/discord-build-notifications@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: 'success'
    service: 'my-app'

- name: Notify build failure
  if: failure()
  uses: opper-ai/discord-build-notifications@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: 'failure'
    service: 'my-app'
    error-details: 'Build failed due to test failures'
```

### Complete Workflow Example

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Notify deployment started
        uses: opper-ai/discord-build-notifications@v1
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
          status: 'started'
          service: 'backend-api'

      # Your build steps here...

      - name: Notify deployment success
        if: success()
        uses: opper-ai/discord-build-notifications@v1
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
          status: 'success'
          service: 'backend-api'

      - name: Notify deployment failure
        if: failure()
        uses: opper-ai/discord-build-notifications@v1
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
          status: 'failure'
          service: 'backend-api'
          error-details: ${{ env.ERROR_DETAILS || 'Deployment failed' }}
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `webhook-url` | Discord webhook URL for notifications | No | - |
| `status` | Build status: `started`, `success`, or `failure` | Yes | - |
| `service` | Service/application name | Yes | - |
| `commit-sha` | Git commit SHA | No | `${{ github.sha }}` |
| `error-details` | Error details for failed builds | No | `''` |

## Discord Embed Colors

- **Started**: Yellow (`#FFFF00`)
- **Success**: Green (`#2ECC40`)
- **Failure**: Red (`#E74C3C`)
- **Other**: Gray (`#95A5A6`)

## Setup

1. **Create Discord Webhook**:
   - Go to your Discord server settings
   - Navigate to Integrations → Webhooks
   - Create a new webhook and copy the URL

2. **Add Secret to Repository**:
   - Go to your GitHub repository settings
   - Navigate to Secrets and Variables → Actions
   - Add new secret: `DISCORD_WEBHOOK_URL` with your webhook URL

3. **Use the Action** in your workflows as shown above


## License

MIT License - feel free to use in any project!

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Made by [Opper](https://opper.ai)**