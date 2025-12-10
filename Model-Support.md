# Model support

Additional models will be added as they become available and there is public interest in them  
See [models overview](Models) for details on each model, including their architecture, complexity and other info  

- [RunwayML Stable Diffusion](https://github.com/Stability-AI/stablediffusion/) 1.x and 2.x *(all variants)*  
- [StabilityAI Stable Diffusion XL](https://github.com/Stability-AI/generative-models), [StabilityAI Stable Diffusion 3.0](https://stability.ai/news/stable-diffusion-3-medium) Medium, [StabilityAI Stable Diffusion 3.5](https://huggingface.co/stabilityai/stable-diffusion-3.5-large) Medium, Large, Large Turbo  
- [StabilityAI Stable Video Diffusion](https://huggingface.co/stabilityai/stable-video-diffusion-img2vid) Base, XT 1.0, XT 1.1  
- [StabilityAI Stable Cascade](https://github.com/Stability-AI/StableCascade) Full and Lite  
- [Black Forest Labs FLUX.1](https://blackforestlabs.ai/announcing-black-forest-labs/) Dev and Schnell  
- [Black Forest Labs FLUX.1](https://blackforestlabs.ai/announcing-black-forest-labs/) Fill and Depth  
- [Black Forest Labs FLUX.1](https://blackforestlabs.ai/announcing-black-forest-labs/) Kontext-Dev  
- [Black Forest Labs FLUX.2](https://bfl.ai/blog/flux-2) Dev  
- [lodestones Chroma](https://huggingface.co/lodestones/Chroma) Standard, Detail Calibrated and Flash  
- [FreePik F-Lite](https://huggingface.co/Freepik/F-Lite) Standard, Texture and 7B   
- [NVLabs Sana](https://nvlabs.github.io/Sana/) 1.0 and 1.5  
- [nVidia Cosmos-Predict2 T2I](https://research.nvidia.com/labs/dir/cosmos-predict2/) 2B and 14B  
- [AuraFlow](https://huggingface.co/fal/AuraFlow) 0.3 and 0.2  
- [AlphaVLLM Lumina-Next-SFT](https://huggingface.co/Alpha-VLLM/Lumina-Next-SFT-diffusers)  
- [AlphaVLLM Lumina 2](https://github.com/Alpha-VLLM/Lumina-Image-2.0)  
- [Playground AI](https://huggingface.co/playgroundai/playground-v2-256px-base) v1, v2 256, v2 512, v2 1024 and latest v2.5
- [Tencent HunyuanDiT](https://github.com/Tencent/HunyuanDiT) 1.2 and 1.1  
- [OmniGen](https://arxiv.org/pdf/2409.11340)  
- [Meissonic](https://github.com/viiika/Meissonic)  
- [Kwai Kolors](https://huggingface.co/Kwai-Kolors/Kolors)  
- [Ostris Flex.1-Alpha](https://huggingface.co/ostris/Flex.1-alpha)  
- [CogView 3+](https://huggingface.co/THUDM/CogView3-Plus-3B)  
- [LCM: Latent Consistency Models](https://github.com/openai/consistency_models)  
- [aMUSEd](https://huggingface.co/amused/amused-256) 256 and 512  
- [Segmind Vega](https://huggingface.co/segmind/Segmind-Vega), [Segmind SSD-1B](https://huggingface.co/segmind/SSD-1B), [Segmind SegMoE](https://github.com/segmind/segmoe) *SD and SD-XL*, [Segmind SD Distilled](https://huggingface.co/blog/sd_distillation) *(all variants)*  
- [Kandinsky](https://github.com/ai-forever/Kandinsky-2) 2.1, 2.2, 3.0, 5.0  
- [Z-Image](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) Turbo  
- [PixArt-α XL 2](https://github.com/PixArt-alpha/PixArt-alpha) Medium and Large
- [PixArt-Σ](https://github.com/PixArt-alpha/PixArt-sigma)  
- [Warp Wuerstchen](https://huggingface.co/blog/wuertschen)  
- [Tsinghua UniDiffusion](https://github.com/thu-ml/unidiffuser)  
- [DeepFloyd IF](https://github.com/deep-floyd/IF) Medium and Large  
- [ModelScope T2V](https://huggingface.co/damo-vilab/text-to-video-ms-1.7b)  
- [BLIP-Diffusion](https://dxli94.github.io/BLIP-Diffusion-website/)  
- [KOALA 700M](https://github.com/youngwanLEE/sdxl-koala)  
- [VGen](https://huggingface.co/ali-vilab/i2vgen-xl)  
- [SDXS](https://github.com/IDKiro/sdxs)  
- [Hyper-SD](https://huggingface.co/ByteDance/Hyper-SD)  
- [HiDream-I1](https://huggingface.co/HiDream-ai/HiDream-I1-Full) *Full, Dev, Fast*  
- [Wan 2.1](https://wan.video/) 1.3B and 14B T2V models for T2I workflows  
- [Wan 2.2](https://wan.video/) 5B and A14B T2V models for T2I workflows  
- [Bria 3.2](https://huggingface.co/briaai/BRIA-3.2)  
- [Qwen-Image](https://qwenlm.github.io/blog/qwen-image/)  
- [Qwen-Image-Edit](https://qwenlm.github.io/blog/qwen-image-edit/)  
- [Photoroom PRX](https://huggingface.co/Photoroom/prx-1024-t2i-beta) Beta
- [Google Gemini](https://blog.google/products/gemini/gemini-nano-banana-examples/) 2.5 Flash and 3.0 Pro  

## Support Notes

- **HunyuanDit** models requires explicit `float16` precision  
  *set in settings -> compute settings -> model precision -> fp16*  
- **aMUSEd** models require explicit noise generator device to be unset  
  *set in settings -> compute settings -> generator device -> unset*  
