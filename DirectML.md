# DirectML

SD.Next includes support for PyTorch-DirectML.

> [!IMPORTANT]
> DirectML support is marked as End-of-Life (EOL) and will be removed in the future releases
> `torch-directml` received no updates in over one year and is currently superseded by `rocm` or `zluda`.  

## How to

Add `--use-directml` to the command-line arguments.

For details, go to [Installation](Installation#initial-installation).

## Performance

The performance is quite bad compared to ZLUDA and ROCm.

If your card is relatively new and you prefer Windows system, we recommend ZLUDA.

If you are familiar with Linux system, we recommend ROCm.

## FAQ

### DirectML does not collect garbage memory

PyTorch-DirectML does not access graphics memory by indexing. Because PyTorch-DirectML's tensor implementation extends [OpaqueTensorImpl](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/OpaqueTensorImpl.h), we cannot access the actual storage of a tensor.

### An error occurs with no error message

If you met `RuntimeError` with no error message (or empty), please report us via GitHub issue or Discord. (please check whether there's a duplicated issue)

### It does not work properly with FP16

If it works with FP32, please report us via GitHub issue or Discord. (please check whether there's a duplicated issue)

### The terminal is suddenly frozen during generation

Please report us via GitHub issue or Discord. (please check whether there's a duplicated issue)

## Olive (experimental support)

Refer to [ONNX Runtime](ONNX-Runtime)
