# Zygisk-Il2CppDumper

Il2CppDumper with Zygisk, dump il2cpp data at runtime, can bypass protection, encryption and obfuscation.

Forked from the [original project](https://github.com/Perfare/Zygisk-Il2CppDumper) by Perfare. This fork updates the GitHub Actions workflow to use the latest action versions (v4) for compatibility with current GitHub requirements.

[中文说明](#中文说明)

## How to Use

### Prerequisites

- [Magisk](https://github.com/topjohnwu/Magisk) v24 or later with Zygisk enabled
- For local builds: Android Studio with NDK 25.2.9519653 and CMake 3.22.1

### Build Module

#### Option 1: GitHub Actions (Recommended)

1. Fork this repository
2. Go to the **Actions** tab in your forked repo
3. In the left sidebar, click the **Build** workflow
4. Above the list of workflow runs, select **Run workflow**
5. Input the game package name and click **Run workflow**
6. Wait for the action to complete and download the artifact

#### Option 2: Android Studio

1. Clone or download the source code
2. Edit `module/src/main/cpp/game.h`, modify `GamePackageName` to the target game package name
3. Run the gradle task `:module:assembleRelease` to compile
4. The Magisk module zip will be generated in the `out` folder

### Install and Run

1. Install the generated module zip in Magisk
2. Reboot the device
3. Launch the target game
4. The dump file `dump.cs` will be generated at `/data/data/<GamePackageName>/files/`

## Build Requirements

| Component | Version |
|-----------|---------|
| Java | 11 |
| Android Gradle Plugin | 7.4.2 |
| NDK | 25.2.9519653 |
| CMake | 3.22.1 |
| Min SDK | 23 (Android 6.0) |
| Target SDK | 32 (Android 12L) |

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).

---

## 中文说明

Zygisk版Il2CppDumper，在游戏运行时dump il2cpp数据，可以绕过保护，加密以及混淆。

本项目fork自[原创项目](https://github.com/Perfare/Zygisk-Il2CppDumper)（作者：Perfare）。此fork更新了GitHub Actions工作流以使用最新的action版本（v4），以兼容当前GitHub的要求。

## 如何使用

### 前置要求

- 安装 [Magisk](https://github.com/topjohnwu/Magisk) v24以上版本并开启Zygisk
- 本地编译需要：Android Studio，NDK 25.2.9519653，CMake 3.22.1

### 生成模块

#### 方法一：GitHub Actions（推荐）

1. Fork这个项目
2. 在你fork的项目中选择 **Actions** 选项卡
3. 在左边的侧边栏中，单击 **Build**
4. 选择 **Run workflow**
5. 输入游戏包名并点击 **Run workflow**
6. 等待操作完成并下载

#### 方法二：Android Studio

1. 克隆或下载源码
2. 编辑 `module/src/main/cpp/game.h`，修改 `GamePackageName` 为目标游戏包名
3. 运行gradle任务 `:module:assembleRelease` 编译
4. Magisk模块zip包会生成在 `out` 文件夹下

### 安装与运行

1. 在Magisk里安装生成的模块zip包
2. 重启设备
3. 启动目标游戏
4. dump文件 `dump.cs` 会在 `/data/data/<游戏包名>/files/` 目录下生成

## 编译环境要求

| 组件 | 版本 |
|------|------|
| Java | 11 |
| Android Gradle Plugin | 7.4.2 |
| NDK | 25.2.9519653 |
| CMake | 3.22.1 |
| 最低SDK | 23 (Android 6.0) |
| 目标SDK | 32 (Android 12L) |

## 许可证

本项目使用 [GNU General Public License v3.0](LICENSE) 许可证。
