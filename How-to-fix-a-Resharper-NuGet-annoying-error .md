Using NuGet in Visual Studio together with ReSharper may sometimes lead you into an annoying error where ReSharper indicates your code has an error, but the solution builds just fine.

This may happen if you have a set of NuGet packages, and you either restore them, or delete them and restore again.  Your code ends up looking like this, note the red missing functions, which comes from the Moq library - which is downloaded from NuGet:

![](http://i.imgur.com/saStrCe.png)

while the Build message is still fine:

![](http://i.imgur.com/yGE5ynC.png)

This [stackoverflow question](http://stackoverflow.com/questions/15713167/resharper-can-not-resolve-symbol-even-when-project-builds) gives some different approaches to solve this, but my experience have been that the ReSharper Suspend-Resume trick most often solves the issue:

Go to Tools/Options/ReSharper
Press Suspend:

![](http://i.imgur.com/KhYr85e.png)

When this is done the error markers disappear, since ReSharper now is inactive.

Then just press Resume again:

![](http://i.imgur.com/6EaXeog.png)

