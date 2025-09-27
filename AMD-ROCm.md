# AMD ROCm

To use **AMD ROCm** with **SD.Next** you need to 
1. Install ROCm libraries first.  
2. Run SD.Next with `--use-rocm` flag to force it to install appropriate version of `torch`.  

> [!IMPORTANT]  
> AMD ROCm is officially supported for specific AMD GPUs.  

> [!IMPORTANT]  
> Currently, PyTorch support on Windows is not officially maintained by PyTorch team. See [AMD's announcement](https://www.amd.com/en/resources/support-articles/release-notes/RN-AMDGPU-WINDOWS-PYTORCH-PREVIEW.html) for more information.  

> [!WARNING]  
> Unofficial support for other platforms is provided by the community and **SD.Next** does not guarantee it will work.  
> Use of any third-party libraries is at your own risk.    

- For preview support on Windows platform, see [ROCm on Windows](#rocm-on-windows) section.  
- For unofficial support for Windows platform, see [ZLUDA](https://github.com/vladmandic/sdnext/wiki/ZLUDA) page.  

## ROCm on Linux

### Install Guide for Ubuntu 24.04

Install ROCm:
```
sudo apt update
wget https://repo.radeon.com/amdgpu-install/6.4.3/ubuntu/noble/amdgpu-install_6.4.60403-1_all.deb
sudo apt install ./amdgpu-install_6.4.60403-1_all.deb
sudo amdgpu-install --usecase=rocm
sudo usermod -a -G render,video $LOGNAME
```  

Install git and python:
```shell
sudo apt install git python3 python3-dev python3-venv python3-pip
```

### Install Guide for Ubuntu 22.04  

Simply change the wget line from "noble" to "jammy" if using Ubuntu 22.04.  

### Install Guide for openSUSE Tumbleweed

Install prerequisites:
```shell
sudo zypper in python312-devel python312-virtualenv python312-pip patterns-devel-base-devel_basis
```

Add the [ROCm repository](https://build.opensuse.org/project/show/science:GPU:ROCm) (not official, but maintained by AMD employees):
```shell 
sudo zypper ar obs://science:GPU:ROCm/openSUSE_Factory ROCm
sudo zypper ref # Answer "ultimately trust"
``` 

Install the relevant packages (there is no pattern so you must install them all manually):
```shell
sudo zypper in rocm-runtime \
    miopen rccl rocblas amdsmi \
    hipblaslt hiprand hipcub \
    hipsolver hipfft rocm-cmake \
    rocm-compilersupport \
    rocm-llvm-filesystem \
    rocm-clang-runtime-devel \
    hipcub-devel rocm-hip-devel \
    libhipfft0-devel libhipsolver0-devel \
    libhipsparse1-devel rocthrust-devel \
    librocfft0 rocm-core rocrand rocsolver 
```

This procedure should also work for Leap based distributions and Slowroll (change the relevant lines for the distribution, check the repository page for details), but they haven't been tested.

**NOTE**: This installs also the build dependencies for flash-attention. 

### Install Guide for Arch Linux

Install ROCm and git:  
```shell
sudo pacman -S rocm-hip-runtime git
```

Install Python 3.12 (or anything between 3.10 and 3.13):  
```shell
sudo pacman -S base-devel python-pip python-virtualenv
git clone https://aur.archlinux.org/python312.git
cd python312
makepkg -si
cd ..
export PYTHON=python3.12

# remove the package builder residuals:
# rm -rf python312
```

Install ROCm SDK:  
> [!NOTE]
> ROCm SDK is optional. Only required for building flash atten or similar custom kernels.  
> ROCm SDK uses 26 GB of disk space.  
```shell
sudo pacman -S rocm-hip-sdk libxml2-legacy gcc14 gcc14-libs
```

### Running SD.Next with ROCm locally   

Open the terminal in a folder you want to install SD.Next and install SD.Next from Github with this command:  
```shell
git clone https://github.com/vladmandic/sdnext
```

Then enter into the sdnext folder:  
```shell
cd sdnext
```

Then run SD.Next with this command:  
```shell
./webui.sh --use-rocm
```

> [!NOTE]
> It will install the necessary libraries at the first run so it will take a while depending on your internet.  

## Running SD.Next with Docker for ROCm  

Checkout the [Docker wiki](https://github.com/vladmandic/sdnext/wiki/Docker) if you want to build a custom Docker image.  

> [!NOTE]
> Installing ROCm on your system is not required when using Docker as Docker has no access to it anyway.  

Using Docker with a prebuilt image:  

```
export SDNEXT_DOCKER_ROOT_FOLDER=~/sdnext
sudo docker run -it \
  --name sdnext-rocm \
  --device /dev/dri \
  --device /dev/kfd \
  -p 7860:7860 \
  -v $SDNEXT_DOCKER_ROOT_FOLDER/app:/app \
  -v $SDNEXT_DOCKER_ROOT_FOLDER/python:/mnt/python \
  -v $SDNEXT_DOCKER_ROOT_FOLDER/data:/mnt/data \
  -v $SDNEXT_DOCKER_ROOT_FOLDER/models:/mnt/models \
  -v $SDNEXT_DOCKER_ROOT_FOLDER/huggingface:/root/.cache/huggingface \
  disty0/sdnext-rocm:latest
```

> [!NOTE]
> It will install the necessary libraries at the first run so it will take a while depending on your internet.  
> Resulting docker image will use 3.2 GB disk space (uncompressed) for the docker image and 20 GB for the venv.

## ROCm performance tuning on Linux

### MIOpen database tuning 

On first use, when using a resolution for the first time, or when upgrading Pytorch versions, ROCm runs a series of benchmarks to select the most efficient approach. This can lead to slow (up to 5-8 minutes) startup times, in particular if you use a refine pass at high resolution, but it only happens once per resolution (subsequent runs are much faster). If for any case this is undesirable, you can set the environment variable `MIOPEN_FIND_MODE` to `FAST`. This will reduce a lot the startup time on first use at the price of worse performance when generating.
On the other hand, for best performance during generation (but slower startup on first use), you can set the variable `MIOPEN_FIND_ENFORCE` to `SEARCH`. 

### Reduce VRAM consumption

If you use the `bf16` data type (*Settings > Compute Settings > Execution Precision > Device precision type*), which is autodetected on RDNA3 and newer cards, there is the chance that VRAM usage will be very high (16+ GB) when decoding the final image and when upscaling with non-latent upscalers. To workaround the problem, ensure to set `Device precision type` as `fp16`, and disable VAE upcasting in *Variational Auto Encoder > VAE upcasting*. 
Setting `fp16` has also a noticeable improvement on performance. 

### Composable Kernel (CK) Flash attention

On RDNA3 hardware (RX 7000 series), you can set the option to use CK Flash Attention for improved performance in *Compute Settings > Cross Attention > SDP Options* by toggling `CK Flash attention` and restarting SD.Next. Notice that enabling this option requires `rocm-hip-sdk` installed as it will download and compile an additional Python package from source on startup. 
 
In case you want to install it manually, activate the virtual environment then run `pip`:  
```
pip install --no-build-isolation git+https://github.com/Disty0/flash-attention@navi_rotary_fix
```

## ROCm on Windows

### Windows PyTorch Preview

AMD [released](https://www.amd.com/en/resources/support-articles/release-notes/RN-AMDGPU-WINDOWS-PYTORCH-PREVIEW.html) the first official preview version of PyTorch.

1. Install [Git](https://git-scm.com/downloads/win) and [Python **3.12**](https://www.python.org/downloads/release/python-3137/).
2. Install [AMD Software: PyTorch on Windows Preview Edition 25.20.01.14 Driver for Windows® 11](https://drivers.amd.com/drivers/amd-software-adrenalin-edition-25.20.01.14-win10-win11-pytorch-windows-preview-combined.exe).
3. Open the terminal in a folder you want to install SD.Next and install SD.Next from GitHub with this command:
```shell
git clone https://github.com/vladmandic/sdnext
```
4. Enter into the sdnext folder:
```shell
cd sdnext
```
5. Switch to dev branch:
```shell
git switch dev
```
6. Make sure that you are up to date.
```shell
git pull
```
7. Run SD.Next with this command:
```shell
./webui.bat --use-rocm
```

### TheRock PyTorch

1. Install [Git](https://git-scm.com/downloads/win) and [Python 3.12](https://www.python.org/downloads/release/python-3137/).
2. Open the terminal in a folder you want to install SD.Next and install SD.Next from GitHub with this command:
```shell
git clone https://github.com/vladmandic/sdnext
```
3. Enter into the sdnext folder:
```shell
cd sdnext
```
4. Create Python virtual environment.
```shell
python3 -m venv venv
```
5. Install ROCm SDK package. Replace `[REPLACE_THIS]` with gfx110X-dgpu, gfx1151, gfx120X-all, gfx94X-dcgpu, or gfx950-dcgpu depending on your card.
```shell
./venv/Scripts/activate
pip3 install rocm rocm-sdk-core rocm-sdk-libraries-[REPLACE_THIS] --index-url https://rocm.nightlies.amd.com/v2-staging/[REPLACE_THIS]
```
6. Switch to dev branch:
```shell
git switch dev
```
7. Make sure that you are up to date.
```shell
git pull
```
8. Run SD.Next with this command:
```shell
./webui.bat --use-rocm
```