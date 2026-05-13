# Backend support

**SD.Next** supports two backends: *Diffusers* and *Original*.

- **Diffusers**: Based on [Hugging Face Diffusers](https://huggingface.co/docs/diffusers/index).
  Supports all model families listed in this wiki and is the default backend for new installations.
- **Original**: Based on the [LDM](https://github.com/Stability-AI/stablediffusion) reference implementation and extended by [A1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui).
  Compatible with most functionality and extensions written for *A1111 SDWebUI*.
  Supports **SD 1.x** and **SD 2.x** models.

All other model types, including *SD-XL, LCM, Stable Cascade, PixArt, Playground, Segmind,* and *Kandinsky*, require the **Diffusers** backend.
