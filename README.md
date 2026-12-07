# Product Catalogue API: Deployment slots: verify a staging release

This checkpoint shows why a successful deployment is not the same as a release that’s ready to promote. The workflow builds release `1.1.0` and deploys it to the **staging slot**. The checked-in candidate returns HTTP 500 from `/health`; leave production on the known-good release.

## Pick the branch for your lesson

| Branch | Use it for |
| --- | --- |
| [`start`](https://github.com/trevoirwilliams/azure-for-net-developers-app-service-demo/tree/start) | Run the starter API, publish it to App Service, and practise configuration and logging. |
| [`az-appsvc-pipeline`](https://github.com/trevoirwilliams/azure-for-net-developers-app-service-demo/tree/az-appsvc-pipeline) | Build and deploy from GitHub Actions to the demo app’s production slot. |
| `release-staging-slot-demo` (you are here) | Deploy a candidate to staging and verify it before deciding whether to swap. |

## Run this branch locally

Use a stable .NET 11 SDK in the 11.0.1xx feature band, as specified in [`global.json`](global.json). Open [`ProductCatalog.slnx`](ProductCatalog.slnx) in Visual Studio 2026 (18.12 or later), or run:

```sh
git clone --branch release-staging-slot-demo https://github.com/trevoirwilliams/azure-for-net-developers-app-service-demo.git
cd azure-for-net-developers-app-service-demo
dotnet --version
dotnet run --project ./ProductCatalog.Api.csproj
```

If you’ve already cloned the repository, fetch and switch to this branch instead. Save or commit any work you want to keep before switching.

The local launch profile uses `http://localhost:5080`. Use [`ProductCatalog.Api.http`](ProductCatalog.Api.http) for local requests. In Azure, use the HTTPS hostname of the app or slot you intend to verify. The root URL has no endpoint.

| Request | Expected result on this branch without setting overrides |
| --- | --- |
| `GET /api/products` | 200; six products, including Desk Mat, and `Azure Deployment Slot Demo Store` |
| `GET /api/info` | 200; `releaseVersion` is `1.1.0` |
| `GET /health` | 500; `status` is `NOT AVAILABLE` |

## Deploy to staging, then decide whether to promote

This branch contains [a staging workflow](.github/workflows/release-staging-slot-demo_product-catalog-api%28staging%29.yml) and also retains the [production workflow](.github/workflows/az-appsvc-pipeline_product-catalog-api.yml). Their push triggers are different: `release-staging-slot-demo` targets `staging`; `az-appsvc-pipeline` targets `Production`. Check the workflow file, branch, and destination slot before deploying. The trigger sends the build to a slot; it does not swap slots.

1. Use your own demo app and a plan that supports deployment slots. Establish a healthy production baseline using the production slot’s HTTPS hostname. Record the response from `/api/info`, `/api/products`, and `/health`.
2. Configure the staging workflow’s target and Azure federated identity for your own repository and app. Leave the project path explicit in both build and publish. After the workflow succeeds, check the same three routes on the **staging** hostname and confirm production has not changed.
3. For this checkpoint, the version and product changes confirm the candidate reached staging. The HTTP 500 on `/health` still fails release verification. **Do not swap this candidate.**
4. To practise swap and rollback, first deploy a healthy candidate to staging and confirm the expected version, product response, and HTTP 200 from `/health`. Review any settings marked as deployment slot settings, then do the swap on your demo app. Recheck the production hostname after promotion and after a swap back; verify that the expected version and responses are actually restored. Review Azure’s slot documentation before applying this pattern to an app with state or database changes.

The [sample GitHub Actions run](https://github.com/trevoirwilliams/azure-for-net-developers-app-service-demo/actions/runs/47876667859) records a successful **build and staging deployment**, not a successful health check, swap, or rollback.

## Microsoft Learn

- [Set up and swap deployment slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)
- [Deploy to App Service with GitHub Actions](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions)
- [How App Service Health check works](https://learn.microsoft.com/en-us/azure/app-service/monitor-instances-health-check)
