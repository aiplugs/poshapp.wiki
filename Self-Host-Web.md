POSH App Web version was released.

It is a docker container image and it is distribute on [GitHub Container Registry](https://github.com/orgs/aiplugs/packages/container/package/poshapp%2Fweb)

## How to Install

We recommend to use Azure (Microsoft Public Cloud).

Latest  
[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Faiplugs%2Fposhapp%2Fmaster%2Fazuredeploy.json)

Beta  
[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Faiplugs%2Fposhapp%2Fmaster%2Fazuredeploy-beta.json)


## How to Block Anonymous Users

POSH App Web version does not have any authentication.

Please use Azure WebApps authentication Azure AD provider.  
https://docs.microsoft.com/azure/app-service/configure-authentication-provider-aad