```bash
/
├── .github                                 # GitHub Config Files
│   ├── ISSUE_TEMPLATE                      # Issue Templates
│   ├── workflows                           # Workflow to build the project after every commit
│   ├── CONTRIBUTING.md                     # Contribution Guidelines
│   └── PULL_REQUEST_TEMPLATE.md            # Pull Request Template
├── src
│   ├── AUnlocker.cs                        # Main Mod File where Harmony is initialized to apply all patches
│   ├── AUnlocker.csproj                    # C# Project File, contains PackageReferences and project info
│   ├── AccoutPatches.cs                    # Code to patch Account-related features
│   ├── ChatPatches.cs                      # Code to patch Chat-related features
│   ├── CosmeticsPatches.cs                 # Code to patch Cosmetics-related features
│   └── OtherPatches.cs                     # Code to patch other features
├── .gitignore                              # Specifies untracked files that git should ignore
├── AUnlocker.sln                           # Microsoft Visual Studio Solution file
├── LICENSE                                 # License
├── README.md                               # Information on Features, Releases and Installation
├── build.cake                              # Build Script for GitHub actions (build automation)
├── icon.png                                # Banner Image displayed on README.md
└── nuget.config                            # Configure NuGet package sources 
``` 
Releases:
``` 
/
├── BepInEx
│   ├── core                                # Core BepInEx assemblies
│   ├── config                              # Config files, where AUnlocker.cfg is located. This folder is generated the first time you run the game.
│   ├── patchers                            # Preload-time patchers that modify assemblies before the game loads them. More info: https://docs.bepinex.dev/articles/dev_guide/preloader_patchers.html
│   └── plugins                             # Installed mod dlls (including AUnlocker.dll)
├── dotnet                                  # .NET runtime files. BepInEx runs on the .NET Framework.
├── .doorstop_version                       # Tells you which version of Doorstop is installed
├── changelog.txt                           # Info on which BepInEx version you have and what has been changed
├── doorstop_config.ini                     # Configuration for Doorstop
├── steam_appid.txt                         # With this, you can launch the game from the .exe
└── winhttp.dll                             # Unity Doorstop, used to run C# code before Unity. It uses DLL Hijacking by overriding the system winhttp library. 
```