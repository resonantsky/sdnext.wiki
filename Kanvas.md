# Kanvas

[Kanvas](https://github.com/vladmandic/sdnext-kanvas) is an advanced image editing module for [SD.Next](https://github.com/vladmandic/sdnext) that provides a rich set of features for manipulating images before processing them using various AI models.  
It offers tools for uploading, resizing, painting, filtering images and masking, making it a versatile tool for users looking to enhance their image editing capabilities.  

> [!NOTE]
> Kanvas is enabled by default and available in a unified **Control** interface in both *ModernUI* and *StandardUI*  
> Legacy **Img2Img** interface continues to use standard *Gradio* image handling  

> [!TIP]
> To disable Kanvas module and enable standard Gradio image handling, set the environment variable  
> `SD_DISABLE_KANVAS=true`

> [!NOTE]
> Kanvas is built using [TypeScript](https://www.typescriptlang.org/) and leveraging the power of [Konva.js](https://konvajs.org/) library for canvas manipulation  
