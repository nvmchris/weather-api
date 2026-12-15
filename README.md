# weather-api

ASP.NET Core Weather API deployed to Azure via GitHub Actions

## Workflow
- One issue + one branch per feature: `feat/<issue>-<name>`
- Commits: Conventional Commits (`feat(scope): add thing`)
- Merge via pull request into `main`

## Run locally
```bash
dotnet run --project WeatherApi
```
Then open `http://localhost:<port>/WeatherForecast`.

## Deployment
Every push to `main` builds the app and deploys it to an Azure Web App.
Required repository settings:
- Variable `AZURE_WEBAPP_NAME`: name of the Azure Web App
- Variables `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`: managed identity used for the passwordless (OIDC) Azure login
- Secret `DISCORD_WEBHOOK`: Discord webhook URL for run notifications

Releases are created automatically for tags like `v1.0.0`.
