**How to set up NuGet in a  solution**

Note:  NuGet 2.7 and VS/TFS 2013 changes the rules of the game. You no longer need to set up automatic restore, in fact, you should avoid setting it up.
You should also convert older setups to not use the old procedure, follow the guidelines in this article:  http://geekswithblogs.net/terje/archive/2014/06/11/converting-projects-to-use-automatic-nuget-restore.aspx 

To set up multiple nuget repositories, add a .NuGet folder with a single nuget.config, 

`<?xml version="1.0" encoding="utf-8"?>
<configuration>

  <solution>

    <add key="disableSourceControlIntegration" value="true" />

  </solution>

  <packageSources>

    <add key="NuGet official package source" value="http://nuget.org/api/v2/" />

    <add key="OurInternal" value="http://internal.nugetserver.url/nuget" />

  </packageSources>

</configuration>`

The first solution tag is for TFS VC, and prevents the packages folder being added to source control. If you use Git, you can skip this setting.
The packagesources is where you add multiple sources, f.ex. adding your own internal server. If you do, add the official nuget url there too.



###OUTDATED INFO BELOW:

Nuget 2.7 has changed the way it works with regards to restore - to a better way, but it is not fully supported by TFS build yet. 
If you use the nuget.target file as mentioned below, it will not hit you. 
We will fix the build templates soon so that you don't need to do the Enable Restore described below.  

When setting up NuGet in a solution:

1. Make sure you don't check in the packages under your packages folder. We are going to set it up so that they are automatically restored instead.
2. Go to the solution, and right click it.

The right-click option in the solution creates this file pair (or triplet).  
![](http://i.imgur.com/J7lnmQE.png)

I normally delete the Nuget.exe.  It IS installed on the TF Service (and you can do so on your own on-premises TFS server too), no need to overpopulate the repo’s with exes.

And then, open the Nuget.targets file, and change the two properties marked to True

![](http://i.imgur.com/IeB0AtE.png)

You should also set RequireRestoreConsent to false.

Or, go to Tools/Options, and check the box as shown below:
![](http://i.imgur.com/BS1VY36.png)

When you work with packages, use the Solution Package Manager (from f.e. Tools/Library Package Manager).  Choose Manage packages from there to add the packages to multiple projects by need, or to download others. 
If there is a need to download updates, you will get information about that in the same dialog.

If you use a Git repo, ensure you have the packages folder in the .gitignore file.

If you use the TFS VC, you need a nuget.config file with an appropriate setting:
 
   ` <?xml version="1.0" encoding="utf-8"?>
<configuration>
  <solution>
    <add key="disableSourceControlIntegration" value="true" />
  </solution>`
 
The easiest way to get this in is to use the Enable Restore option above.

**Tip**:

There is a possibility for an an annoying error if you use ReSharper, see here for this issue:  [[ReSharper-Nuget Issue|How to fix a Resharper NuGet annoying error]]