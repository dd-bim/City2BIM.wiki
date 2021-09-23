## Roadmap

- [Clone repository](#repro)
- Check & Update repository
- Testing, Updating & Debugging
- Git-Commit, Git-Push- & Git-Merge

### <a name="repro"/> **Clone repository**

This section briefly describes how to save the repository on your local machine. 

What do we need?

- Text editor ([Notepad++](https://notepad-plus-plus.org/downloads/))
- [Visual Studio (Community)](https://visualstudio.microsoft.com/de/vs/community/)
- [Git (for Windows)](https://gitforwindows.org/) (not needed, but also useful: [Tortoise Git](https://tortoisegit.org/))#
- ([Autodesk Revit](https://www.autodesk.de/education/edu-software/overview?sorting=featured&filters=individual))

###### How to start? 

(If you allready worked with Visual Studio - skip to step XY):

1. **Install Visual Studio** (VS) (to a preferred location). While installation you can choose some packages. If you have already installed VS you can use the "Visual Studio Installer" to update or install some packages (if missing). What do we need?

   1. .NET Desktop Development (.NET-Desktopentwicklung)
   2. Go to tab: Individual components (Einzelnze Komponenten)
      1. .NET Framework 4.8 SDK
      2. .NET SDK
      3. Package for specifying target versions of .NET Framework 4.8
      4. Git for Windows
      5. NuGet Package Manager (NuGet-Paket-Manager)
      6. C# and Visual Basic Roslyn-Compiler
      7. MSBuild
      8. Just-in-Time-Debugger
      9. C#/XAML for HTML5
      10. GitHub Extension for Visual Studio
   3. Got to tab: Language Packages (Sprachpakete) - you can also add some prefered packages (englisch / german...)

   Apply the "settings" via Change (Ändern). Note you can also add more (the packages listed above are only required for this project).

2. (Skip this step, if you )

3. Start "Visual Studio" on the right side there is a possibility "**Clone a repository**" through the context menu (header: "Get started"). 

   ![image-20210923103431721](C:\Users\bmace129\AppData\Roaming\Typora\typora-user-images\image-20210923103431721.png)

   Now go to the "[main page](https://github.com/dd-bim/City2BIM)" of the repository. The button "Code" hides the possibility to get the "git path". For "City2BIM-Repository" it should be: https://github.com/dd-bim/City2BIM.git. This one is need (as you can see in the picture above) to set the "*Repository location*".

   If needed set the "Path" to a custom location (via "Browse" button).

   After that you can **start** with "**Clone**"! --> The repository will be cloned right now (it may takes a moment).

4. Open the "*GeospatialEngineeringBIM.sln*".

   ![ErrorMessageGEMSolution](D:\00_Repositorys\City2BIM_Wiki\Resources\Dev\ErrorMessageGEMSolution.PNG)

   If this error message appears. This can be confirmed with "OK". 

   The extent of the development environment can be read here: [Link](BIMGIS-InteropLibs)

   In the *solution explorer* via "*Solution 'GeospatialEngineeringBIM'*" it is possible to build the whole solution (right mouse button ->  build solution). You can also build specific projects via the solution explorer.

![SlnStart](D:\00_Repositorys\City2BIM_Wiki\Resources\Dev\SlnStart.PNG)

Normally there should be no more error messages. Via the following page common issues & solutions can be read: [Link](Common-Issues)

