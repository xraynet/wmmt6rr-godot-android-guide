# WMMT6RR — Godot Android Install & Resource Import Guide

> A fan-made, unofficial Android port built with the Godot engine. This repository hosts the bilingual (English / 中文) installation guide for installing the APK and importing the resource ZIP.
>
> 本仓库为一款饭制非官方 Godot 安卓移植版的双语安装指南，涵盖 APK 安装与资源 ZIP 导入流程。

## Disclaimer / 免责说明

This guide covers a **fan-made, unofficial Android port**. It is not affiliated with, endorsed by, or sponsored by the original game's publishers or rights holders. All game names, assets, and trademarks belong to their respective owners.

本指南对应一款**饭制非官方安卓移植版**，与原作发行方 / 权利方无关联，亦未获得其授权或背书；游戏名称、素材及商标均归各自权利人所有。

## Online preview / 在线预览

- GitHub Pages: <https://xraynet.github.io/wmmt6rr-godot-android-guide/>
- Repository: <https://github.com/xraynet/wmmt6rr-godot-android-guide>

The page includes an **EN / 中文** toggle in the top-right corner.
页面右上角可切换英文 / 中文。

## What the guide covers / 指南内容

1. **Install the APK** — Locate the installer in your file manager and tap it to install.
2. **Import the resource ZIP** — Launch the game, tap `Choose Resource ZIP`, select the resource pack, and wait for the import to finish.
3. **Enter the game** — Once resources are verified, the car-select screen loads.

## Screenshots / 截图

| File manager | Resource import | Car select |
| --- | --- | --- |
| ![File manager](assets/file-manager.jpg) | ![Resource import](assets/import-progress.jpg) | ![Car select](assets/car-select.jpg) |

## Repository structure / 仓库结构

```
.
├── index.html                       # Pages entry (guide page) / Pages 入口
├── wmmt6rr-godot-android-guide.html # Same guide, main source file / 指南主文件
└── assets/                          # Screenshots used by the guide / 截图素材
```

## Run locally / 本地预览

The page is fully static with no build step. Open `index.html` directly in a browser, or serve the folder locally:

页面为纯静态页面，无需构建。可直接用浏览器打开 `index.html`，或在目录下起本地服务：

```bash
# Python
python -m http.server 8000

# Then open http://localhost:8000
```

## Notes / 注意事项

- Keep the resource ZIP compressed — the game reads the ZIP directly; do not extract it.
- Leave enough free storage space for the resources installed during import.
- 保持资源 ZIP 压缩状态，解压后游戏将无法读取；并预留足够剩余存储空间。
