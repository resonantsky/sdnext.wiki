ZLUDA (CUDA Wrapper) for AMD GPUs in Windows

### Warning

ZLUDA does not fully support PyTorch in its official build. So ZLUDA support is so tricky and unstable. Support is limited at this time.
Please don't create issues regarding ZLUDA on github. Feel free to reach out via the ZLUDA thread in the help channel on discord.

## Installing ZLUDA for AMD GPUs in Windows.

#### Note
_This guide assumes you have [git and python](https://github.com/vladmandic/automatic/wiki/Installation#install-python-and-git) installed, have used SD.Next before, and are comfortable using the command prompt, navigating Windows Explorer, renaming files and folders, and working with zip files._

#### Compatible GPUs
A list of compatible GPUs can be found [here](https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html).
If your GPU is not on the list, you may need to build your own roclabs,please follow the instructions in last steps.  
_(Note: including intergrated GPUs)_  

Note: If you have an integrated GPU (iGPU), you may need to disable it, or use the `HIP_VISIBLE_DEVICES` environment variable. Learn more [here](https://github.com/vosen/ZLUDA?tab=readme-ov-file#hardware).

### Install ZLUDA
ZLUDA is now auto-installed, and automatically added to PATH, when starting webui.bat with `--use-zluda`.

### Install HIP SDK
Install HIP SDK 5.7 from https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html  
So long as your regular AMD GPU driver is up to date, you don't need to install the PRO driver HIP SDK suggests.

### Add folders to PATH
Add `%HIP_PATH%bin` to your PATH.  
https://github.com/brknsoul/ROCmLibs/wiki/Adding-folders-to-PATH  

_Note: `%HIP_PATH%bin` typically relates to `"C:\Program Files\AMD\ROCm\5.7\bin"`, assuming Windows is installed on C:._


### Replace HIP SDK library files for GPU architectures gfx1031 and gfx1032
Go to https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html and find your GPU model.  
If your GPU model has a ✅ in both columns then skip to [Compilation, Settings, and First Generation](https://github.com/vladmandic/automatic/wiki/ZLUDA#compilation-settings-and-first-generation).    
If your GPU model has an ❌ in the HIP SDK column (LLVM targets gfx1031 and gfx1032) follow the instructions below;  

1. Go to `%HIP_PATH%bin\rocblas`
2. Rename `library` to something else, like `origlibrary`
3. Download [ROCmLibs.zip](https://github.com/brknsoul/ROCmLibs/raw/main/ROCmLibs.zip?download=)
4. Open the zip file.
5. Drag and drop the `library` folder from ROCmLibs.zip into `%HIP_PATH%bin\rocblas` (The folder you opened in step 1).
6. Reboot PC

If your GPU model not in the HIP SDK column or not availalbe in the above list, follow the instructions in Last steps to build your own RocblasLibs; 

### Install or Update SD.Next
Install SD.Next;

`git clone https://github.com/vladmandic/automatic`  
then  
`cd automatic`  
then  
`webui.bat --use-zluda --debug --autolaunch`
<br /><br />

or Update SD.Next

(from a current SD.Next install folder)  
`venv\scripts\activate`  
`pip uninstall -y torch-directml torch`  
`deactivate`  
`git pull`  
`webui.bat --use-zluda --debug --autolaunch --reinstall`  
_(after running successfully once, you can remove `--reinstall`)_  

_Note: ZLUDA functions best in Diffusers Backend, where certain Diffusers-only options are available_  

### Compilation, Settings, and First Generation
After the UI starts, head on over to System Tab > Compute Settings  
Set "Attention optimization method" to "Dynamic Attention BMM"  
Now, try to generate something.  
This should take a fair while (10-15mins, or even longer; some reports state over an hour) to compile, but this compilation should only need to be done once.  
Note: There will be no progress bar, as this is done by ZLUDA and not SD.Next. Eventually your image will start generating.


***

## Experimental Settings

#### Sections below are _optional_ and _highly experimental_, and aren't required to start generating images. Ensure you can generate images first _before_ trying these.

### Experimental Speed Increase Using deepcache (optional)

Start SD.Next, head on over to System Tab > Compute Settings.  
Scroll down to "Model Compile" and tick the 'Model', 'VAE', and 'Text Encoder' boxes.  
Select "deep-cache" as your Model compile backend.  
Apply and Shutdown, and restart SD.Next.

### Enabling ZLUDA DNN (partial support)

This is PARTIAL and INCOMPLETE support of a performance library, ZLUDA DNN. Most of the cases, trying this will waste your time.

1. Checkout `dev` branch.
2. Download `ZLUDA.zip` from [v3.7-pre5-dnn](https://github.com/lshqqytiger/ZLUDA/releases/tag/v3.7-pre5-dnn), and unpack it upon your ZLUDA folder. (default: `path/to/sd.next/.zluda`)
3. Replace `path/to/sd.next/venv/Lib/site-packages/torch/lib/cudnn64_8.dll` with `path/to/sd.next/.zluda/cudnn.dll`. (rename `cudnn.dll` and overwrite `torch/lib/cudnn64_8.dll`)
4. Download `5.7.zip` from the same release, and unpack it upon your HIP SDK folder. (`%HIP_PATH%`)
5. Tick `Enable ZLUDA DNN`, and restart webui.

#### Simple Comparison

RX 7900 XTX, not a optimal settings.

- without DNN: 16.66 ~ 16.9it/s
- with DNN: 17.1 ~ 17.4it/s

## Last steps ,Extra: if you do not need build roclabs or already have library ,please skip this .
make sure have the listed software available on you PC (On windows,Linux is not apply to this approach )
1. Visual Studio 2022
1. Python
1. Strawberry Perl
1. CMake
1. Git
1. HIP SDK ( mentioned in first step)
1. Download 
[ rocblas ]( https://github.com/ROCm/rocBLAS) and [ Tensile ]( https://github.com/ROCm/Tensile)（ download Tensile 4.38.0 for ROCm 5.7.0 ( latest) on windows)， replace ` CMakeLists.txt ` if you download the ` tensile 4.38.0 `from release page please replace `cmakeLists` in `Tensile/tree/develop/Tensile/Source/lib/CMakeLists.txt ` with this [  CMakeLists.txt  ](https://github.com/ROCm/Tensile/tree/develop/Tensile/Source/lib/CMakeLists.txt), put in same fold , eg , `rocm`( more information from  [  rocm official guide   ](https://rocmdocs.amd.com/projects/rocBLAS/en/latest/Windows_Install_Guide.html))

Download [ Tensile-fix-fallback-arch-build.patch ]( https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU-/blob/main/Tensile-fix-fallback-arch-build.patch) place in `Tensile` folder .for example` C:\ROCM\Tensile-rocm-5.7.0`
open the terminal in `Tensile-rocm-5.7.0  `

	git apply Tensile-fix-fallback-arch-build.patch

in the rocm/rocBLAS , run 
     
	 python rdeps.py

( if you encounter any mistakes , try to google and fix with it or try it again  )
after done . try next step

	python rmake.py -a "gfx1101;gfx1103" --lazy-library-loading --no-merge-architectures -t "C:\rocm\Tensile-rocm-5.7.0

the`gfx1101,gfx1103`change  to your` gpu or apu namber `.

After successful compilation, rocblas.dll will be generated in the `build\release\staging folder`. On my computer, the file path is `C:\ROCM\rocBLAS-rocm-5.7.0\build\release\staging\rocblas.dll`

In addition, some Tensile data files will also be produced in: `C:\ROCM\rocBLAS-rocm-5.7.0\build\release\Tensile\library`

To compile HIP SDK programs that use hipBLAS/rocBLAS, you gotta replace the rocblas.dll file in the SDK with the one you just made yourself, Then,  Place `rocblas.dll `into `C:\Program Files\AMD\ROCm\5.7\bin` and the Tensile data files in the `rocblas\library folder`, relative to the `rocblas.dll `file (which is at `C:\Program Files\AMD\ROCm\5.7\bin\rocblas\library`, innit?). Once that's done, your program should run smooth as silk on the designated graphics card"

Note: you need to change coresponding data in`Tensile/Common.py` in tensile library .change data in `" globalParameters["SupportedISA"]" `and `"CACHED_ASM_CAPS"` add data of your`gpu number` .and choose the simliar gpu achetecture. eg `RND3`, then copy and put below with your gpu number and others availble gpu data . if you want more perfect , you may try to use the data availbe in` rocBLAS\library\src\blas3\Tensile\Logic\asm_full `, change the data in their , eg, `navi32,31 , `you may build a new fold there name` navi 3x `, copy the files in` navi32`to `navi 3x`, then open the vs code or visual studio or any other code editor to replace the gpu number .save it . and use` navi 3x` in your ` Tensile/Common.py`in terms of  `"CACHED_ASM_CAPS" `.
All done .