
---

### 🧯 `Troubleshooting`

```markdown
# Troubleshooting

## 🔌 Plugin Not Found

Make sure:
- Plugin folder is named **VlcMedia**
- `.uplugin` is in that folder
- It's inside `/Plugins/` in your project

## 🧊 Editor Freezes

You're likely accessing the MediaTexture from the **Render Thread**.

**Fix**: Wrap texture updates inside `ENQUEUE_RENDER_COMMAND` in `FVlcMediaPlayer::DisplayCallback`.

## 🕳️ Black Screen

Check:
- Your Material uses **Emissive Color**
- Texture is applied as **Param2D**
- Material is assigned at runtime

## 🪵 Enable Logging

In `VlcMediaModule.cpp`:

```cpp
#if UE_BUILD_DEBUG
Args.Add("--file-logging");
Args.Add("--verbose=3");
Args.Add("--logfile=" + FPaths::Combine(FPaths::ProjectLogDir(), TEXT("vlc_debug.log")));
#endif
