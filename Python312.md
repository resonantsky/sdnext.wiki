# Python 3.12 Experimental support

Highly experimental, do not use!  
Supported versions of Python are 3.9, 3.10 and 3.11  
Majority of development is done using 3.11  

Anyhow, if you still want to test it:

## Run

1. Start with `--ignore` to bypass python version check
2. After installer completes, run `pip install tensordict`
3. Start with `--ignore --experimental` to allow version-mismatched packages

## Limitations

- codeformer, gfpgan and realesrgan depend on `basicsr` and `lmdb` which are no longer updated
  i've handled it so it doesn't break everything on startup, but those seem to be dead projects  
- `tensordict==0.2.1` does not work on python 3.12, but older 0.1.2 does  
  need to test ipex and model merge with `tensordict==0.1.2`  
  @Disty0 check IPEX?  
  @AI-Casanova check model merge?  
- `onnx` fails to install  
  latest on pypi `onnx==1.15.0`, but docs on onnx site refer to 1.16.0 and we're using onnxruntime 1.17.0  
  and seems only thing we need `onnx` for is to actually save compiled model, otherwise all work is done by `onnxruntime`  
  onnx versioning is a total nightmare
  i've moved some init code to be deeper in the stack so we're not doing complete fail if onnx fails  
  @lshqqytiger check if we can make this work?
- `tensorflow` does not exist yet for python 3.12  
  so anything that requires it will fail to function  
  but that's not any of the core functionalities  
