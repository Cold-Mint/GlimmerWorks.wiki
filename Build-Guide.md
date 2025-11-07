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

### Fedora / RHEL

Fedora 40+
```
sudo dnf5 install git cmake clang ninja-build
```

Fedora 39
```
sudo dnf install git cmake clang ninja-build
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
---

Clone the repository:

```
git clone https://github.com/Cold-Mint/GlimmerWorks.git
cd GlimmerWorks 
```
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