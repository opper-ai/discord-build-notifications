# Discord Build Notifications Action

A GitHub Action that sends beautiful build status notifications to Discord webhooks with rich embeds.

## 🚀 Features

- 🎨 **Rich Discord Embeds** - Color-coded notifications with status indicators
- 📊 **Build Status Tracking** - Support for started, success, and failure states
- 🔗 **Smart Linking** - Direct links to commits and workflow runs
- ⚠️ **Error Details** - Includes error information for failed builds
- 🛡️ **Graceful Degradation** - Skips notifications when webhook URL is not provided
- 📦 **Zero Dependencies** - Pure shell script, no external dependencies

## 📋 Usage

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

## 📥 Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `webhook-url` | Discord webhook URL for notifications | No | - |
| `status` | Build status: `started`, `success`, or `failure` | Yes | - |
| `service` | Service/application name | Yes | - |
| `commit-sha` | Git commit SHA | No | `${{ github.sha }}` |
| `error-details` | Error details for failed builds | No | `''` |

## 🎨 Discord Embed Colors

- 🚀 **Started**: Yellow (`#FFFF00`)
- ✅ **Success**: Green (`#2ECC40`)
- ❌ **Failure**: Red (`#E74C3C`)
- ℹ️ **Other**: Gray (`#95A5A6`)

## 🔧 Setup

1. **Create Discord Webhook**:
   - Go to your Discord server settings
   - Navigate to Integrations → Webhooks
   - Create a new webhook and copy the URL

2. **Add Secret to Repository**:
   - Go to your GitHub repository settings
   - Navigate to Secrets and Variables → Actions
   - Add new secret: `DISCORD_WEBHOOK_URL` with your webhook URL

3. **Use the Action** in your workflows as shown above

## 🏗️ Making it Public

To use this action in other repositories, you'll need to:

### Option 1: Create Public Repository (Recommended)

```bash
# 1. Create new public repository
git clone https://github.com/opper-ai/discord-build-notifications.git
cd discord-build-notifications

# 2. Copy action files to root
cp action.yml README.md ./
mkdir -p .github/workflows

# 3. Create release
git add .
git commit -m "Initial release v1.0.0"
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin main --tags
```

### Option 2: Publish to GitHub Marketplace

1. Create the public repository as above
2. The `branding` section in `action.yml` makes it marketplace-ready
3. Create a release on GitHub - it will automatically appear in the marketplace

### Versioning Strategy

Use semantic versioning with major version tags:

```bash
# Create specific version
git tag v1.0.0
git push origin v1.0.0

# Create/update major version tag (for easier consumption)
git tag -f v1
git push origin v1 --force
```

This allows users to reference either:
- `opper-ai/discord-build-notifications@v1` (latest v1.x.x)
- `opper-ai/discord-build-notifications@v1.0.0` (specific version)

## 📄 License

MIT License - feel free to use in any project!

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Made with ❤️ by [Opper](https://opper.ai)**