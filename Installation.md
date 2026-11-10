## Building from a Dockerfile

1. Make sure you have Docker installed (see the official Docker installation guides for [macOS](https://docs.docker.com/desktop/setup/install/mac-install/), [Ubuntu Linux](https://docs.docker.com/engine/install/ubuntu/), or [Windows](https://docs.docker.com/desktop/setup/install/windows-install/)). Also ensure Docker is configured with sufficient CPU and memory resources for your workloads.

2. Download the [pFaces Dockerfile](https://raw.githubusercontent.com/parallall/pFaces/master/Dockerfile) into a local directory:

```bash
mkdir pFaces
cd pFaces
curl -sLO https://raw.githubusercontent.com/parallall/pFaces/master/Dockerfile
```

3. Build the Docker image (based on Ubuntu 24.04 with PoCL OpenCL and pre-built `pFaces` `v1.5`):

```bash
docker build -t pfaces/latest .
```

4. Start an interactive container shell (note the image's default command prints `pfaces -h`):

```bash
docker run -it --rm pfaces/latest bash
```

5. The Docker image pre-installs **PoCL** (`pocl-opencl-icd`) as the CPU OpenCL runtime and configures `PFACES_ROOT`, `PFACES_SDK_ROOT`, and `PATH` under `/opt/pfaces`. Run `pfaces` directly inside the container to verify available devices:

```bash
pfaces -CG -l
```

## Installation from Linux / macOS Binaries

1. Ensure an OpenCL runtime/driver is installed on your machine (for example, `ocl-icd-opencl-dev` and `pocl-opencl-icd` on Ubuntu/Debian; macOS includes OpenCL via Apple's system framework; helper scripts are also included under `pfaces-sdk/buildtools/`).
2. Download and unpack the archive for your platform (`Linux-x86_64`, `Linux-aarch64`, or `macOS-arm64`) from the [latest release](https://github.com/parallall/pFaces/releases/latest) of pFaces.
3. Run the installer script from a terminal inside the extracted directory:

```bash
# System-wide install (creates /usr/bin/pfaces on Linux or /usr/local/bin/pfaces on macOS)
sudo sh ./install.sh

# Or isolated non-root install:
PFACES_INSTALL_PREFIX=$HOME/.local sh ./install.sh
```

4. Restart your shell (or `source "$PFACES_INSTALL_PREFIX/pfaces_env.sh"` for isolated installs) so `PFACES_SDK_ROOT` and `pfaces` are available, then verify with `pfaces -h`.

## Installation from Windows Binaries

1. Make sure you install the required OpenCL drivers or runtimes for your target CPU/GPU devices (helper scripts are located in `pfaces-sdk\buildtools\windows\`).
2. Make sure you have the [latest Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) installed.
3. Download and unpack `pFaces-1.5-Windows.zip` from the [latest release](https://github.com/parallall/pFaces/releases/latest) of pFaces.
4. Open an **Administrator** Command Prompt in the extracted directory and run `install.bat` (installs the `pfaces.bat` launcher and sets `PFACES_SDK_ROOT`). Verify in a new terminal with `pfaces -h`.
