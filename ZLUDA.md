ZLUDA (CUDA Wrapper) for AMD GPUs in Windows

### Warning

ZLUDA does not fully support PyTorch in its official build. So ZLUDA support is so tricky and unstable. Support is limited at this time.
Please don't create issues regarding ZLUDA on github. Feel free to reach out via the ZLUDA thread in the help channel on discord.

## Installing ZLUDA for AMD GPUs in Windows.

#### Note
_This guide assumes you have [git and python](https://github.com/vladmandic/automatic/wiki/Installation#install-python-and-git) installed, have used SD.Next before, and are comfortable using the command prompt, navigating Windows Explorer, renaming files and folders, and working with zip files._

#### Compatible GPUs
A list of compatible GPUs can be found [here](https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html).
If your GPU is not on the list, then you'll be unable to use ZLUDA.  

Note: If you have an integrated GPU (iGPU), you may need to disable it, or use the `HIP_VISIBLE_DEVICES` environment variable. Learn more [here](https://github.com/vosen/ZLUDA?tab=readme-ov-file#hardware).

### Install or Update SD.Next
Install SD.Next and run it. Once the UI is up and running, quit out.

`git clone https://github.com/vladmandic/automatic`  
then  
`webui.bat --use-directml --autolaunch`

or Update SD.Next

(from a current SD.Next install folder)  
`git pull`  

_Note: ZLUDA functions best in Diffusers Backend, where certain Diffusers-only options are available_  

### Install HIP SDK
Install HIP SDK 5.7.1 from https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html

### Install ZLUDA
Download the latest ZLUDA.zip from https://github.com/lshqqytiger/ZLUDA/releases/ and unzip it to a recognisable folder.
_Note: Due to the way `zluda.exe` hooks certain .dll files, Windows Defender may report this zip containing a virus. Since SD.Next doesn't use `zluda.exe` you can safely allow `ZLUDA.zip` on your system. You can also delete the `zluda.exe` file from your system, if you like.)_
_You can view the VirusTotal report [here](https://www.virustotal.com/gui/file/9d30876e129b388e268921cd0be13c6a96e98c597289dd339769fb3c3902ba58?nocache=1)._

### Add folders to PATH
Add the ZLUDA folder and `%HIP_PATH%bin` to your PATH.  
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows

### Install CUDA Torch
Open Command Prompt/Terminal in SD.Next folder.

Run these one at a time;  
`.\venv\Scripts\activate`  
`pip uninstall torch torchvision torch-directml -y`  
`pip install torch==2.2.0 torchvision --index-url https://download.pytorch.org/whl/cu118`

### Replace .dll files
From ZLUDA's folder, make a copy of `cublas.dll`, `cusparse.dll` and `nvrtc.dll`.

Rename like this:
- `cublas.dll` → `cublas64_11.dll`
- `cusparse.dll` → `cusparse64_11.dll`
- `nvrtc.dll` → `nvrtc64_112_0.dll`

Copy these to files to `sdnext_install_folder\venv\Lib\site-packages\torch\lib`, overwriting files that are there.

### Replace HIP SDK library files for GPU architectures gfx1031 and gfx1032
Go to https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html and find your GPU model.  
If your GPU model has a ✅ in both columns then skip to [Compilation, Settings, and First Generation](https://github.com/vladmandic/automatic/wiki/ZLUDA#compilation-settings-and-first-generation).    
If your GPU model has an ❌ in the HIP SDK column (LLVM targets gfx1031 and gfx1032) follow the instructions below;  

1. Go to `%HIP_PATH%bin\rocblas`
2. Rename `library` to something else, like `origlibrary`
3. Download [ROCmLibs.zip](https://github.com/brknsoul/ROCmLibs/raw/main/ROCmLibs.zip?download=)
4. Open the zip file.
5. Drag and drop the `library` folder from ROCmLibs.zip into `%HIP_PATH%bin\rocblass` (The folder you opened in step 1).
6. Reboot PC

### Compilation, Settings, and First Generation
Start SD.Next (`webui.bat --use-cuda --debug --autolaunch`)  
Head on over to the System Tab and open Compute Settings. Change the Attention optimization method to Dynamic Batch-matrix-matrix. Apply, Shutdown and Restart SD.Next.  
Now try to generate something.  
This should take a fair while (10-15mins, or even longer; some reports state over an hour) to compile, but this compilation should only need to be done once.  
Note: There will be no progress bar, as this is done by ZLUDA and not SD.Next. Eventually your image will start generating.

### Experimental Speed Increase Using deepcache (optional)
Open cmd in your SD.Next folder  
Run `venv\scripts\activate`  
Run `pip install deepcache`  
Close cmd window.  

Start SD.Next, head on over to System Tab > Compute Settings.  
Scroll down to "Model Compile" and tick the 'Model', 'VAE', and 'Text Encoder' boxes.  
Select "deep-cache" as your Model compile backend.  
Apply and Shutdown.
