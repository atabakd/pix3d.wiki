# WIP
## TensorFlow

We have installed tensorflow 1.1.0 using pip and downloaded the *.so files according to the C API tensorflow website:
https://www.tensorflow.org/install/lang_c

The file for version 1.1.0 is:
https://storage.googleapis.com/tensorflow/libtensorflow/libtensorflow-gpu-linux-x86_64-1.1.0.tar.gz
 
Then, we need to define the following env_variable:

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64:/usr/local/cuda/extras/CUPTI/lib64:_/path/to/the/extrated/tensorflow-tar/_**lib**
