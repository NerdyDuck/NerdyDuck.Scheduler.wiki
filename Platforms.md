### NerdyDuck.Scheduler Wiki
# Platforms and Packages
The project is aimed at two platforms:
- The **Universal Windows Platform (UWP)** for Windows&reg; 10 and later, to be used in Windows&reg; Store Apps and [Windows&reg; 10 IoT](https://dev.windows.com/en-us/iot).
- **Classic desktop applications** using .NET Framework 4.6.0 and later, for services and desktop clients.

To use the full potential of both platforms, while avoiding redundant duplication of code, the source code of all classes resides in the UWP project (*SchedulerUniversal*) and is linked into the desktop project (*SchedulerDesktop*).
Differences between the platforms in shared types (mainly the ability to serialize classes in desktop applications) are included (or excluded) using the *WINDOWS_DESKTOP* and *WINDOWS_UWP* conditional compilation symbols.

#### How to get
- Use the NuGet package from my [MyGet](https://www.myget.org) feed: [https://www.myget.org/F/nerdyduck-release/api/v3/index.json](https://www.myget.org/F/nerdyduck-release/api/v3/index.json]). The package is designed to reference the assemblies matching your project type.
- If you need to debug the library, get the debug symbols from the same feed: [https://www.myget.org/F/nerdyduck-release/symbols/](https://www.myget.org/F/nerdyduck-release/symbols/).
- Download the binaries from the [Releases](../../releases/) page.
- Clone the repository and compile the libraries yourself (see [Modifying the project](Develop) for requirements).

All packages contain the assemblies for both platforms, as well as IntelliSense XML files. The UAP assemblies are available for the x86, x64 and ARM platforms. The desktop assemblies are compiled for "any platform".