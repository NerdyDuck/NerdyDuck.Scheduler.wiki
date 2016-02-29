### NerdyDuck.Scheduler Wiki
# Modifying the project

This document explains the solution structure and explains the necessary software and preliminary steps to compile the project successfully.

In this document:
- [Software Prerequisites](#Software)
- [Projects](#Projects)
- [Preparations](#Preparations)
- [Adding localized resources](#Localization)

### <a href="#Software"></a>Software Prerequisites
- Visual Studio 2015 Update 1 or newer; Any edition will do.
- [Visual Studio Modeling SDK](https://msdn.microsoft.com/en-us/library/bb126259.aspx), otherwise the *SchedulerUniversal* project will not load.
- To compile the *SchedulerNuGet* project: [NuGet Packager extension](https://visualstudiogallery.msdn.microsoft.com/daf5c6db-386b-4994-bdd7-b6cd52f11b72))
- To compile the *SchedulerDoc* project: [Sandcastle help file builder](https://github.com/EWSoftware/SHFB)
- To sign the project output assemblies: Windows&reg; 10 SDK. Optional part of Visual Studio installation, make sure you have it installed.
- Optional: to keep the project's default editor settings (indents, line endings, etc.): [EditorConfig extension](https://visualstudiogallery.msdn.microsoft.com/c8bccfe2-650c-4b42-bc5c-845e21f963)

### <a href="#Projects"></a>Projects
#### SchedulerDesktop and SchedulerUniversal
*SchedulerDesktop* and *SchedulerUniversal* create the desktop and UWP library versions of *NerdyDuck.Scheduler*. All code files are located in the *SchedulerUniversal* project, and linked into the *SchedulerDesktop* project, with some exceptions, where platform differences require a different coding approach (e.g. for the `Scheduler` class). All other platform specific differences used in both projects are included or excluded using conditional compilation symbols. The *SchedulerDesktop* project sets the `WINDOWS_DESKTOP` symbol during compilation, the *SchedulerUniversal* project the `WINDOWS_UWP` symbol.

When the project configuration is set to Release, the output assemblies are signed using *signtool.exe* from the Windows&reg; SDK, using a Software Publisher Certificate (SPC) stored in the Windows&reg; Certificate store. If you want to remove the error messages during compilation that occur due to the failed signing, you can either remove the post-build task in the project file, or create your own SPC (either a self-signed test certificate or a proper one from a certificate authority) and install it into your certificate store. More information about SPCs can be found [here](https://msdn.microsoft.com/en-us/library/windows/hardware/ff552299).

#### SchedulerNuGet
*SchedulerNuGet* creates a NuGet package, (using the [NuGet Packager extension](https://visualstudiogallery.msdn.microsoft.com/daf5c6db-386b-4994-bdd7-b6cd52f11b72)) including the library for both the UWP and the desktop platform, and a symbols NuGet package for use in a symbol server. The URLs for both NuGet feed and symbol server feed are stored in the *NuGet.config* file.

#### SchedulerDoc
The *SchedulerDoc* project uses [Sandcastle help file builder](https://shfb.codeplex.com/) (SHFB) to compile markdown pages for the wiki on GitHub, but other output formats (website, CHM file, etc.) can be created as well.

#### SchedulerDesktopTests and SchedulerUniversalTests
*SchedulerDesktopTests* and *SchedulerUniversalTests* provide complete unit tests for both platforms.

#### Examples
:exclamation: **Work in progress**.
The *ExampleCsharpDesktop* and *ExampleVBDesktop* projects located in the *Examples* folder show a simple but complete usage of the library.

### <a href="#Preparations"></a>Preparations
There are two necessary files that are not included in the repository: the strong name key (*NerdyDuck.snk*) used to sign all assemblies in the project, and a x.509 certificate used to sign the app package of *SchedulerUniversalTests*. You can ignore the missing PFX file, if do not intend to compile the *SchedulerUniversalTests* project, but you need a new strong name key for all projects. You can use the *make_certs.bat* batch file located in the root folder of the repository to create the strong name key and a PKCS#12 certificate container (*TemporaryKey.pfx*), that your can select in the *Package.appxmanifest* of *SchedulerUniversalTests* to sign it. If you want to create the files manually, the batch file may give you some guidance on how it is done. **Note:** The batch file requires the latest Windows&reg; SDK.

After creating the missing files, the library projects will compile, but the unit test projects may still fail to compile, because they access internal fields and methods of the tested libraries, which is possible because the libraries are decorated with the `InternalsVisibleToAttribute`. But as the strong name key has changed, the key defined in those attributes (a very long hex value) does not match anymore.
To get the new key, use the strong name tool found in the Windows&reg; SDK on one of the newly compiled libraries. Open a command line window and execute the following in the output folder of one of the projects:

``"%WindowsSDK_ExecutablePath_x86%sn.exe" -Tp NerdyDuck.Scheduler.dll``

Copy the returned public key and paste it into the `[assembly: InternalsVisibleTo("...")]` line in the *AssemblyInfo.cs* file in both test projects. Don't forget to remove the line breaks and any white space. After that, the unit test projects will also compile.

### <a href="#Localization"></a>Adding localized resources
Currently, the *NerdyDuck.Scheduler* library is only localized in English (en-US, the default assembly language), and German (de-DE). If you should happen to do a translation into another language, it would be great to send me a pull request with the translated resource, or contact me by any means, so I can integrate the new language.

Adding a new localized resource to the project is a bit tricky, because, at the moment, Visual Studio does not provide a simple way to share text resources between desktop and UWP projects. Desktop projects can only use .resx files, while UWP projects only understand .resw files. The funny thing is, both files use the same XML structure to store string resources. There's only one difference: .resw files can only contain string resources, while .resx may also contain binary resources (like images or icons).

So, this project uses .resw files (as they are the common denominator between the platforms) to store string resources. For the universal project (*SchedulerUniversal*), localization is done using the standard pattern for localization in UWP projects. Multiple *Resources.resw* files are stored in a directory structure using the language names as folder names, like in the picture below.

![UWP localization structure](UWP_Localization1.png "UWP localization structure")

If you want to add a new language, create a new subfolder in the *Strings* folder, named like the language you want to add (e.g. fr-FR for French in the region of France), then copy one of the existing *Resources.resw* files into the folder, and translate the strings in the copied file. Compiling the project will add the new language to the *NerdyDuck.Scheduler.pri* localization file.

Adding the new language resource file to the desktop project (*SchedulerDesktop*) requires a bit of manual editing of the project file. If you have the [Productivity Power Tools](https://visualstudiogallery.msdn.microsoft.com/34ebc6a2-2777-421d-8914-e29c1dfa7f5d) extension installed, just right click the project in the Visual Studio solution explorer and select 'Power Commands -> Edit project file' to open the project file in the editor. Otherwise, unload the project first, and then right click the project to edit the project file.

In the project file, find an `ItemGroup` node containing elements named `ResWFiles`:

```XML
<ItemGroup>
  <ResWFiles Include="..\SchedulerUniversal\Strings\en-US\Resources.resw">
    <Link>Properties\en-US\Resources.resw</Link>
    <ResourceName>NerdyDuck.Scheduler.Properties.Resources</ResourceName>
  </ResWFiles>
  <ResWFiles Include="..\SchedulerUniversal\Strings\de-DE\Resources.resw">
    <Link>Properties\de-DE\Resources.resw</Link>
    <ResourceName>NerdyDuck.Scheduler.Properties.Resources.de-DE</ResourceName>
  </ResWFiles>
</ItemGroup>
```

Add a new `ResWFiles` node to the `ItemGroup` for a new language. The easiest way is to copy and paste the entry for the German language and replace the language code name (de-DE) with the code name for your new language. Save the project file, reload and recompile the project, and you should have a new satellite assembly for your language.

If you want to know how those custom `ResWFiles` elements are compiled into the main assembly and the satellite assemblies, have a look at the BeforeBuild-Target at the end of the project file.

The resources are accessed using the `Properties.Resources` class, which is created by the *Resources.tt* T4 template file. The template reads all entries from the Resources.resw file (en-US version), and creates properties for the entries, along with the scaffolding to access the resource file, for both the desktop and universal project. I used build targets from the [Visual Studio Modeling SDK](https://msdn.microsoft.com/en-us/library/bb126259.aspx), so the template is evaluated every time the project is compiled. As the desktop project has a link to the generated *Resources.cs* file, a build dependency for the universal project is set in the solution file, so the template will be recreated also if the desktop project is compiled.