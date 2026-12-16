# Blender Windows x64 离线依赖库

**[下载最新稳定版依赖库](https://github.com/hyf888/blender-win64-libs/releases/latest)** · [查看打包进度](https://github.com/hyf888/blender-win64-libs/actions/workflows/blender-win64-libs.yml)

本仓库为编译 Blender 提供 Windows x64 预编译第三方库的非官方离线包。内网电脑只需通过浏览器下载，无需安装 Git 或 Git LFS 来获取这些库。

## 下载与解压

1. 在发布页核对 Blender 版本。使用同版本的源码，发布说明中附有官方源码链接。
2. 下载同一发布中的**全部** `blender-…-windows_x64-partNN.zip`。每个 ZIP 都能独立打开。GitHub 自动生成的 `Source code` 只包含本仓库的工作流和说明。
3. 将每个 ZIP 分别解压到同一份 Blender 源码的根目录，即包含顶层 `CMakeLists.txt` 的文件夹。选择合并文件夹，避免额外生成以压缩包命名的目录。建议使用短路径，例如 `D:\blender`。
4. 确认依赖库位于 `D:\blender\lib\windows_x64\`。如需检查下载完整性，可用带 SHA-256 功能的图形工具与 `SHA256SUMS.txt` 比对。

## 自动更新

工作流每天北京时间 06:23 检查 [Blender 正式发布目录](https://download.blender.org/release/)，按版本号选择 Windows x64 正式版，再从源码标签读取 `lib/windows_x64` 的确切提交。版本与提交均已发布时跳过打包。仓库维护者也可从 Actions 页面点击 **Run workflow** 手动检查。

[官方预编译库](https://projects.blender.org/blender/lib-windows_x64) 的 LFS 文件在云端按长度与 SHA-256 校验，压缩包通过 CRC 检查后上传。保留上游文件的原有许可。包中不含 Git 历史、Visual Studio 或 Blender 安装程序。
