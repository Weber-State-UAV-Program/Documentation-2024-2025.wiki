This page covers how to install additional dependencies on the drone companion computer. 

# Dependencies
--- 
* MAVSDK
* uXRCE-DDS Agent
* OpenCV

## MAVSDK Installation

### 1. Install the necessary build requirements
```bash
sudo apt-get update
sudo apt-get install build-essential cmake git
```
 
### 2. Download MAVSDK from source

Download from source using git (the pre-build binaries of MAVSDK dont play nicely with the Raspberry Pi, it will need to be built from source)

```bash
git clone https://github.com/mavlink/MAVSDK.git
```

Update the git submodules
```bash
git submodule update --init --recursive
```

### 3. Configure MAVSDK before building

```bash
cmake -DCMAKE_BUILD_TYPE=Debug -Bbuild/default -S.
```

### 4. Build and Install

```bash
sudo cmake --build build/default --target install
```

> **INFO:**  More information on building and installing the MAVSDK Library can be found [here](https://mavsdk.mavlink.io/main/en/cpp/guide/build.html)

