# HiDream I1

HiDream is a new absolutely massive image generative foundation model with **17B** parameters  

![Image](https://github.com/user-attachments/assets/a1c9058a-06a3-490c-bceb-d69b2cd62008)

**HiDream-I1** family consists of 3 variations:
- [Full]((https://huggingface.co/HiDream-ai/HiDream-I1-Full))
- [Dev](https://huggingface.co/HiDream-ai/HiDream-I1-Dev)
- [Fast](https://huggingface.co/HiDream-ai/HiDream-I1-Fast)

Difference between variants is recommended number of steps:
- *full=50, dev=28, fast=16*

**HiDream-I1** is compatibile with:  
- FlowMatching Samplers  
- Remote VAE feature  
- TAE Live-preview feature  

> [!IMPORTANT]
> Due to size (over 25B params in 58GB), offloading and on-the-fly quantization are pretty much a necessity  

Running HiDream on 16GB GPU is possible with *BnB-NF4* or *Quanto-Int4* quantization and default Balanced offload settings  

> [!IMPORTANT]
> Note that you must pick quantization methods that are compatible with your GPU and platform  

> [!NOTE]
> Set offloading
> Set appropriate offloading setting before loading the model to avoid out-of-memory errors  
> For more information see [Offloading Wiki](Offload)  

> [!NOTE]
> Choose quantization
> Check compatibility of different quantizations with your platform and GPU!  
> For more information see [Quantization Wiki](Quantization)  

> [!TIP]
> Use reference models
> Use of reference models is recommended over manually downloaded models!  
> Simply select it from *Networks -> Models -> Reference*  
  and model will be auto-downloaded on first use  

> [!IMPORTANT]
> Do not attempt to assemble a full model by loading all individual components  
> That may be how some other apps are designed to work, but its not how SD.Next works  
> Always load full model and then replace individual components as needed  

## Text Encoders

HiDream utilizes 4 text-encoders: *clip-l, clip-g, t5-1.1-xxl, llama-3.1-8b-instruct* for total of **8.3B** parameters  

Custom `llama` model can be set in: *Settings -> Model options -> HiDream*  

> [!NOTE]
> SD.Next implementation differens from reference as it bumps up default max token length from **128** to **256**  
> Max token length can be further overriden using env variable `HIDREAM_MAX_SEQUENCE_LENGTH`  
