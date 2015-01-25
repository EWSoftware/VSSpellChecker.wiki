Welcome to the **EWSoftware Visual Studio Spell Checker** project developer Wiki.

- [System Requirements](#system-requirements)
- [Folder Layout](#folder-layout)
- [Building and Debugging the Projects](#building-and-debugging-the-projects)
- [Making a Donation](#making-a-donation)

## System Requirements
In order to build the Visual Studio Spell Checker projects you will need the following tools:

* Visual Studio 2010 SP1 or later (Required to build the C# projects for the extension)
* Visual Studio SDK for your version of Visual Studio (Required for VSPackage development)
* VSPackage Builder Extension (Required by the VSPackage project, VS 2010 only.  I am planning on removing this requirement soon.)
* NuGet Package Manager Extension (Required to download the NuGet packages used by the main project)

## Folder Layout
*Deployment* - This folder contains the deployment resources (the installer and all related files)

*Source* - This folder contains the source code for all of the projects.

## Building and Debugging the Projects
To build the projects, open the solution file (_\*.sln_) for your version of Visual Studio in the
*Source\\* folder and build it.  You can also run the *MasterBuild.bat* script from a command prompt
to build the project.

In order to debug the project:

* Set the *VSSpellChecker* project as the default project and then open its project properties.
* Go to the **Debug** category.
* For the **Start Action** option, set it to **Start external program**, click the "..." button after the text box, navigate to the installation folder for your version of Visual Studio and select the *devenv.exe* file in that folder (i.e. *C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\devenv.exe*).
* For the **Command line arguments** option, enter the value `/rootsuffix Exp`.
* When you run the project, it should start a new instance of Visual Studio using the experimental instance settings.

## Making a Donation
If you would like to support this project, you can make a donation of any amount you like by clicking on the
PayPal donation button below. If you would prefer to donate via check or money order (USD), please send me an
e-mail at Eric@EWoodruff.us and I will reply with my mailing address.

[![Make donations with PayPal - It's fast, free and secure!](http://ewsoftware.github.io/SHFB/media/PayPal.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=29KUXTJR48CRE)

The above method of donating is secure. PayPal guarantees your privacy and security. I never receive details
of your payment other than the amount, your name, e-mail address, and any optionally entered information.

Thanks to those of you that have made a donation. It is much appreciated!

