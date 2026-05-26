This document explains how to build **GlimmerWorks** on different platforms.


> The build directory path must only contain ASCII characters and avoid spaces or special symbols, as non-ASCII characters or unusual symbols can cause errors during the build process. It is strongly recommended to use a simple English-only path for both the project and build directories to ensure a smooth and error-free compilation.


## [Optional]Establish a Local Mirror Repository

If Git pulls are slow when running CMake, you can configure Git to use a local mirror by running the following commands:

```
git config --global url."http://localhost:3000/".insteadOf https://github.com/
git config --global url."http://localhost:3000/skcms/".insteadOf https://skia.googlesource.com/
```
Note:
In this setup, all required repositories are mirrored locally. Git will automatically redirect requests to the local mirror, reducing external network traffic and significantly improving clone and fetch speeds.
You can use [Gitea](https://github.com/go-gitea/gitea) to create a local mirror repository.
## Linux Build
### Requirements

| Tool | Minimum Version | Notes |
|------|-----------------|-------|
| CMake | 3.28+ | Build system |
| C++ Compiler | C++26 support | GCC / Clang |
| Git | Any | Used for dependency fetching |
| Ninja | Any | Optional, but faster than make|


> Compiling on a linux system requires ensuring that the SDL build dependencies are complete. [sdl-build-dependencies](https://github.com/libsdl-org/SDL/blob/main/docs/README-linux.md#build-dependencies)

### Fedora / RHEL
> If your Fedora version still uses the classic dnf command, simply replace dnf5 with dnf.
Fedora 40+
```
sudo dnf5 install git cmake clang ninja-build protobuf freetype-devel libpng-static
```


Fedora 39
```
sudo dnf install git cmake clang ninja-build protobuf freetype-devel libpng-static
```
### Ubuntu / Debian

```
sudo apt update
sudo apt install git cmake clang ninja-build
```
### Arch Linux / Manjaro
```
sudo pacman -S --needed git cmake clang ninja
```
Clone the repository:

```
git clone https://github.com/Cold-Mint/GlimmerWorks.git
cd GlimmerWorks 
```

>If Ninja is not installed, CMake will fall back to Make.
In that case, replace ninja with make -j$(nproc).

Build with CMake Release
```
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cd build
ninja
```
Debug Build

```
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cd build
ninja
```
Run the program
```
./GlimmerWorks
```

Build tar.zst Package
```
cpack
```
Running these commands will execute the build script, which automatically packages the compiled binary
and all required resources into a compressed archive, for example:
```
GlimmerWorks_0.1.0_Debug_linux.tar.xz
```

This archive can be easily shared with other players or testers —
they only need to extract it and run the included executable to start playing,
without having to rebuild the project themselves.


## Android Build

>The document is outdated. We will make improvements to the Android compilation process in the future.

### Requirements

| Tool | Minimum Version | Notes |
|------|-----------------|-------|
| CMake | 3.28+ | Build system |
| C++ Compiler | C++26 support | GCC / Clang |
| Git | Any | Used for dependency fetching |
| Ninja | Any | Optional, but faster than make|
| Android Studio | Any | Recommended to install the latest version|

> After installing Android Studio, open SDK Manager → SDK Tools, and make sure the following components are checked:
> * NDK (Side by side)
> * CMake
> * Android SDK Command-line Tools

### Set Up Environment Variables

Assuming the NDK is installed at the default path:
```
export ANDROID_NDK_HOME=$HOME/Android/Sdk/ndk/<version>
```

You can add this line to your shell configuration file for convenience:

#### Fedora / RHEL

Add it to ~/.bash_profile

#### Ubuntu / Debian / Arch

Add it to ~/.bashrc or ~/.zshrc


#### Windows (PowerShell):

Add it to your PowerShell profile, for example:

```
notepad $PROFILE
```

Then insert the line:
```
setx ANDROID_NDK_HOME "C:\Users\<YourName>\AppData\Local\Android\Sdk\ndk\<version>"
```

### Create a Build Directory

Create a dedicated build directory for Android builds:

```
mkdir build-android
cd build-android
```

### Configure CMake Toolchain

Run the following command to generate your Android build files (using arm64-v8a as an example):

>Supported ABIs: arm64-v8a (recommended).
Other ABIs such as armeabi-v7a or x86_64 are not currently tested.

Debug

```
cmake .. \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Debug \
  -G Ninja
```

Release

```
cmake .. \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Release \
  -G Ninja
```

### Build the Project

Compile the project with:

```
ninja
```

You will get the file `libGlimmerWorks.so`. In the following steps, we will install it into the Android project.

### Clone Android Project
```
https://github.com/Cold-Mint/GlimmerWorksForAndroid.git
```
### Install the so library to the Android project

Set the script execution permission
```
chmod +x install.sh
```
Install the so library
```
./install.sh <android project path>
```

The so library can also be uninstalled.
```
chmod +x uninstall.sh
./uninstall.sh <android project path>
```

After installation is complete, open android studio to compile the apk.

## Windows Build

This part is written for cross-compilation from the Linux host to the Windows platform.

Fedora
```
sudo dnf5 install mingw64-gcc-c++ mingw64-freetype mingw64-protobuf mingw64-zlib-static
```

```
cmake -B build -DCMAKE_TOOLCHAIN_FILE=mingw64.cmake -G Ninja -DCMAKE_BUILD_TYPE=Release
```

***


这份文档详细说明了如何在不同的平台上构建`GlimmerWorks`。

> 构建目录路径只能包含 ASCII 字符，且应避免使用空格或特殊符号，因为非 ASCII 字符或不常见的符号可能会在构建过程中导致错误。强烈建议为项目和构建目录使用仅包含简单英文字符的路径，以确保编译过程顺利且无错误。


## [可选]建立本地镜像仓库
如果在运行 CMake 时 Git 的拉取操作速度很慢，您可以按照以下步骤配置 Git 以使用本地镜像：
```
git config --global url."http://localhost:3000/".insteadOf https://github.com/
git config --global url."http://localhost:3000/skcms/".insteadOf https://skia.googlesource.com/
```
注意:
在该配置方式下，所有必需的代码仓库均已在本地完成镜像。Git 会自动将请求重定向至本地镜像仓库，此举可减少外部网络流量，同时显著提升代码克隆（clone）和拉取（fetch）的速度。
你可以使用 [Gitea](https://github.com/go-gitea/gitea) 来创建本地镜像仓库。
## Linux 构建

### 要求

| 工具 | 最低版本 | 备注 |
|------|-----------------|-------|
| CMake | 3.28+ | Build system |
| C++ Compiler | C++26 support | GCC / Clang |
| Git | Any | Used for dependency fetching |
| Ninja | Any | Optional, but faster than make|


> 在 Linux 系统上进行编译时，需确保 SDL 构建依赖项完整配置。[sdl-build-dependencies](https://github.com/libsdl-org/SDL/blob/main/docs/README-linux.md#build-dependencies)

### Fedora / RHEL
> 若你的 Fedora 版本仍使用传统的 dnf 命令，只需将命令中的 dnf5 替换为 dnf 即可。
Fedora 40+
```
sudo dnf5 install git cmake clang ninja-build protobuf freetype-devel libpng-static
```
Fedora 39
```
sudo dnf install git cmake clang ninja-build protobuf freetype-devel libpng-static
```
### Ubuntu / Debian
```
sudo apt update
sudo apt install git cmake clang ninja-build
```
### Arch Linux / Manjaro
```
sudo pacman -S --needed git cmake clang ninja
```

克隆代码仓库：
```
git clone https://github.com/Cold-Mint/GlimmerWorks.git
cd GlimmerWorks 
```

>若未安装 Ninja 工具，CMake 会自动降级使用 Make 工具。此种情况下，只需将命令中的 ninja 替换为 make -j$(nproc) 即可。

采用 CMake 构建 Release 版本
```
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cd build
ninja
```
构建Debug版本

```
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cd build
ninja
```
运行该程序
```
./GlimmerWorks
```
构建 tar.zst 包
```
cpack
```
执行这些命令将会运行构建脚本，该脚本会自动将编译后的二进制文件以及所有必需的资源打包成一个压缩文件，例如：
```
GlimmerWorks_0.1.0_Debug_linux.tar.xz
```
这个存档文件可以轻松地与其他玩家或测试人员共享—
他们只需解压该文件并运行其中的可执行文件即可开始游戏，
而无需自己重新构建项目。


## Android 构建

> 文档已过时，我们将在未来对安卓编译的流程进行改进。

### 要求

| 工具 | 最低版本 | 备注 |
|------|-----------------|-------|
| CMake | 3.28+ | Build system |
| C++ Compiler | C++26 support | GCC / Clang |
| Git | Any | Used for dependency fetching |
| Ninja | Any | Optional, but faster than make|
| Android Studio | Any | Recommended to install the latest version|

> 安装 Android Studio 后，打开 SDK Manager → SDK Tools，并确保已勾选以下组件：
> * NDK (Side by side)
> * CMake
> * Android SDK Command-line Tools

### 配置环境变量

假设 NDK 已安装在默认路径下：
```
export ANDROID_NDK_HOME=$HOME/Android/Sdk/ndk/<version>
```
为方便使用，你可将此行代码添加至 Shell 配置文件中：

#### Fedora / RHEL

将其添加至~/.bash_profile 文件中
#### Ubuntu / Debian / Arch

将其添加至~/.bashrc 或 ~/.zshrc 文件中

#### Windows (PowerShell):

将其添加至你的 PowerShell 配置文件中，示例如下：

```
notepad $PROFILE
```
随后插入以下行：
```
setx ANDROID_NDK_HOME "C:\Users\<YourName>\AppData\Local\Android\Sdk\ndk\<version>"
```

### 创建构建目录
为 Android 构建创建专用的构建目录：

```
mkdir build-android
cd build-android
```

### 配置 CMake 工具链

执行以下命令生成 Android 构建文件（以 arm64-v8a 架构为例）：

>支持的应用二进制接口（ABI）：arm64-v8a（推荐）。armeabi-v7a、x86_64 等其他 ABI 目前尚未经过测试。

Debug

```
cmake .. \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Debug \
  -G Ninja
```

Release

```
cmake .. \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Release \
  -G Ninja
```

### 构建项目

执行以下命令编译该项目：

```
ninja
```

你将得到 `libGlimmerWorks.so` 文件。在后续步骤中，我们会将其安装到 Android 项目中。

### 克隆 Android 项目代码仓库
```
https://github.com/Cold-Mint/GlimmerWorksForAndroid.git
```
### 将该 so 库安装至 Android 项目中

设置脚本的执行权限
```
chmod +x install.sh
```
安装该 so 库
```
./install.sh <android project path>
```

该 so 库同样支持卸载操作。
```
chmod +x uninstall.sh
./uninstall.sh <android project path>
```
安装完成后，打开 Android Studio 编译生成 APK 安装包。

## Windows Build

本部分内容适用于从 Linux 主机向 Windows 平台进行交叉编译的场景。

Fedora
```
sudo dnf5 install mingw64-gcc-c++ mingw64-freetype mingw64-protobuf mingw64-zlib-static
```

```
cmake -B build -DCMAKE_TOOLCHAIN_FILE=mingw64.cmake -G Ninja -DCMAKE_BUILD_TYPE=Release
```
