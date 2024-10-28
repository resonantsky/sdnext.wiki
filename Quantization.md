# Quantization

Quantization is a process of:
- storage-optimization  
  reducing the memory footprint of the model by reducing the precision of parameters in a model  
- compute-optimization  
  speed up the inference process by providing optimized kernels for native execution in quantized precision  

> [!TIP]
> For storage-only quantization, the model is quantized to lower precision but the operations are still performed in the original precision which means that each operation needs to be upcasted to the original precision before execution resulting in a performance overhead.

## Using Quantized Models

Quantization can be done in multiple ways:
- by quantizing on-the-fly during model load  
  available in SD.Next by selecting *settings -> quantization*
- by simply loading a pre-quantized model  
  SDNext will auto-determine the quantization type and load the model accordingly  
- during model training itself  
  out-of-scope for this document  

## Quantization Engines

### BitsAndBytes

Typical models pre-quantized with `bitsandbytes` would have look like `*nf4.safetensors` or `*fp8.safetensors`

- default `bitsandbytes` package only supports nVidia GPUs  
- only supported on Linux due to reliance on `torch.compile`  
- some quantization types require newer GPU with supported CUDA ops  
  e.g. *nVidia Turing* GPUs or newer  
- for AMD/ROCm: [link](https://huggingface.co/docs/bitsandbytes/main/en/installation?backend=AMD+ROCm#amd-gpu) 
- for Intel/IPEX: [link](https://huggingface.co/docs/bitsandbytes/main/en/installation?backend=Intel+CPU+%2B+GPU#multi-backend)  

### Optimum-Quanto

Typical models pre-quantized with `optimum.quanto` would have look like `*qint.safetensors`.

- requires `torch==2.4.0`  
  if you're running older torch, you can try upgrading it or running sdnext with `--reinstall` flag  
- not compatible with balanced offload  
- not supported on Intel Arc/IPEX since IPEX is still based on Torch 2.1  
- not supported with Zluda since Zluda does not support torch 2.4  
- not supported on AMD ROCm on Linux using official package due to explicit CUDA checks  
  for AMD/ROCm: [link](https://github.com/Disty0/optimum-quanto)  

## GGUF

**GGUF** is a binary file format used to package pre-quantized models.  
**GGUF** is originally desiged by `llama.cpp` project and intended to be used with its **GGML** execution runtime.  
However, without GGML, GGUF provides storage-only quantization which means that every operation needs to be upcast to current device precision before execution (typically FP16 or BF16) which comes with a significant performance overhead.

> [!TIP]
> Right now, all popular T2I inference UI are using GGUF as storage-only!  
> (SD.Next, Forge, ComfyUI, InvokeAI etc.)

- `gguf` supports wide range of quantization types and is not platform or GPU dependent  
- `gguf` does not provide native GPU kernels which means that `gguf` is purely a *storage optimization*  
- `gguf` reduces model size and memory usage, but it does slow down model inference since all quantized weights are de-quantized on-the-fly  
- `gguf` is not compatible with model offloading as it would trigger de-quantization  
- *note*: only supported component in `gguf` binary format is UNET/Transformer  
  you cannot load single-file `gguf` model, you must load standard FLUX.1 model with `gguf` UNET/Transformer which can be loaded before or after model has been loaded  

## NNCF

NNCF provides full cross-platform storage-only quantization (referred to as model compression)  
with optional platform-specific compute-optimization (available only on OpenVINO platform)  

- broad platform and GPU support  
- enable in *Settings -> Compute -> Compress model weights with NNCF*  
- see [NNCF Wiki](https://github.com/vladmandic/automatic/wiki/Model-Compression-with-NNCF) for more details  
