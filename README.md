# ICS Host Tools (Windows x64)

[English](#english) | [中文](#中文)

---

<a id="中文"></a>
## 中文

本仓库打包了在 **Windows x64** 开发机上构建 **NuttX 强类型驱动固件** 与 **.NET 10 NativeAOT C# 嵌入式应用** 所需的全部宿主机基础工具与 Visual Studio 2026 扩展插件（支持完全离线安装）。

### 文件清单

| 文件 / 目录 | 说明 |
| :--- | :--- |
| `Git-2.56.1.2-64-bit.exe` | Git 客户端（用于在线拉取/管理模块仓库） |
| `cmake-3.31.11-windows-x86_64.msi` | CMake 构建系统 |
| `ninja.exe` | Ninja 高速构建工具 |
| `python-3.14.4-amd64.exe` | Python 3（运行设备树 / 符号表 / 链接脚本工具，并通过 `pip install pyocd` 安装烧录调试后端） |
| `xpack-arm-none-eabi-gcc/` | **定制版 ARM GCC 13.3.1（已启用单片机 TLS 支持，NativeAOT 必需）** |
| `ICS.EmbeddedStudio.VsExtension.vsix` | Visual Studio 2026 插件（已内置 ICS 嵌入式工作台 GUI 与 CLI `ics-studio.exe`） |
| `ICS.EmbeddedStudio.ProjectWizard.vsix` | Visual Studio 2026 项目创建向导与进程内硬件调试桥（MIEngine Debug Bridge） |

### 安装步骤

> **前提**：请先安装 **Visual Studio 2026**（并勾选 **.NET 10+ SDK / .NET 桌面开发**；如需开发底层 C/C++ 固件，同时勾选 **使用 C++ 的桌面开发**）。

1. **安装 Git**
   - 双击运行 `Git-2.56.1.2-64-bit.exe`，保持默认选项安装即可。
2. **安装 CMake**
   - 双击运行 `cmake-3.31.11-windows-x86_64.msi`。
   - **重要**：安装向导中务必勾选 **`Add CMake to the system PATH for all users`**（或当前用户 PATH）。
3. **部署 Ninja（关键小技巧）**
   - 直接把 `ninja.exe` **复制到 `cmake.exe` 所在的同一目录**（通常为 `C:\Program Files\CMake\bin\` 或 `C:\CMake\bin\`）。
   - 因为 `cmake.exe` 所在目录已经加入系统 `PATH`，这样无需再单独配置 `ninja.exe` 的环境变量。
4. **安装 Python 3 与 pyOCD**
   - 双击运行 `python-3.14.4-amd64.exe`。
   - **重要**：首页底部务必勾选 **`Add python.exe to PATH`** 后再点击安装。
   - 安装完成后打开 PowerShell / 终端，执行以下命令安装硬件烧录与调试后端 **pyOCD**（全局只需执行一次，所有工程共用）：
     ```powershell
     pip install pyocd
     ```
     （国内网络可加镜像源：`pip install pyocd -i https://pypi.tuna.tsinghua.edu.cn/simple`）
5. **放置定制版 TLS `arm-none-eabi-gcc`**
   - 将整个 `xpack-arm-none-eabi-gcc/` 文件夹复制到固定且不含中文/空格的路径（例如 `D:\Tools\xpack-arm-none-eabi-gcc\`）。
   - **无需**强行加入系统 `PATH`（避免与电脑上已有的 STM32CubeIDE / Keil 普通版 GCC 冲突），下一步在 ICS 嵌入式工作台里显式指定即可。
6. **安装 Visual Studio 2026 插件**
   - 先**关闭所有 Visual Studio 2026 窗口**，依次双击 `ICS.EmbeddedStudio.VsExtension.vsix` 与 `ICS.EmbeddedStudio.ProjectWizard.vsix` 完成安装。
   - 如需命令行安装：
     ```powershell
     & "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\VSIXInstaller.exe" ".\ICS.EmbeddedStudio.VsExtension.vsix" ".\ICS.EmbeddedStudio.ProjectWizard.vsix"
     ```
7. **在 ICS 嵌入式工作台中指定 TLS 版 ARM GCC 并体检**
   - 重新打开 Visual Studio 2026 → 顶部菜单 **`扩展 (Extensions)` → `ICS 嵌入式工作台` → `打开 ICS 嵌入式工作台`**；
   - 切到左侧 **「工程与环境」** 页，在顶部 **环境体检** 卡片的 **`ARM GCC`** 行点击 **「指定目录」**，选中第 5 步放置的 `xpack-arm-none-eabi-gcc` 目录（会自动写入 `%LOCALAPPDATA%\IcsStudio\ics-studio.props`）；
   - 确认 6 项基础工具（`Git`、`.NET SDK`、`ARM GCC`、`CMake`、`Ninja`、`Python 3`）全部亮绿灯，即可在 **「C# AOT SDK」** 或 **「在线包目录」** 中安装所需 SDK 与模块开始开发！

---

<a id="english"></a>
## English

This repository bundles the Windows x64 host prerequisites and Visual Studio 2026 extension required to build **NuttX Typed Driver Framework firmware** and **.NET 10 NativeAOT C# embedded applications** (fully offline-capable).

### Contents

| File / Directory | Description |
| :--- | :--- |
| `Git-2.56.1.2-64-bit.exe` | Git client for cloning/updating module repositories |
| `cmake-3.31.11-windows-x86_64.msi` | CMake build generator |
| `ninja.exe` | Ninja build tool |
| `python-3.14.4-amd64.exe` | Python 3 (device-tree / symbol / linker tools, plus `pip install pyocd` for probe flashing & debugging) |
| `xpack-arm-none-eabi-gcc/` | **Custom ARM GCC 13.3.1 built with MCU TLS support (required for NativeAOT)** |
| `ICS.EmbeddedStudio.VsExtension.vsix` | Visual Studio 2026 extension (bundles the ICS Embedded Studio GUI & CLI `ics-studio.exe`) |
| `ICS.EmbeddedStudio.ProjectWizard.vsix` | Visual Studio 2026 Project Wizard & in-process MIEngine Debug Bridge |

### Installation Steps

> **Prerequisite**: Install **Visual Studio 2026** with **.NET 10+ SDK / .NET Desktop Development** (and **Desktop development with C++** if building C/C++ firmware).

1. **Install Git**
   - Run `Git-2.56.1.2-64-bit.exe` with default options.
2. **Install CMake**
   - Run `cmake-3.31.11-windows-x86_64.msi`.
   - **Important**: Select **`Add CMake to the system PATH for all users`** (or current user).
3. **Install Ninja (Recommended Tip)**
   - Copy `ninja.exe` directly into the **same directory as `cmake.exe`** (typically `C:\Program Files\CMake\bin\` or `C:\CMake\bin\`).
   - Since CMake's `bin` directory is already on `PATH`, `ninja` becomes available automatically with no extra environment variable setup.
4. **Install Python 3 & pyOCD**
   - Run `python-3.14.4-amd64.exe`.
   - **Important**: Check **`Add python.exe to PATH`** before clicking Install.
   - Open a terminal and install the **pyOCD** probe flashing/debugging backend once globally:
     ```powershell
     pip install pyocd
     ```
5. **Place the Custom TLS-Enabled `arm-none-eabi-gcc`**
   - Copy the `xpack-arm-none-eabi-gcc/` folder to a stable ASCII path without spaces (for example, `D:\Tools\xpack-arm-none-eabi-gcc\`).
   - You do **not** need to add it to system `PATH` (avoiding conflicts with standard STM32CubeIDE / Keil GCC toolchains).
6. **Install the Visual Studio 2026 Extensions**
   - **Close all Visual Studio 2026 instances**, then double-click `ICS.EmbeddedStudio.VsExtension.vsix` and `ICS.EmbeddedStudio.ProjectWizard.vsix` to install.
7. **Configure TLS ARM GCC & Verify Environment**
   - Open Visual Studio 2026 → **`Extensions` → `ICS Embedded Studio` → `Open ICS Embedded Studio`**.
   - Go to the **Environment** tab, click **Browse** on the **ARM GCC** row in the **Environment Doctor** card, and select your `xpack-arm-none-eabi-gcc` directory (saved to `%LOCALAPPDATA%\IcsStudio\ics-studio.props`).
   - Confirm all 6 checks (`Git`, `.NET SDK`, `ARM GCC`, `CMake`, `Ninja`, `Python 3`) are green, then install the **C# AOT SDK** or firmware modules to start building!
