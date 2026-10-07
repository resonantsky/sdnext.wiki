What is MIOpen?
-
> In brief, MIOpen is AMD's equivalent to Nvidia cuDNN, The NVIDIA CUDA Deep Neural Network library. 
>
> Instead of requiring developers to write low-level C++ code to execute complex neural network operations directly on the GPU hardware, 
>
> cuDNN & MIOpen provide optimized implementations of common machine learning neural network routines, which are solutions for common calculations, such as Matrix Multiplication.

MIOpen in SD.Next
-
> In SD.Next the use of MIOpen is limited. Used mostly on VAE Decode and operation pass-through,
> 
> For operations that carry & preserve data between image and video Inference stages, including resizers, detailers, LoRa's etc.
>
> So MIOpen in this case can be seen as a carrier method for these data.

> [!NOTE]
> By default on Linux and Windows MIOpen is enabled. SD.Next does not rely on MIOpen and can be disabled. 
>
> Whether MIOpen accelerates these processes or not depends on how MIOpen is set and the type of processes.

> [!TIP]
> In order to enable or disable MIOpen, Edit the radio buttons for `cuDNN Enabled` found under `Compute Settings` in the SD.Next UI.
>
> by `default` MIOpen is enabled, setting the radio button to `true` will have no effect and is not recommend, setting to `disabled` will disable MIOpen.
>
> <img height="747" alt="image" src="https://private-user-images.githubusercontent.com/90446525/667416153-f798dd2f-455c-449e-bc50-9ab6e45ec19b.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTEzNTYwMzgsIm5iZiI6MTc5MTM1NTczOCwicGF0aCI6Ii85MDQ0NjUyNS82Njc0MTYxNTMtZjc5OGRkMmYtNDU1Yy00NDllLWJjNTAtOWFiNmU0NWVjMTliLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjEwMDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYxMDA3VDA2NDg1OFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTJjNDJlYjRmNTYzODZiYTkwNmQzZGExYzU0YzVjNmI5ZmVlMmJhMmRlYmQ0YTU0YmM1ZWM1NDdmY2Y0Yjc0YmImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.NOL9s4DlEVhpwVb5CBYVFIpZd0xCT3ZSBVlEGal0aoo" />
***
How to configure MIOpen for best performance.
-




> [!TIP]
> If you run into issues, check out [FAQ](FAQ) as well as [Troubleshooting](Troubleshooting) and [Debugging](Debug) guides  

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