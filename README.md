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
- Secret `AZURE_WEBAPP_PUBLISH_PROFILE`: publish profile of the Web App
