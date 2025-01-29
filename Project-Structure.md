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