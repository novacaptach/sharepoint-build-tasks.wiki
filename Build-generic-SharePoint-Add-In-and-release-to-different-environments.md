Using this approach different environments are considered at deployment time.

## Considerations 
###Pros
* Build and deployment are separated. You can easily deploy existing releases to additional environments without requiring changes to the code and a rebuild.
* You can use [Release Management](http://aka.ms/rmhelp).

###Cons
* You cannot use existing tooling in Visual Studio (Publishing profiles, web.config transformations, etc)

## Setup
### SharePoint Add-In web project
* Add a `parameters.xml` file to the web project of the SharePoint Add-In to define additional parameters required for deployment. See [How to: Use Web Deploy Parameters in a Web Deployment Package](https://msdn.microsoft.com/en-us/library/ff398068%28v=vs.110%29.aspx) for additional information.

### Build definition
* Use the [SharePoint Add-In Versioning Task](https://github.com/iozag/sharepoint-build-tasks/blob/master/Tasks/SharePointAddInVersioning) to set the version of the SharePoint Add-In.
* Build SharePoint Add-In using the [SharePoint Build Task](https://github.com/iozag/sharepoint-build-tasks/blob/master/Tasks/SharePointAddInBuild).
* For later being able to deploy different configurations (Debug, Release) each configuration should be build. You still can use web.config transformations for the different build configurations.
* Publish Add-In file and WebDeploy Package for each configuration as artifacts.

### Release definition
* Use [SharePoint Add-In Patching Task](https://github.com/iozag/sharepoint-build-tasks/blob/master/Tasks/SharePointAddInPatching) to set URL and Client ID of the environment.
* Use a tokenizer task, like the one from the [Release Management Utility Task Extension](https://marketplace.visualstudio.com/items?itemName=ms-devlabs.utilitytasks), to update the `SetParameters.xml` file of the WebDeploy Package.
* Use deployment tasks to deploy the WebDeploy Package to IIS or an Azure Website.