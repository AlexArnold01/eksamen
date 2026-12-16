# Hello World – Spring Boot on Azure App Service

A minimal Spring Boot (Java 25, Maven) web app that answers `GET /` with `Hello World!`,
deployed to Azure App Service (Linux, Java SE 25) by GitHub Actions.

## Run locally

Needs JDK 25. Maven itself is not required: the Maven Wrapper (`mvnw`) downloads it.

```bash
./mvnw spring-boot:run
```

Open http://localhost:8080 . To build and test: `./mvnw package`, which produces `target/app.jar`.

## Azure setup (one time)

Pick a globally unique app name, then (with `az login` done):

```bash
RG=helloworld-rg
PLAN=helloworld-plan
APP=<your-unique-app-name>
LOCATION=swedencentral

az group create --name $RG --location $LOCATION
az appservice plan create --name $PLAN --resource-group $RG --is-linux --sku F1
az webapp create --name $APP --resource-group $RG --plan $PLAN --runtime "JAVA:25-java25"
```

App Service's Java SE stack runs the deployed `app.jar` and sets `SERVER_PORT`, which Spring Boot
picks up, so no port configuration is needed.

## GitHub Actions deployment

The workflow [.github/workflows/azure-webapp.yml](.github/workflows/azure-webapp.yml) builds and tests
on every push to `main`, then deploys `app.jar` with a publish profile.

1. Allow basic-auth publishing credentials (off by default on new apps) and fetch the publish profile:

   ```bash
   az resource update --resource-group $RG --namespace Microsoft.Web --resource-type basicPublishingCredentialsPolicies \
     --name scm --parent sites/$APP --set properties.allow=true
   az webapp deployment list-publishing-profiles --name $APP --resource-group $RG --xml
   ```

2. In the GitHub repo, under **Settings → Secrets and variables → Actions**:
   - Secret `AZURE_WEBAPP_PUBLISH_PROFILE`: the XML printed above.
   - Variable `AZURE_WEBAPP_NAME`: the app name (`$APP`).

3. Push to `main` (or run the workflow by hand). The app is then at `https://<app-name>.azurewebsites.net`.
