# Process/Visual query
Visual query subsection of the Process tab contains tools to use Visual Question Answering interrogation of images using Vision Language Models.

Currently supported models:
* Moondream 2
* GiT Textcaps
* GIT VQA
  * Base
  * Large
* Blip
  * Base
  * Large
* ViLT Base
* Pix Textcaps
* MS Florence 2
  * Base
  * Large

## Microsoft Florence 2

### Flash Attention 2 installation for Windows users:

For users on Windows the automatic installation may fail, requiring you to install it manually in venv using python.

https://github.com/bdashore3/flash-attention/releases

For windows users unwilling to build their own Flash Attention 2 the fork repository given above contains prebuilt wheels for it's installation, the correct file must be chosen depending on the Python, Torch and Cuda version of your installation.

![Screenshot 2024-06-24 013925](https://github.com/vladmandic/automatic/assets/63501758/571c19b8-c791-459b-a98d-dd8a0973c33c)

Note: The CUDA 12.2 version of the wheels in the repo are compatible with CUDA 12.1.

Instructions:
* Download the chosen wheel (.whl) file from the above github repo
* Open terminal in the main folder of SD.Next
* `venv\scripts\activate`
* `pip install <full path to the downloaded file>`