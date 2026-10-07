What is MIOpen?
-
MIOpen is AMD's equivalent to Nvidia cuDNN, The NVIDIA CUDA Deep Neural Network library. 

Instead of requiring developers to write low-level C++ code to execute complex neural network operations directly on the GPU hardware, 
cuDNN & MIOpen provide optimized implementations of common deep learning routines.

Both cuDNN and MIOpen therefor offer a wide variety of solutions to common procedures in the creation, training and usage of Large Language Models.

In SD.Next the use of MIOpen is limited to VAE Decode and Pass-through operations between Image and Video Inference stages,
Such as "VAE Encode", "Inference" and "VAE Decode". AMD ROCm-based SD.Next does not rely on MIOpen and can be disabled. 

First of all what is

If you're running SD.Next on an AMD GPU, this guide helps you improve generation speed. It also explains what MIOpen does, so tuning is easier to understand.\
\
Page under construction, SD.Next has been optimized for MIOpen configuration and is ready out of the box.\
\
Best configuration options are shown in the screenshot below\
Find the ROCm Advanced Configuration Script tool to enable benchmarks and logging, or just leave as is for MIOpen Fast Mode, If you do wish to benchmark solvers you gain a small percentage improvement, so it is worthwhile.

![](./AMD-MIOpen.assets/MIOpenSettings-2.png)

\---

## 