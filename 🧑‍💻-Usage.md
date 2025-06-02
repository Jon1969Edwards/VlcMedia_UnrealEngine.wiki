
```markdown
# Plugin Usage

## 📘 Blueprint Setup

### ✅ Create Media Assets
1. Right-click → *Media → Media Player*
   - ✔ “Video output Media Texture”
2. Name them `MyPlayer` and `MyPlayer_Video`

### 🎨 Create Material
1. Right-click → *Material*
2. Set it to **Unlit**
3. Plug `MyPlayer_Video` into the **Emissive Color**
4. Add scalar param for intensity if desired

### 🔧 Blueprint Flow

- On `BeginPlay`:
  - Open Source on `MediaPlayer`
  - Create Dynamic Material Instance from your TV mesh
  - Set texture param `MyPlayer_Video` using **Get Vlc Video Texture**
  - Assign material to TV mesh


```
BeginPlay

     └─ Open Source (Media Player)

          └─ Create Dynamic Material Instance

               ├─ Set Texture Parameter Value (MyPlayer_Video)

                    └─ Set Material
```

## 💻 C++ Example
cpp
UMaterialInstanceDynamic* DynMat = UMaterialInstanceDynamic::Create(Material, this);
UTexture* VlcTex = UVlcBlueprintLibrary::GetVlcVideoTexture();
DynMat->SetTextureParameterValue("MyPlayer_Video", VlcTex);
MyMesh->SetMaterial(0, DynMat);
```

➡️ Continue to [Troubleshooting](Troubleshooting)