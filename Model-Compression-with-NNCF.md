## Usage
1. Go into `Compute Settings`  
2. Find the `NNCF` section and enable `Compress weights with NNCF` options  
3. Restart the WebUI if it's your first time using NNCF. Otherwise, just reload the model.   

### Features
* Uses INT8, halves the model size  
* Saves 3 GB of VRAM with SDXL  
* Works in Diffusers backend  
### Disadvantages
* It is Autocast, GPU will still use 16 Bit to run the model and will be slower  
* Uses INT8, can break ControlNet  
* Using Lora will trigger model reload  
* Not implemented in Original backend    

### Notes:
`Compress Model weights with NNCF` is the main trigger for NNCF.  
Rest of the NNCF options will require this option to be enabled.  