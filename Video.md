# Video

SD.Next supports video creation using top-level **Video tab**  
Supoport includes **T2V: text-to-video** and **I2V: image-to-video**  

> [!TIP]
> Latest video models use LLMs for prompting and due to that requires very long and descriptive prompt  

## Supported models

SD.Next supports following models out-of-the-box:
- [Hunyuan](https://huggingface.co/Tencent/HunyuanVideo): *HunyuanVideo, FastHunyuan, SkyReels* | *T2V, I2V*  
- [WAN21](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B-Diffusers): *1.3B, 14B* | *T2V, I2V*  
- [LTXVideo](https://huggingface.co/Lightricks/LTX-Video): *0.9.0, 0.9.1, 0.9.5* | *T2V, I2V*  
- [CogVideoX](https://huggingface.co/THUDM/CogVideoX-5b): *2B, 5B* | *T2V, I2V*  
- [Allegro](https://huggingface.co/rhymes-ai/Allegro): *T2V*  
- [Mochi1](https://huggingface.co/genmo/mochi-1-preview): *T2V*  
- [Latte1](https://huggingface.co/maxin-cn/Latte-1): *T2V

> [!Note]
> All models are auto-downloaded upon first use  
> Download location uses *system paths -> huggingface* folder  

> [!TIP]
> Each model may require specific resolution or parameters to produce quality results  
> This also includes advanced paramters such as *Sampler shift* which would during normal text-to-image be considered not required to tweak  
> See individual model's author notes for recommendations on parameters  

### Legacy models

Additional video models are available as individually selectable scripts in either text or image interfaces  

- [Stable Video Diffusion](https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt), Base, XY 1.0 and XT 1.1
- [VGen](https://huggingface.co/ali-vilab/i2vgen-xl)  
- [AnimateDiff](https://github.com/guoyww/animatediff/)  

### LoRA

SD.Next includes LoRA support for *Hunyuan, LTX, WAN, Mochi, Cog*  

## Optimizations

> [!WARNING]
> Any use on GPUs below 16GB and systems below 48GB RAM is experimental

### Offloading 

Enable offloading so model components can be moved in and out of VRAM as needed  
Most models support all offloading types: **Balanced**, **Model** and **Sequential**  
However, balanced offload may lead to *CPU vs CUDA* errors with some models, in which case try other offloading types  

### Quantization

Enable on-the-fly quantization during load in *Settings -> Quantization* for additional memory savings  
- **BnB**
- **TorchAO**
- **Optimum-Quanto**

You can enable quantization for both or either **Transformers** and **Text-Encoder** separately  
- Most T2V and I2V models support on-the-fly quantization of transformers module  
- Most T2V support quantization of text-encoder while I2V model may not due to inability to quantize image vectors  

### Decoding

Instead of using full VAE that is packaged with the model itself to decode final frames, SD.Next supports use of Tiny VAE as well as ability to use Remote VAE to decode video

- **Tiny VAE**: support for *Hunyuan, WAN, Mochi*  
- **Remote VAE**: support for *Hunyuan*  

### Processing

SD.Next supports two types of optional processing acceleration:  
- [FasterCache](https://huggingface.co/papers/2410.19355): support for *Hunyuan, Mochi, Latte, Allegro, Cog*  
- [PyramidAttentionBroadcast](https://huggingface.co/papers/2408.12588): support for *Hunyuan, Mochi, Latte, Allegro, Cog*  

## Interpolation

For all video modules, SD.Next supports adding interpolated frames to video for smoother output
