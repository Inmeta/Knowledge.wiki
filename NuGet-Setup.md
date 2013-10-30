**How to set up NuGet in a  solution**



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

There is a possibility for an an annoying error if you use ReSharper, see here for this issue:  [[ReSharper-Nuget Issue|wiki/How to fix a Resharper NuGet annoying error]]
