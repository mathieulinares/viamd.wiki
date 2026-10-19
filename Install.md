# Install

VIAMD runs on Windows, macOS and Linux. Look for a binary matching your platform and architecture on the [release page](https://github.com/scanberg/viamd/releases/). If no suitable binary is available, build from source.

The wiki's updated controls follow the current development code. A release built earlier may not contain them.

## Windows

Download and extract the appropriate release archive. Run VIAMD from the extracted folder so its accompanying resources remain available. Choose the correct architecture rather than assuming every Windows binary is interchangeable.

## Linux

### Step 1: Clone the repository

Fetch submodules too:

```sh
git clone --recurse-submodules https://github.com/scanberg/viamd.git
cd viamd
```

### Step 2: Install dependencies

The current build requires **CMake 3.27 or newer**, a C/C++ toolchain supporting C++20, OpenGL development files and the X11 dependencies used by GLFW. The application requests an OpenGL 4.1 core context.

On Ubuntu/Debian, install the development packages:

```sh
sudo apt-get install build-essential cmake pkg-config libgl1-mesa-dev libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libgtk-3-dev
```

Check `cmake --version`: an older distribution's packaged CMake may not meet the minimum. For the optional HDF5 readers or quantum-chemistry module, also install:

```sh
sudo apt-get install libhdf5-dev
```

The default Linux file-dialog backend is GTK3, including on KDE. It does not use the older Zenity backend. An alternative portal backend can be selected with `-DVIAMD_NFD_USE_PORTAL=ON`, but requires a working desktop portal service and its build dependencies; GTK3 is preferable in remote sessions without that service.

Other Linux distributions need the equivalent compiler, CMake, OpenGL, X11 and GTK3 development packages.

### Step 3: Configure using CMake

For a standard build:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

To include the quantum-chemistry module and HDF5 readers:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DVIAMD_ENABLE_QM=ON
```

`VIAMD_ENABLE_QM` is the current option. The older `VIAMD_ENABLE_VELOXCHEM` name is a deprecated compatibility alias. The separate `MD_ENABLE_VLX` option is no longer needed.

To enable only the HDF5 readers without the full QM module, use `-DMD_ENABLE_HDF5=ON`. Molden reading does not require HDF5. See [File formats](File-formats) for which formats depend on it.

### Step 4: Build

```sh
cmake --build build --parallel
```

### Step 5: Run

```sh
./build/bin/viamd
```

## Mac

Use the appropriate release for Apple Silicon or Intel when available. The current source defaults to a minimum deployment target of macOS 13.

If macOS blocks a trusted downloaded application because it is unsigned, the quarantine attribute can be removed in a terminal:

```sh
xattr -dr com.apple.quarantine /path/to/viamd.app
```

Only do this for a download whose source you trust.

To build, install Apple's Command Line Tools and CMake 3.27 or newer. A full Xcode installation is not required. For example, with [Homebrew](https://brew.sh/):

```sh
xcode-select --install
brew install cmake
```

Clone recursively as above, then configure and build:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
./build/bin/viamd
```

For the optional QM module, install HDF5 (`brew install hdf5`) and configure with `-DVIAMD_ENABLE_QM=ON`. To produce an application bundle, also set `-DVIAMD_CREATE_MACOSX_BUNDLE=ON`.

GPU acceleration on macOS uses Metal. When Apple's Metal compiler is available, its kernels are compiled during the build; otherwise embedded source is compiled on first use.

## Updating VIAMD

With your local changes committed or otherwise protected:

```sh
git pull --ff-only
git submodule update --init --recursive
cmake -S . -B build
cmake --build build --parallel
```

Updating the submodules matters: the main repository records the mdlib version it needs. Reconfiguring also picks up new build requirements.
