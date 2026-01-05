This document explains how to build **GlimmerWorks** on different platforms.

---

## Linux Build

### Requirements

| Tool | Minimum Version | Notes |
|------|-----------------|-------|
| CMake | 3.28+ | Build system |
| C++ Compiler | C++26 support | GCC / Clang |
| Git | Any | Used for dependency fetching |
| Ninja | Any | Optional, but faster than make|
| protobuf-devel | Any | Required during cmake compilation. |
| protobuf-compiler | Any | Used to compile proto into c++ code. |


> Compiling on a linux system requires ensuring that the SDL build dependencies are complete. [sdl-build-dependencies](https://github.com/libsdl-org/SDL/blob/main/docs/README-linux.md#build-dependencies)

### Fedora / RHEL
> If your Fedora version still uses the classic dnf command, simply replace dnf5 with dnf.
Fedora 40+
```
sudo dnf5 install git cmake clang ninja-build protobuf-devel protobuf-compiler
```


Fedora 39
```
sudo dnf install git cmake clang ninja-build protobuf-devel protobuf-compiler
```
### Ubuntu / Debian

```
sudo apt update
sudo apt install git cmake clang ninja-build protobuf-devel protobuf-compiler
```
### Arch Linux / Manjaro
```
sudo pacman -S --needed git cmake clang ninja protobuf-devel protobuf-compiler
```
---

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

Build tar.xz Package
```
chmod +x build.sh
./build.sh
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

### Requirements

| Tool | Minimum Version | Notes |
|------|-----------------|-------|
| CMake | 3.28+ | Build system |
| C++ Compiler | C++26 support | GCC / Clang |
| Git | Any | Used for dependency fetching |
| Ninja | Any | Optional, but faster than make|
| Android Studio | Any | Recommended to install the latest version|
| protobuf-devel | Any | Required during cmake compilation. |
| protobuf-compiler | Any | Used to compile proto into c++ code. |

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

---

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

### Donwload

[Jetbrains Clion](https://www.jetbrains.com/clion/)

Clion will help you build your project.

### Clone the repository

```
git clone https://github.com/Cold-Mint/GlimmerWorks.git
```

Clion will automatically execute CMakeLists.txt

