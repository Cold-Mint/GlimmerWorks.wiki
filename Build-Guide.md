# GlimmerWorks Build Guide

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