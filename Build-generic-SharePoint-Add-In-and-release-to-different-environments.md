Using this approach different environments are considered at deployment time.

## Considerations 
###Pros
* Build and deployment are separated. You can easily deploy existing releases to additional environments.
* You can use [Release Management](http://aka.ms/rmhelp).

###Cons
* You could not use existing tooling in Visual Studio (Publishing profiles, web.config transformations, etc)

## Setup
### Build definition
* Use SharePoint Add-In Versioning Task to set version of the SharePoint Add-In.
* Build SharePoint Add-In using the `/p:IsPackaging=True` MSBuild argument.
* For later being able to deploy different configurations (Debug, Release) each configuration should be build.
* Publish Add-In file and WebDeploy for each configuration as artifact.

### Release definition
* Use SharePoint Add-In Patching Task to set URL and Client ID of the environment.
* Use deployment tasks to deploy.