# Plugin Setup

## 🔧 1. Clone or Add Plugin
Clone or download the plugin into your project’s `Plugins/` directory.

YourProject/
└── Plugins/
└── VlcMedia/

## 🧱 2. Regenerate & Build
Right-click `YourProject.uproject` → **Generate Visual Studio project files**

Then open `.sln` and build.

## 💡 C++ Module Setup

In your `.Build.cs` file, add:
```csharp
PublicDependencyModuleNames.AddRange(new string[] { "VlcMedia" });
In your code, include:

cpp
Copy
Edit
#include "VlcBlueprintLibrary.h"
#include "VlcMediaTexture.h"
