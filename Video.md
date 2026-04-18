# Video

SD.Next supports video creation using the top-level **Video** tab.  
Support includes **T2V: text-to-video** and **I2V: image-to-video**.  

> [!TIP]
> Latest video models use LLMs for prompting and therefore require very long, descriptive prompts.  

## Supported models

SD.Next supports the following models out of the box:

- [Hunyuan](https://huggingface.co/Tencent/HunyuanVideo): *HunyuanVideo, FastHunyuan, SkyReels* | *T2V, I2V*  
- [WAN21](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B-Diffusers): *1.3B, 14B* | *T2V, I2V, FLF2V*  
- [LTXVideo](https://huggingface.co/Lightricks/LTX-Video): *0.9.0, 0.9.1, 0.9.5, 0.9.6*, *0.9.8*, *2.0*, *2.3* | *T2V, I2V*  
- [CogVideoX](https://huggingface.co/THUDM/CogVideoX-5b): *2B, 5B* | *T2V, I2V*  
- [Allegro](https://huggingface.co/rhymes-ai/Allegro): *T2V*  
- [Mochi1](https://huggingface.co/genmo/mochi-1-preview): *T2V*  
- [Latte1](https://huggingface.co/maxin-cn/Latte-1): *T2V*  
- [FramePack](https://lllyasviel.github.io/frame_pack_gitpage/): *I2V, FLF2V*

> [!NOTE]
> All models are auto-downloaded upon first use  
> Download location uses the folder specified in: *Settings -> System paths -> Huggingface*  
>
> [!NOTE]
> Optimized support for [FramePack](FramePack) based on **HunyuanVideo-I2V** is implemented in a separate tab  
> FramePack allows generation high-quality videos with pretty much unlimited duration and with limited VRAM!  
>
> [!NOTE]
> Support for [LTXVideo](LTX) is implemented in a separate tab  
> LTXVideo allows flexible video guidance using text, image and video prompts with optional upsampling and refining!  

### Reference list

| Engine       | Model                                                                                                         | Type          | Size        | Optimal Resolution | Default Sampler | Reference Values                             | Special Notes       | License                                                                                                     |
| ------------ | ------------------------------------------------------------------------------------------------------------- | ------------- | ----------- | ------------------ | --------------- | -------------------------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------- |
| Hunyuan      | [HunyuanVideo](https://huggingface.co/tencent/HunyuanVideo)                                                   | T2V           | 40.9GB      | 1280x720           | Euler FlowMatch | Frames:129 CFG:6.0 Steps:50                  |                     | [Proprietary](https://huggingface.co/tencent/HunyuanVideo/blob/main/LICENSE)                                |
| Hunyuan      | [HunyuanVideo](https://huggingface.co/tencent/HunyuanVideo-I2V)                                               | I2V           | 59.2GB      | 1280x720           | Euler FlowMatch | Frames:129 CFG:1.0 Steps:50                  |                     | [Proprietary](https://huggingface.co/tencent/HunyuanVideo-I2V/blob/main/LICENSE)                            |
| HunyuanVideo | FramePack                                                                                                     | T2V/I2V/FLF2V | 25.0GB+15GB | 608x640            | UniPC FlowMatch | Frames:73 Steps:25                           |                     |                                                                                                             |
| Hunyuan      | FastHunyuan                                                                                                   | T2V           | 25.0GB+15GB | 1280x720           | Euler FlowMatch | Frames:125 CFG:6.0 True:1.0 Shift:17 Steps:6 |                     |                                                                                                             |
| Hunyuan      | SkyReels v1                                                                                                   | T2V           | 25.0GB+15GB | 960x544            | Euler FlowMatch | Frames:97 CFG:1.0 True:6.0 Steps:50          |                     |                                                                                                             |
| Hunyuan      | SkyReels v1                                                                                                   | I2V           | 25.0GB+15GB | 960x544            | Euler FlowMatch | Frames:97 CFG:1.0 True:6.0 Steps:50          |                     |                                                                                                             |
| WAN21        | [WAN 2.1 1.3B](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B)                                                 | T2V           | 28.2GB      | 832x480            | UniPC           | Frames:81 CFG:5.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| WAN21        | [WAN 2.1 14B](https://huggingface.co/Wan-AI/Wan2.1-T2V-14B)                                                   | T2V           | 78.1GB      | 1280x720           | UniPC           | Frames:81 CFG:5.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| WAN21        | [WAN 2.1 14B 480p](https://huggingface.co/Wan-AI/Wan2.1-I2V-14B-480P)                                         | I2V           |             | 832x480            | UniPC           | Frames:81 CFG:5.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| WAN21        | [WAN 2.1 14B 720p](https://huggingface.co/Wan-AI/Wan2.1-I2V-14B-720P)                                         | I2V           |             | 1280x720           | UniPC           | Frames:81 CFG:5.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| WAN21        | [WAN 2.1 14B 720p](https://huggingface.co/Wan-AI/Wan2.1-FLF2V-14B-720P)                                       | FLF2V         |             | 1280x720           | UniPC           | Frames:81 CFG:5.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| WAN21        | [WAN 2.2 5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B-Diffusers)                                          | T2V/I2V       |             | 1280x720           | UniPC           | Frames:81 CFG:5.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| WAN21        | [WAN 2.2 A14B](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B-Diffusers)                                       | T2V/I2V       |             | 1280x720           | UniPC           | Frames:81 CFG:5.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| WAN21        | [WAN 2.2 14B VACE](https://huggingface.co/linoyts/Wan2.2-VACE-Fun-14B-diffusers)                              | T2V/I2V       |             | 1280x720           | UniPC           | Frames:81 CFG:5.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| LTXVideo     | [LTXVideo 0.9.0](https://huggingface.co/Lightricks/LTX-Video)                                                 | T2V           |             | 704x480            | Euler FlowMatch | Frames:161 Steps:50                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/ltx-video-2b-v0.9.license.txt)          |
| LTXVideo     | [LTXVideo 0.9.0](https://huggingface.co/Lightricks/LTX-Video)                                                 | I2V           |             | 704x480            | Euler FlowMatch | Frames:161 Steps:50                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/ltx-video-2b-v0.9.license.txt)          |
| LTXVideo     | [LTXVideo 0.9.1](https://huggingface.co/Lightricks/LTX-Video)                                                 | T2V           | 24.1GB      | 704x512            | Euler FlowMatch | Frames:161 CFG:3 Steps:50                    |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/ltx-video-2b-v0.9.1.license.txt)        |
| LTXVideo     | [LTXVideo 0.9.1](https://huggingface.co/Lightricks/LTX-Video)                                                 | I2V           | 24.1GB      | 704x512            | Euler FlowMatch | Frames:161 CFG:3 Steps:50                    |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/ltx-video-2b-v0.9.1.license.txt)        |
| LTXVideo     | [LTXVideo 0.9.5](https://huggingface.co/Lightricks/LTX-Video)                                                 | T2V           | 24.8GB      | 768x512            | Euler FlowMatch | Frames:161 Steps:40                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/ltx-video-2b-v0.9.5.license.txt)        |
| LTXVideo     | [LTXVideo 0.9.5](https://huggingface.co/Lightricks/LTX-Video)                                                 | I2V           |             | 768x512            | Euler FlowMatch | Frames:161 Steps:40                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/ltx-video-2b-v0.9.5.license.txt)        |
| LTXVideo     | [LTXVideo 0.9.6 2B](https://huggingface.co/Lightricks/LTX-Video)                                              | T2V           |             | 768x512            | Euler FlowMatch | Frames:161 Steps:50                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/LTX-Video-Open-Weights-License-0.X.txt) |
| LTXVideo     | [LTXVideo 0.9.6 2B Distilled](https://huggingface.co/Lightricks/LTX-Video)                                    | T2V           |             | 768x512            | Euler FlowMatch | Frames:161 Steps:8                           |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/LTX-Video-Open-Weights-License-0.X.txt) |
| LTXVideo     | [LTXVideo 0.9.7 13B](https://huggingface.co/Lightricks/LTX-Video)                                             | T2V/I2V/V2V   | 46.3GB      | 768x512            | Euler FlowMatch | Frames:161 Steps:50                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/LTX-Video-Open-Weights-License-0.X.txt) |
| LTXVideo     | [LTXVideo 0.9.8 13B](https://huggingface.co/Lightricks/LTX-Video)                                             | T2V/I2V/V2V   | 46.3GB      | 768x512            | Euler FlowMatch | Frames:161 Steps:50                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/LTX-Video-Open-Weights-License-0.X.txt) |
| LTXVideo     | [LTXVideo 2.0 19B](https://huggingface.co/Lightricks/LTX-2)                                                   | T2V/I2V/V2V   | 63.0GB      | 768x512            | Euler FlowMatch | Frames:161 Steps:50                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/LTX-Video-Open-Weights-License-0.X.txt) |
| LTXVideo     | [LTXVideo 2.3 22B](https://huggingface.co/Lightricks/LTX-2.3)                                                 | T2V/I2V/V2V   | 71.7GB      | 768x512            | Euler FlowMatch | Frames:161 Steps:50                          |                     | [Proprietary](https://huggingface.co/Lightricks/LTX-Video/blob/main/LTX-Video-Open-Weights-License-0.X.txt) |
| CogVideoX    | [CogVideoX 1.0 2B](https://huggingface.co/zai-org/CogVideoX-2b)                                               | T2V           |             | 720x480            | Cog DDIM        | Frames:49 CFG:6.0 Steps:50                   |                     | Apache 2.0                                                                                                  |
| CogVideoX    | [CogVideoX 1.0 5B](https://huggingface.co/zai-org/CogVideoX-5b)                                               | T2V           |             | 720x480            | Cog DDIM        | Frames:49 CFG:6.0 Steps:50                   |                     | [Proprietary](https://huggingface.co/zai-org/CogVideoX-5b/blob/main/LICENSE)                                |
| CogVideoX    | [CogVideoX 1.0 5B](https://huggingface.co/zai-org/CogVideoX-5b-I2V)                                           | I2V           |             | 720x480            | Cog DDIM        | Frames:49 CFG:6.0 Steps:50                   |                     | [Proprietary](https://huggingface.co/zai-org/CogVideoX-5b-I2V/blob/main/LICENSE)                            |
| CogVideoX    | [CogVideoX 1.5 5B](https://huggingface.co/zai-org/CogVideoX1.5-5B)                                            | T2V           | 30.3GB      | 1360x768           | Cog DDIM        | Frames:81 CFG:6.0 Steps:50                   | Issue: blank output | [Proprietary](https://huggingface.co/zai-org/CogVideoX1.5-5B/blob/main/LICENSE)                             |
| CogVideoX    | [CogVideoX 1.5 5B](https://huggingface.co/zai-org/CogVideoX1.5-5B-I2V)                                        | I2V           |             | 1360x768           | Cog DDIM        | Frames:81 CFG:6.0 Steps:50                   | Issue: blank output | [Proprietary](https://huggingface.co/zai-org/CogVideoX-5b-I2V/blob/main/LICENSE)                            |
| Allegro      | [Allegro](https://huggingface.co/rhymes-ai/Allegro)                                                           | T2V           | 24.7GB      | 1280x720           | Euler a         | Frames:88 CFG:7.5 Steps=100                  | Issue: blank output | Apache 2.0                                                                                                  |
| Mochi        | [Mochi1](https://huggingface.co/genmo/mochi-1-preview)                                                        | T2V           | 23.4GB      | 512x512            | Euler FlowMatch | Frames:16 CFG:7.5 Steps:50                   |                     | Apache 2.0                                                                                                  |
| Latte        | [Latte1](https://huggingface.co/maxin-cn/Latte-1)                                                             | T2V           | 23.4GB      | 512x512            | DDIM            | Frames:16 CFG:7.5 Steps:50                   |                     | Apache 2.0                                                                                                  |
| Kandinsky    | [Kandinsky 5 Lite](https://huggingface.co/ai-forever/Kandinsky-5.0-T2V-Lite-sft-5s-Diffusers)                 | T2V           | 23.4GB      | 768x512            | Euler FlowMatch | Frames:121 Steps:50 CFG:5.0                  |                     | Apache 2.0                                                                                                  |
| Kandinsky    | [Kandinsky 5 Lite CFG-Distilled](https://huggingface.co/ai-forever/Kandinsky-5.0-T2V-Lite-sft-5s-Diffusers)   | T2V           | 23.4GB      | 768x512            | Euler FlowMatch | Frames:121 Steps:50 CFG:1.0                  |                     | Apache 2.0                                                                                                  |
| Kandinsky    | [Kandinsky 5 Lite Steps-Distilled](https://huggingface.co/ai-forever/Kandinsky-5.0-T2V-Lite-sft-5s-Diffusers) | T2V           | 23.4GB      | 768x512            | Euler FlowMatch | Frames:121 Steps:16 CFG:1.0                  |                     | Apache 2.0                                                                                                  |

> [!TIP]
> Each model may require specific resolution or parameters to produce quality results  
> This also includes advanced paramters such as *Sampler shift* which would during normal text-to-image be considered not required to tweak  
> See individual model's original notes for recommendations on parameters  
>
> [!NOTE]
> Its recommended to use *Default* as sampler for all models unless you need to change specific sampler setting  
> For example, to change *Sampler Shift*, you need to select appropriate sampler for that model  

### Legacy models

Additional video models are available as individually selectable scripts in either text or image interfaces  

- [Stable Video Diffusion](https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt), Base, XY 1.0 and XT 1.1
- [VGen](https://huggingface.co/ali-vilab/i2vgen-xl)  
- [AnimateDiff](https://github.com/guoyww/animatediff/)  

### LoRA

SD.Next includes LoRA support for *Hunyuan, LTX, WAN, Mochi, Cog*  

See [LoRA](LoRA) for more details  

## Optimizations

> [!WARNING]
> Any use on GPUs below 16GB and systems below 48GB RAM is experimental  

### Memory

Offloading helps by moving data between system RAM and GPU VRAM memory as needed  
However, there is no way around requirement that entire model must be loaded into RAM before it can be used  
Look at the total model size in the table and make sure you have enough RAM to load the model  

### Offloading  

Enable offloading so model components can be moved in and out of VRAM as needed  
Most models support all offloading types:  

- **Balanced**: recommended, but may require extra tuning  
- **Model**: simplest  
- **Sequential**: highest memory savings, but slowest  

See [Offload](Offload) for more details  

### Quantization

Enable on-the-fly quantization during load in *Settings -> Quantization* for additional memory savings  

- **SDNQ**  
- **BnB**  
- **Optimum-Quanto**  
- **TorchAO**  

You can enable quantization for both or either **Transformers** and **Text-Encoder** separately  

- Most T2V and I2V models support on-the-fly quantization of transformers module  
- Most T2V support quantization of text-encoder while I2V model may not due to inability to quantize image vectors  

See [Quantization](Quantization) for more details

### Decoding

Instead of using full VAE that is packaged with the model itself to decode final frames, SD.Next supports use of Tiny VAE as well as ability to use Remote VAE to decode video

- **Tiny VAE**: support for *Hunyuan, WAN, Mochi*  
- **Remote VAE**: support for *Hunyuan*  

See [VAE](VAE) for more details  

### Processing

SD.Next supports two types of optional processing acceleration:  

- [FasterCache](https://huggingface.co/papers/2410.19355)  
  support for *Hunyuan, Mochi, Latte, Allegro, Cog, WanDB, LTX*  
- [PyramidAttentionBroadcast](https://huggingface.co/papers/2408.12588)  
  support for *Hunyuan, Mochi, Latte, Allegro, Cog, WanDB, LTX*  

## Interpolation

For all video modules, SD.Next supports adding interpolated frames to video for smoother output  
Interpolation (if enabled) is performed using [RIFE](https://github.com/vladmandic/rife) Real-Time Intermediate Flow Estimation  

## Issues/Limitations

See [TODO](https://github.com/vladmandic/sdnext/blob/dev/TODO.md) for known issues and limitations  
