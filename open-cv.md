## The Open-CV model.
This branch contains the original DepthPrediction model written in Python and Matlab using tensorflow and an implementation where we feed live camera images from a laptop into FCRN. This is for testing purposes only.
### Program Architecture
The `predict.py` file handles sending the image to the tensorflow model and retrieves a matplotlib plot representing the heatmap. The input to the prediction function is a PIL object, which represents an image processed in Python's Pillow library. The `imgwrapper.py` file uses open-cv to capture images from the front camera (webcam) and converts them to PIL files, which are then sent to the predict function. It also handles plotting the matplotlib plot. The `plot_mpl` function runs the original implementation and plots the image in matplotlib. The `plot_cv` function plots it as an open-cv grayscale image, which allows for more flexibility with saving the image.
### Running the model
#### Tensorflow
We are using the version of the model trained on the NYUDepthV2 dataset. Details on the dataset can be found [here](https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html). You must install the [.ckpt model files](campar.in.tum.de/files/rupprecht/depthpred/NYU_FCRN-checkpoint.zip) and place them into the `tensorflow/models` folder (these files are too big to store on github). To run the webcam implementation, simply run it in python3 on a command line. To run the prediction algorithm with a single file, run the `predict.py` file in an interpreter by typing `python -i predict.py` (or python3 depending on your setup). Then, process your image with Pillow with `img = Image.open('file path to your image')`. Then, run the predict function with `pred = predict('models/NYU_FCRN.ckpt', img)`. Pred will be the matplotlib plot that can be plotted using similar settings to those shown in the `plot_mpl` function.

**Dependencies**

The dependencies of this model are the following
- tensorflow
- opencv
- numpy
- pillow
- matplotlib

We recommend using conda to install these libraries, particularly tensorflow, and create a virtual environment. Installation instructions for conda can be found [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/). Make sure to install conda to your home directory (it makes everything easier). 

**For M1 mac users**, follow [this](https://developer.apple.com/metal/tensorflow-plugin/) guide to install tensorflow. All other plugins can be installed through conda normally. [This](https://naturale0.github.io/machine%20learning/setting-up-m1-mac-for-both-tensorflow-and-pytorch) is a good set of instructions for how to install pytorch and tensorflow on M1 macs. Once pytorch has optimized for M1 (pls facebook) this method will be obsolete. The tensorflow instructions in the tutorial are outdated and should be replaced with those on the apple site linked above.

Install packages using `conda install <package name>`.
### Changes from the original repository
We added the ability to plot using images pulled from the front camera, convert the image to an open-cv array, and added compatibility to tensorflow 2 (it would break earlier). 

#### MATLAB
Firstly, it is important to note that M1 Macs *cannot* run the MATLAB portion, since a more powerful GPU is required. Additionally, it is important that the GPU has the [latest driver](https://www.nvidia.com/Download/index.aspx), you have the [latest CUDA toolbox installed](https://developer.nvidia.com/cuda-toolkit), and the GPU being used is aligned correctly with what version of MATLAB is required. The Occam machine, as of July 27, 2021, used MATLAB R2021a, a GeForce GTX 1060 with nvidia-driver-440 and [Cuda 11.0](https://developer.nvidia.com/cuda-11.0-download-archive). (For the driver, we used Ubuntu's Software and Updates application and searched for "Additional Drivers." After restarting the computer, the drivers were active. You can check this by typing `lshw -c video` in terminal. If the `configuration` in the output shows `driver=nvidia` and not something different like `driver=nouveau`, you should be good.) To make sure your GPU is compatible with MATLAB, type `gpuDevice` in the MATLAB terminal and it should return the information about your GPU. If it returns 0 or an error saying the GPU is not compatible, your driver may be outdated or not from a proprietary source, such as NVIDIA in this case.

To use this portion, a library for using convolutional neural networks called [MatConvNet](https://www.vlfeat.org/matconvnet/) must be installed. On the Occam machine, I installed it next to the depth prediction directory in `Documents`. Installing the latest version should work, although it is important to note what version you are installing, since some slight modification might be needed.

Once you have installed it, follow the instructions [here](https://www.vlfeat.org/matconvnet/install/) to compile and set it up. Make sure you compile it with the GPU. To compile it correctly for what will be done, use the following command in the MATLAB terminal after `cd`ing to where `vl_compilenn` is located. (The location of `vl_compilenn` is specified in the tutorial; it is under `matconvnet-1.0-betaxx/matlab/vl_compilenn`).

    vl_compilenn('enableGpu', true, 'cudaPath', '/usr/local/cuda-11', 'enableImreadJpeg', true)
    
Replace the path that we used for where `cuda-11` was stored appropriately. Optionally, you can specify that you are using the Cuda compiler NVCC by typing `'cudaMethod', 'nvcc', `  before `'cudaPath'` in the line above, although it should use NVCC automatically anyways.

Once it is set up, go back to the `open-cv` directory. If you plan on running `evaluateNYU.m` inside the `matlab` folder, make sure to change the version of MatConvNet that you are using at the top of the file. Do the same for `setupMatConvNet.m`, and likewise for `evaluateMake3D.m` if you plan on running that. If all is done correctly and you run `evaluateNYU` in your MATLAB terminal, it should download a sample dataset and run it through FCRN. 
