Running Deep Learning models and neural networks locally can be difficult, as these models often depend on outdated libraries, hardware, and sometimes older versions of python. This is a guide on how to set up an Ubuntu machine to easily handle loading different neural networks found online.

## NVIDIA Driver Setup
Most (if not all) models depend on CUDA in some way. CUDA is a parallel computing platform and application programming interface model created by Nvidia, and as such only runs on Nvidia GPUs. The server in the Occam Lab contains three Nvidia GPUs, two Quadro K5000s and a Quadro K420. The first part of setup is to install the proper Nvidia drivers and CUDA version.

### Installing Drivers
First, check what graphics cards are installed in your system by running `lspci -vnn | grep VGA`. On [Nvidia's Driver Download Site](https://www.nvidia.com/Download/index.aspx?lang=en-us) you will be able to input the specific graphics card and OS (Linux 64 bit) and install compatible drivers. Install the .run file and execute the installer by running `sudo bash <name of runfile>.run` in the directory that the file was downloaded to. 

After installing drivers, you should be able to run `nvidia-settings` from terminal. If the settings window appears blank, it can sometimes help to restart the machine. From the settings window, you should be able to see basic information about the GPU in your system.

### Installing CUDA
Cuda can be a bit trickier to install, as hardware compatibility is not as widely spread as it is on normal drivers. Below is a table of compatible CUDA versions based on your graphics card.
Check GPU compute capability [here](https://developer.nvidia.com/cuda-gpus)


| Cuda Version  | Min Compute Capability | Max Compute Capability   |
| :------------- | :----------: | -----------: |
|Cuda 6.0 | 1.0 |  3.5|
|Cuda 6.5 | 1.1 | 5.x|
|Cuda 7.0 | 2.0 | 5.x|
|Cuda 7.5 | 2.0 | 5.x|
|Cuda 8.0 | 2.0 | 6.x|
|Cuda 9.0 | 3.0 | 7.2|
|Cuda 9.1 | 3.0 | 7.2|
|Cuda 9.2 | 3.0 | 7.2|
|Cuda 10 | 3.0 | 7.5|
|Cuda 10.1 | 3.0 |
|Cuda 10.2 | 3.0 | 
|Cuda 11.0 | | 8.0|
|Cuda 11.3 | | 8.6|

[Cuda Downloads](https://developer.nvidia.com/cuda-toolkit-archive). These are available in the same runfile configurations as the drivers are. Run `nvidia-smi` to ensure that the installation was successful. If it comes up with an error due to "driver and library version mismatch", reboot the system. If the issue persists, there was some issue either with the driver version installed or the CUDA version installed. 

Note that when you install a driver and run `nvidia-smi` it may say your CUDA version is higher than what your graphics card officially supports. The version stated in `nvidia-smi` is the maximum CUDA version that the installed driver can run, not the maximum version that the GPU can run. To check the actual installed version of CUDA on your machine, simply run `nvcc --version`.

## Software Setup
### Conda
To keep environment management simple, we will be installing anaconda. Anaconda is a virtual environment manager and package manager. Conda is helpful as you can create separate virtual environments for different projects, and update packages and python versions based on the dependencies of that single project. This becomes very useful when you encounter an older project that requires python2 and very old libraries, and you can run it in a virtual environment rather than change the system versions of installed packages. Follow [this guide](https://docs.conda.io/projects/conda/en/latest/user-guide/install/) to install Conda. Choose the miniconda option.

To create a new conda environment, simply run `conda create --name <environment name>`. Within the environment, you can install packages by running `conda install 'package name=desired version'` to install different versions of packages without messing with the system-wide packages. 

### Pytorch
Within a conda environment, install pytorch using `https://pytorch.org/get-started/previous-versions/`. It is important that the version of pytorch installed is compatible with the CUDA version. [This page](https://pytorch.org/get-started/previous-versions/) is useful to see the different versions of pytorch compatible with CUDA versions. To see your version of CUDA, run `nvcc --version`.

Note that for GPUs with compute compatibility 3.0 and earlier, pytorch will refuse to run and will return an error along the lines of `PyTorch no longer supports this GPU because it is too old. The minimum cuda capability that we support is 3.5.` In this case, you can install Pytorch from source ([instructions](https://github.com/pytorch/pytorch#from-source)) and the error should be fixed. Some repositories, though, set their own requirements, and in those cases the custom pytorch installation will not work (hint hint, they usually have a file that lists supported CUDA arches and you can be a rebel and just add the cuda arch to the list and not tell anyone).

PyTorch does not have a native build for M1 (and knowing their general inflexibility with hardware that isn't Intel/Nvidia, they probably won't soon). Until then, you can run PyTorch in CPU-only mode with Rosetta. [This](https://naturale0.github.io/machine%20learning/setting-up-m1-mac-for-both-tensorflow-and-pytorch) is a good set of instructions for how to install pytorch and tensorflow on M1 macs.

### Tensorflow
If you're installing tensorflow with conda, uou must install tensorflow while creating the conda environment. Run 
`conda create -n tf tensorflow
conda activate tf` or
`conda create -n tf-gpu tensorflow-gpu
conda activate tf-gpu` (recommended). 
Once again, make sure that the version of tensorflow you install is compatible with your version of CUDA. A table can be found [here](https://www.tensorflow.org/install/source#gpu). To check your version of gcc, run `gcc --version`.

If you're using a venv, you can just run `pip install tensorflow==<version>`. All the repos on here use tensorflow 1, so we recommend installing version 1.14.0. If you want to install tensorflow 2.0, you can just replace import statements in any tensorflow 1.0 files with `import tensorflow.compat.v1 as tf` (as we did in the FCRN predict.py file). 

**For M1 mac users**, follow [this](https://developer.apple.com/metal/tensorflow-plugin/) guide to install tensorflow. All other plugins can be installed through conda normally.

