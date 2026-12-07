# Product Catalogue API: Starter app and first deployment

Use this branch for the local setup, first App Service deployment, and configuration and logging exercises in **Azure App Service for ASP.NET Core**. The API uses five in-memory products. You don’t need a database or a GitHub Actions workflow to get it running.

## Pick the branch for your lesson

| Branch | Use it for |
| --- | --- |
| `start` (you are here) | Run the starter API, publish it to App Service, and practise configuration and logging. |
| [`az-appsvc-pipeline`](https://github.com/trevoirwilliams/azure-for-net-developers-app-service-demo/tree/az-appsvc-pipeline) | Build and deploy from GitHub Actions to the demo app’s production slot. |
| [`release-staging-slot-demo`](https://github.com/trevoirwilliams/azure-for-net-developers-app-service-demo/tree/release-staging-slot-demo) | Deploy a candidate to staging and verify it before deciding whether to swap. |

## Run this branch locally

Use a stable .NET 11 SDK in the 11.0.1xx feature band, as specified in [`global.json`](global.json). Open [`ProductCatalog.slnx`](ProductCatalog.slnx) in Visual Studio 2026 (18.12 or later), or run:

```sh
git clone --branch start https://github.com/trevoirwilliams/azure-for-net-developers-app-service-demo.git
cd azure-for-net-developers-app-service-demo
dotnet --version
dotnet run --project ./ProductCatalog.Api.csproj
```

If you’ve already cloned the repository, fetch and switch to this branch instead. Save or commit any work you want to keep before switching.

The local launch profile uses `http://localhost:5080`. Use [`ProductCatalog.Api.http`](ProductCatalog.Api.http) for local requests. In Azure, use the HTTPS hostname of the app or slot you intend to verify. The root URL has no endpoint.

| Request | Expected result on this branch without setting overrides |
| --- | --- |
| `GET /api/products` | 200; five products, `Azure Demo Store`, and mode `standard` |
| `GET /api/info` | 200; `releaseVersion` is `1.0.0` |
| `GET /health` | 200; `status` is `healthy` |

## Configuration and logging exercise

App Service uses double underscores for nested configuration keys: set `Catalog__StoreName` to change the displayed store name and `Catalog__Mode` to change the mode. The supported modes, `standard` and `maintenance`, both return HTTP 200. The label `maintenance` does not disable the API.

1. Set `Catalog__Mode` to `maintenance` and verify it appears in the response from `/api/products`.
2. Set it to a value the app doesn’t support, such as `maintenence`. Request `/api/products` again and look for HTTP 503 and the `CATALOG_MODE_INVALID` warning in the application logs. Check that `/api/info` and `/health` still respond.
3. Restore `maintenance` and confirm that the product route returns HTTP 200. Remove temporary overrides when you finish.

To run this locally, set `$env:Catalog__Mode = 'maintenance'` in PowerShell or `export Catalog__Mode=maintenance` in Bash before starting the app. Stop and restart the app after changing the value. Clear it with `Remove-Item Env:Catalog__Mode` or `unset Catalog__Mode`.

## Publish the starter app

Run this from the repository root to produce a framework-dependent build:

```sh
dotnet publish ./ProductCatalog.Api.csproj -c Release --self-contained false -o ./publish
```

Check that your App Service has the .NET 11 and ASP.NET Core 11 runtimes before deploying this output. For ZIP deployment, archive the **contents** of `publish`, not the folder itself. Use your app’s HTTPS hostname and recheck the three routes. Remove only resources you created for the lab.

## Microsoft Learn

- [Configure ASP.NET Core on Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-language-dotnetcore)
- [How `global.json` selects the .NET SDK](https://learn.microsoft.com/en-us/dotnet/core/tools/global-json)
- [Enable App Service diagnostic logging](https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs)
