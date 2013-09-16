# Inmeta Release Builds #
To deploy your projects to a test och production environment, you need to setup a Release Build in TFS. The main purposes of this build type is to:

- Version all you assemblies
- Build WIX setup projects
- Publish your deployment items (*.msi, *.wsp etc) to [Inmeta Release Repository](http://release.osiris.no)
- Optionally, deploy the newly built version to a target server


**Prerequirements**

- Make sure that you have added at least one setup project to your solution using the [Inmeta Wix Templates]
- Also Make sure that the setup project is built in the solution configuration that you plan to build in the release build. Typically, this is **Release | Any CPU** or **Release | Mixed Platforms**:

![](http://i.imgur.com/rjJDdmT.png)

**Creating a Release Build**

1. In Team Explorer, go to the Builds hub and select *New Build Definition*

2. Enter a proper name for the build definition. Make sure that you follow the [[Inmeta Naming Convention]] for builds which is *<Solution>.<Branch>.<BuildType>*. For example, *TimeReg.Dev.Release*

3. Leave trigger as Manual

4. In source settings, define the workspace for your build definition. Make sure that you only include the necessary part of the source control tree, nothing more
![](http://i.imgur.com/dvBDfRv.png)

5.  In Build Defaults, select buildcontroller.defaultcollection.osiris.local has the build controller

6.  Enter a proper drop path. Follow the naming convention here as well. A good example here is: *\\oslap06-tfs.osiris.local\drop\Inmeta\TimeReg\Dev\Test*

7.  Go to the Process tab

8.  Select the Inmeta.ReleaseBuild.11.1.xaml, which is located in $/Inmeta/BuildProcessTemplates. Note that you should have to add this template, it should already exist in the dropdown list:
![](http://i.imgur.com/Vxb4S81.png)

9. In the Items to Build section, browse to the solution file in source control.
10. Also, select the proper configuration and platform (see prerequirement)
![](http://i.imgur.com/rkjhYnR.png)

This is the minimum required steps to setup a release build. Save the build definition and queue it.

[[Troubleshooting Builds]]
 
When your release build works, you can add automatic deploy to it. See [[Inmeta Auto Deploy]] for details on how to set this up  


