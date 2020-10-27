## Building from a Dockerfile

1- Make sure you have Docker installed (see Docker installation guide for: [MacOS](https://docs.docker.com/docker-for-mac/install/), [Ubuntu Linux](https://docs.docker.com/engine/install/ubuntu/) or [Windows](https://docs.docker.com/docker-for-windows/install/)). Also, make sure to [configure Docker to use sufficient resources](https://docs.docker.com/config/containers/resource_constraints/) (e.g., enough CPU cores).

2- Download the Dockerfile locally in some directory (we create one here):

``` bash
$ mkdir pFaces
$ cd pFaces
$ curl https://raw.githubusercontent.com/parallall/pFaces/master/Dockerfile -o Dockerfile
```

3- Build the Docker image (don't forget the DOT at the end):

``` bash
$ docker build -t pfaces/latest .
```

4- The building process will take proximately 10 minutes. During the build, you may receive some red-colored messages. They do not indicate errors, unless you receive an explicit red-colored error message. Once done, run the container and enter the interactive shell:

``` bash
$ docker run -it pfaces/latest
```

5- In the Docker image, we installed Oclgrind to simulate an OpenCL platform/device that utilizes all the CPU cores using threads. As we use Oclgrind inside Docker, pFaces commands **MUST** be preceded with the command: oclgrind. For example, to check available devices using Oclgrind and pFaces, run:

``` bash
/# oclgrind pfaces -CG -l
```



## Installation from Linux/MacOS binaries

1- Install the OpenCL drivers. You may consider the helper scripts in **pfaces-sdk/build-utils**.

2- Download and unpack latest release of pFace from the [pFaces releases section](https://github.com/parallall/pFaces).

3- Run the install script (install.sh) in from a terminal using your preferred sh, bash or dash.

## Installation from Windows binaries

1- Make sure you install the required drivers or OpenCL runtimes for the targeted devices.

2- Make sure you have [latest MS Visual C++ libraries](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads).

3- Download and unpack latest release of pFace from the [pFaces releases section](https://github.com/parallall/pFaces).

4- Run the install script (install.bat).

