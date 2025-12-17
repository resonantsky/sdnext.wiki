# Detailer

Detailer is an extra workflow task that can be enabled for any text/image/control generation by selecting it from the menu

*What does detailer do?*

## Detect objects  

Using specified model(s) and following the specified settings, detect objects in the image
Settings that apply are:
- Minimum confidence of detected object
- Maximum number of detected objects
- Max overlap between detected objects
- Minimum and Maximum size of detected objects

## Detail object

1. Crops detected object from the image and resizes it to resolution ideal for loaded model  
2. Runs inpaint operation for each cropped object using specified rules  
3. Resizes inpainted object to original size and places it back in the original image  

Settings that apply are:
- Prompt and Negative prompt  
- Steps and Strength of inpaint operation  
- Edge padding and Edge blur  

## Notes

### Prompt

If detailer prompt is specified, it will be used, otherwise primary prompt will be used.
In case you want to add detailer-specific prompts but also keep the primary prompt, you can use `[prompt]` in the detailer prompt text box to refer to it.

For example, `[prompt]. blue eyes`

## Advanced Usage

### Separating prompts

If detailer prompt is specified and contains multiple lines with linebreaks, each line will be used separately:
- For each detailer model (in order)
- For each detected object (in order)

Example with single model and 3 detected objects:

```text
Base Prompt:
  three woman walking down the city street  
Detailer prompt:  
  pink makeup and red lipstick  
  green eyeshadow  
  blue eye contacts  
```

And if you have 2 models and 3 detected objects, first model will use first 3 lines of the prompt (one per object) and second model will use next 3 lines of the prompt (one per object)  

Same goes for negative prompts.

### Segmentation

Some detailer models can detect segmentation mask of the detected object, not just bounding box  
To use segmentation mask, enable **Use segmentation** option  
If selected detailer model does not have segmentation capabilities,  
SD.Next will automatically fall-back to using normal bounding boxes for detected objects

> [!TIP]
> Models that have segmentation capabilities often have `seg` in the name  

### Multi-class models

Most object detection models are trained on a single class of objects, e.g. *face* or *hands*  
Some models are trained on multiple classes in which case you can specify which **classes** to detect  
Example multi-class model is `yolo11m` model  
When using multi-class model, available classes will be displayed in the log when you run the model  

## Models

SD.Next comes with several pre-defined detailer single-class models:  
  `face-yolo8n`, `hand_yolov8n`, `person_yolov8n-seg`, `eyes-v1`, `eyes-full-v1`  
And one multi-class model:  
  `yolo11m`

Additional models can be added by downloading pretrained model and placing it into folder  
specified in *Settings -> System paths -> Yolo models* (default: `models/yolo`

Compatible models are any from Yolo model family  
Models from different families such as Mediapipe are not supported  

## Expert Mode

List of models is typically presented as drowpdown list where one or more models can be selected  
Alternatively, you can use button next to list to convert it to a text box which allows manual inputs of models and (optionally) their parameters  
Text is parsed as list of models which can be separated by comma `,`, newline `\n` or semicolon `;` 
Each model can have parameters added with colon `:` character

Example:

> face-yolo8n:steps=5:denoising_strength=0.3,  
> eyes-v1:mask_blur=0.5  
> hand_yolov8n:sampler_name=DDIM  

For full list of parameters, see [Parameters](Parameters) page

> [!WARNING]
> Expert mode is indended for advanced use and SD.Next does not validate the input  
> Overriding some parameter values may result in unexpected behavior or errors  
