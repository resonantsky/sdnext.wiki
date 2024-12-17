# Welcome to SD.Next

<div align="center">
<img src="https://github.com/vladmandic/automatic/raw/master/html/logo-transparent.png" width=320 alt="SD.Next">
</div>

## Step 1: Installation

- Get started with **SD.Next** by following the [installation instructions](Installation.md)  
- For more details, check out [advanced installation](Advanced-Install.md) guide  
- List and explanation of [command line arguments](CLI-Arguments.md)
- Install walkthrough [video](https://www.youtube.com/watch?v=nWTnTyFTuAs.md)

> [!NOTE]
> And for platform specific information, check out  
> [WSL](WSL.md) | [Intel Arc](Intel-ARC.md) | [DirectML](DirectML.md) | [OpenVINO](OpenVINO.md) | [ONNX & Olive](ONNX-Runtime.md) | [ZLUDA](ZLUDA.md) | [AMD ROCm](AMD-ROCm.md) | [MacOS](MacOS-Python.md) | [nVidia](nVidia.md) | [Docker](Docker.md)

> [!TIP]
> If you run into issues, check out [FAQ](FAQ.md) and [troubleshooting](Troubleshooting.md) and [debugging](Debug.md) guides  

## Step 2: Experiment

SD.Next supports broad range of models: [supported models](Model-Support.md) and [model specs](Models.md)  

A good starting point is to use built-in Reference model list which includes a variety of models that will be auto-downloaded and configured on first access.

Additionally, you can either download your own models or use built-in [CivitAI](https://civitai.com/models.md) and [HuggingFace](https://huggingface.co/models?pipeline_tag=text-to-image&sort=trending.md) models downloader.

> [!TIP]
> For additional model-specific information, check out  
> [Stable Diffusion XL](SD-XL.md) | [Stable Diffusion 3.x](SD3.md) | [Stable Cascade](Stable-Cascade.md) | [FLUX.1](FLUX.md) | [LCM](Using-LCM.md)

## Step 3: Learn more

### Guides and tutorials

- [Getting started](Getting-Started.md)  
- Overview of main [features](Features.md)  
- Frequently Asked Questions [FAQ](FAQ.md)  
- Prompting [guide](Prompting.md): what is the syntax and how to get the best results  
- Networks interface [overview](Networks.md) and [search](Extra-networks-search.md)  
- What is LoRA and how to use it [guide](LoRA.md)  
- Control [guide](Control-Guide.md) and [overview](Control.md): what is it and how to use it  
- Styles [guide](Styles.md): how to use them  
- Wildcards [how-to](Wildcards.md): use them to your advantage  
- Reprocess [workflows](Reprocess.md): why and how to use them  
- XYZ grid [how-to](XYZ-Grid.md): expertiment with different parameters  
- Image [processing](Process.md) overview: postprocess your existing images  
- Intro to [IP Adapters](IPAdapter.md): image guidance  
- Work with [models](Models-Tab.md): validate, convert, download, etc.  
- Overview of built-in [scripts](Scripts.md) that provide additional functionality  

### Advanced model handling

Some models may require additional access checks before they can be used: [Gated access](Gated.md)  
Learn how to optimize your environemnt: [Performance tuning](Performance-Tuning.md)  
Learn how you can manage your resources better:

- [Memory offloading](Offload.md)
- [Model Quantization](Quantization.md)
- [Model Compression](NNCF-Compression.md)

Overview of differnet compile/device settings impact on performance: [Benchmarks](Benchmark.md)

### User interface

- Changing look & feel using [themes](Themes.md)  
- List of [keyboard shortcuts](Hotkeys.md)

### Behind-the-scenes

If you want to use SD.Next via API or via CLI,  
check out [tools examples](CLI-Tools.md)

If you want to understand more how Stable Diffusion works

- [Diffusion Pipeline: How it Works](SD-Pipeline-How-it-Works.md)  
- [List of Training Methods](SD-Training-Methods.md)  

And two available backend modes in SD.Next: [Diffusers & Original](Backend.md)  

## Step 4: Contribute

- [Adding hints](Hints.md)  
- [Building custom extensions](Extensions.md)  
- [Create user themes](Theme-User.md)  
