# Outpainting

This guide is based on **Control tab** functionality.

> [!NOTE]
> Screenshots are using Standard UI, but functionality using Modern UI is the same  

## How it works

Outpaint combines three steps:

- expand the image canvas,
- use the original image as protected mask area,
- run inpaint on newly added regions.

The expanded area is outpainted while the original image area is preserved.

## Select what to outpaint

There are several ways to use outpainting:

- If you know target size, use the [resizing method](#resize-outpaint).
- If you want to experiment interactively, use the [interactive method](#interactive-outpaint) to zoom and reposition input.
  *Note*: interactive editing can be finicky due to current Gradio image-control limits.

> [!NOTE]  
> Settings at the bottom apply to both methods.

### Resize Outpaint

- Select **Control** tab  
- Upload image  
  ![Image](https://github.com/user-attachments/assets/56705c1c-4ca9-4057-b934-239526f0ae81)  
  *Note*: Status bar will display image details:  
  > Control input | Image | Size 768x768 | Mode RGB  
- In **Size settings**  
  Select **Before** -> **Mode** -> **Outpaint**  
  Select desired size  
  *Note*: Size can be fixed resolution or scale-by.

> [!NOTE]
> Resize outpaint mode is different from normal resize. It does not resize input directly.
> It creates a larger image, places original image in the center, and marks remaining area for outpainting.

#### Image vs Inpaint Method

With **resize outpaint**, there are two options:

- Upload input image to **Select** tab:
  Uses *Image-to-Image* outpaint mode. It blends new area more seamlessly, but can also alter original image content.
  *Note*: include original image description in prompt to improve blending and reduce replacement risk.
- Upload input image to **Outpaint** tab:
  Uses *Inpaint-with-Mask* outpaint mode. It preserves original image better, but blending outpainted areas can be harder.
  *Note*: experiment with mask blur/erode/dilate values.

**Example**:  
![Image](https://github.com/user-attachments/assets/cc211750-aa18-4619-b1fe-f12c59503c1d)  

### Interactive Outpaint

- Select **Control** tab  
- In **Input panel**, select **Outpaint tab**  
  Interactive outpaint is available only in Outpaint tab.
- Upload image  
  ![Image](https://github.com/user-attachments/assets/56705c1c-4ca9-4057-b934-239526f0ae81)  
  *Note*: Status bar will display image details:  
  > Control input | Image | Size 768x768 | Mode RGB  
- Click on edit button in the top-right corner of the image  
- Using mouse resize edges of the image  
  Confirm resize with the left click  
  ![Image](https://github.com/user-attachments/assets/cf3b2000-f16a-4921-8814-192a4cf5605e)  
  *Note*: Status bar will display updated image details:  
  > Control input | Image | Size 898x768 | Mode RGB  
- Use mouse scroll to zoom out and left-click drag to position image  
  ![Image](https://github.com/user-attachments/assets/9da738a1-8142-4179-a4e0-20c632fe1027)  
  Confirm with left click  
  ![Image](https://github.com/user-attachments/assets/504e6c39-371d-490b-9442-08d389f6fdc6)  
  *Note*: Status bar will display updated image details:  
  > Control input | Image | Size 929x929 | Mode RGB  
>
> [!NOTE]
> Instead of uploading image to Outpaint tab,
> you can use *send to* to transfer generated image from Text/Image/Control tabs.
>
> [!TIP]
> After confirming expand/zoom/reposition, image may look unchanged.
> Check status bar dimensions to verify updates.
> *This is a limitation of current Gradio. We are evaluating native canvas replacements.*

**Example**  
![Image](https://github.com/user-attachments/assets/255807b4-da58-4ebd-b42f-9edd81b622c4)

## Settings

### Strength

In **Input settings**  
set denoising strength to a high value (at least 0.55 or higher)  
so outpaint can create new content more freely.

![Image](https://github.com/user-attachments/assets/e589af63-9a3f-46ae-9d23-b2bcbaa0c579)

> [!WARNING]
> Using low denoising strength expands the image but often does not outpaint new content.
> ![Image](https://github.com/user-attachments/assets/5b196d1b-4499-4050-b36e-cb038e83635d)  

### Mask

In **Mask settings**  
you can control blur/erode/dilate edge overlap between original image and outpainted section.

> [!TIP]
> Start with 0 for blur/erode/dilate and increase as needed  

![Image](https://github.com/user-attachments/assets/e512437c-b868-4fae-9e96-b07bea0eaf5f)

By allowing larger overlap between original image and outpainted region,  
outpaint will be more context-aware since it can "fit" in the image better,  
but it will also change edges of original image  
