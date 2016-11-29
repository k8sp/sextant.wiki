# GPU FAQ

## Nvidia-docker

## nvidia/cuda image

## CUDA 与 Nvidia driver
* CUDA 的版本和 Nvidia driver 有一定的依赖关系，如表所示：

## cuDNN 的版本


>NVIDIA cuDNN is a GPU-accelerated library of primitives for deep neural networks.

>Please check your framework documentation to determine the recommended version of cuDNN.
If you are using cuDNN with a Pascal (GTX 1080, GTX 1070), version 5 or later is required.

>Download cuDNN v5.1 (August 10, 2016), for CUDA 8.0

>Download cuDNN v5.1 (August 10, 2016), for CUDA 7.5

>Download cuDNN v5 (May 27, 2016), for CUDA 8.0

>Download cuDNN v5 (May 12, 2016), for CUDA 7.5

>Download cuDNN v4 (Feb 10, 2016), for CUDA 7.0 and later.

https://developer.nvidia.com/rdp/cudnn-download

```
cuDNN v5.1 has different versions for CUDA 7.5 and CUDA 8.0
cuDNN v5   has different versions for CUDA 7.5 and CUDA 8.0
cuDNN v4 and v3 both require CUDA 7.0
cuDNN v2 and v1 both require CUDA 6.5
All cuDNN versions require compute capability >= 3.0 devices
```
http://stackoverflow.com/questions/33760192/how-to-know-which-cudnn-version-one-should-use

## 参考
* https://github.com/NVIDIA/nvidia-docker/wiki/CUDA