# Plugin Setup

## 🔧 1. Install the Plugin

Clone or copy the plugin folder into your project:

YourProject/

     └── Plugins/

          └── VlcMedia/

perl
Copy
Edit

Then restart the Unreal Editor.

## 🧱 2. Generate Project Files

Right-click your `.uproject` → *Generate Visual Studio project files*

Then open the `.sln` and build the project in Visual Studio.

## 🔌 3. C++ Module Setup

In your `.Build.cs` file:

```csharp
PublicDependencyModuleNames.AddRange(new string[] { "VlcMedia" });
In your C++ files:

cpp
Copy
Edit
#include "VlcBlueprintLibrary.h"
#include "VlcMediaTexture.h"
```

➡️ Continue to [Usage](Usage)