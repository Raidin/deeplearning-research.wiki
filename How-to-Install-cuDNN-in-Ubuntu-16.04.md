* [Download cuDNN](https://developer.nvidia.com/rdp/cudnn-archive) according to cuda version
  * sample version : cudnn-10.0-linux-x64-v7.6.4.38.tgz
```sh
$ cd [Path to cuDNN Download]
$ tar -xzvf cudnn-10.0-linux-x64-v7.6.4.38.tgz
$ sudo mv cuda/include/cudnn.h /usr/local/cuda/include
$ sudo mv cuda/lib64/libcudnn* /usr/local/cuda/lib64
$ sudo chmod a+r /usr/local/cuda/include/cudnn.h /usr/local/cuda/lib64/libcudnn*
$ rm -rf cuda
```