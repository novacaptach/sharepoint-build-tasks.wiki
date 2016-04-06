Using this approach different environments are considered at build time.

## Considerations 
###Pros
* You could use existing Visual Studio tooling (Publishing profiles, web.config transformations, etc).

###Cons
* All environments need to be know during build time. Adding additional environments requires a new build.
* Cannot use [Release Management](http://aka.ms/rmhelp) for deployment.

## Setup
### Add a new build definition
To create a new build definition switch to the BUILD tab in Visual Studio Online and click on the + link. 

[[images/AddANewBuildDefinition1.png]]

Afterwards you need to choose a template for the build definition. Since there exist no specific template for SharePoint Add-Ins, you need to choose the “Visual Studio” template.

[[images/AddANewBuildDefinition2.png]]

### Setup repository
On the “Repository” tab you need to define the repository to use. In this sample I’m on a TFS collection using Git for version control. Therefore I choose Git as repository type and our repository and branch which should be checked out for the build.

[[images/SetupRepository1.png]]

After setting the Git repositories you should save the build definition and reload the page to simplify further setup. Otherwise you won’t be able to select paths from your repository in file pickers. Hopefully this will be fixed in future updates of TFS Build.

### Define build step for building the SharePoint Add-In
The template already adds some build steps for building, testing and publishing.

[[images/DefineBuildStepForBuildingSharePointAddIn1.png]]

Building a solution containing a SharePoint project won’t package the SharePoint Add-In .app file. 
To achieve the packaging of a SharePoint Add-In you need to pass some parameters to the underlying MSBuild in the MSBuild Arguments parameter:

    /p:IsPackaging=true 

### Publish build drop
By default all files in a bin directory are added to the build drop. In our example we have published the SharePoint Add-In to the Output directory. Therefore we need to adopt the settings of the Publish Build Artifact build step.
The Copy Root should be the relative path to the SharePoint Add-In project inside the repository. The content can be set to:

    Output\**\*

[[images/PublishBuildDrop1.png]]
