This document explains how to build **GlimmerWorks** on different platforms.

这份文档详细说明了如何在不同的平台上构建**GlimmerWorks**。


> The build directory path must only contain ASCII characters and avoid spaces or special symbols, as non-ASCII characters or unusual symbols can cause errors during the build process. It is strongly recommended to use a simple English-only path for both the project and build directories to ensure a smooth and error-free compilation.

> 构建目录路径只能包含 ASCII 字符，且应避免使用空格或特殊符号，因为非 ASCII 字符或不常见的符号可能会在构建过程中导致错误。强烈建议为项目和构建目录使用仅包含简单英文字符的路径，以确保编译过程顺利且无错误。

## [Optional]Establish a Local Mirror Repository

If Git pulls are slow when running CMake, you can configure Git to use a local mirror by running the following commands:

如果在运行 CMake 时 Git 的拉取操作速度很慢，您可以按照以下步骤配置 Git 以使用本地镜像：

```
git config --global url."http://localhost:3000/".insteadOf https://github.com/
git config --global url."http://localhost:3000/skcms/".insteadOf https://skia.googlesource.com/
git config --global url."http://localhost:3000/chromium/".insteadOf https://chromium.googlesource.com/chromium/
git config --global --add url."http://localhost:3000/chromium/".insteadOf https://chromium.googlesource.com/chromium/src/third_party/
git config --global url."http://localhost:3000/chromium/linux-syscall-support".insteadOf https://chromium.googlesource.com/linux-syscall-support.git
```
Note:

注意:

In this setup, all required repositories are mirrored locally. Git will automatically redirect requests to the local mirror, reducing external network traffic and significantly improving clone and fetch speeds.
You can use [Gitea](https://github.com/go-gitea/gitea) to create a local mirror repository.

在该配置方式下，所有必需的代码仓库均已在本地完成镜像。Git 会自动将请求重定向至本地镜像仓库，此举可减少外部网络流量，同时显著提升代码克隆（clone）和拉取（fetch）的速度。
你可以使用 [Gitea](https://github.com/go-gitea/gitea) 来创建本地镜像仓库。

## Linux Build

> Compiling on a linux system requires ensuring that the SDL build dependencies are complete. [sdl-build-dependencies](https://github.com/libsdl-org/SDL/blob/main/docs/README-linux.md#build-dependencies)

> 在 Linux 系统上进行编译时，需确保 SDL 构建依赖项完整配置。[sdl-build-dependencies](https://github.com/libsdl-org/SDL/blob/main/docs/README-linux.md#build-dependencies)

### Fedora / RHEL

> If your Fedora version still uses the classic dnf command, simply replace dnf5 with dnf.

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
sudo apt install git cmake clang ninja-build
```
### Arch Linux / Manjaro
```
sudo pacman -S --needed git cmake clang ninja
```

Clone the repository:

克隆仓库：

```
git clone https://github.com/Cold-Mint/GlimmerWorks.git
cd GlimmerWorks 
```

> If Ninja is not installed, CMake will fall back to Make.
In this case, replace `ninja` with `make -j$(nproc)`.
Add `-DSNAPSHOT_BUILD=ON` if you need to build a snapshot version.

> 如果未安装 Ninja，CMake 将回退到 Make。  
在这种情况下，请将 `ninja` 替换为 `make -j$(nproc)`。
如果需要构建快照版本请加上 `-DSNAPSHOT_BUILD=ON`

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

执行以下命令即可运行构建脚本，该脚本会自动将编译生成的程序文件以及全部所需资源打包为压缩包，示例如下：
```
GlimmerWorks_0.1.0_Debug_linux.tar.xz
```

This archive can be easily shared with other players or testers —
they only need to extract it and run the included executable to start playing,
without having to rebuild the project themselves.

这份压缩包可以很方便地分享给其他玩家或测试人员 —— 他们只需解压文件，运行包里自带的可执行程序就能直接游玩，无需自行重新编译构建项目。


## Android Build

>The document is outdated. We will make improvements to the Android compilation process in the future.

>本文档内容已过时。我们后续会对安卓平台的编译流程进行优化改进。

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

Download the IDE:

下载IDE：

https://visualstudio.microsoft.com/

Optional module selection: Desktop development with C++

可选模块选择 使用C++的桌面开发。

```
"c:\program files\microsoft visual studio\18\community\common7\ide\commonextensions\microsoft\cmake\CMake\bin\cmake.exe" `
>> -B "C:\Projects\GlimmerWorks\build" `
>> -DCMAKE_CXX_COMPILER=cl `
>> -DCMAKE_C_COMPILER=cl `
>> -DCMAKE_BUILD_TYPE=Release `
>> -S "C:\Projects\GlimmerWorks"
```

```
& "c:\program files\microsoft visual studio\18\community\common7\ide\commonextensions\microsoft\cmake\CMake\bin\cmake.exe" --build "C:\Projects\GlimmerWorks\build" --config Release
```