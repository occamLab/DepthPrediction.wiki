## The Open-CV model.
This branch contains the original DepthPrediction model written in Python and Matlab using tensorflow. 
### Program Architecture
The `predict.py` file handles sending the image to the tensorflow model and retrieves a matplotlib plot representing the heatmap. The input to the prediction function is a PIL object, which represents an image processed in Python's Pillow library. The `imgwrapper.py` file uses open-cv to capture images from the front camera (webcam) and converts them to PIL files, which are then sent to the predict function. It also handles plotting the matplotlib plot. The `plot_mpl` function runs the original implementation and plots the image in matplotlib. The `plot_cv` function plots it as an open-cv grayscale image, which allows for more flexibility with saving the image.
### Running the model
We are using the version of the model trained on the NYUDepthV2 dataset. Details on the dataset can be found [here](https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html). You must install the [.ckpt model files](campar.in.tum.de/files/rupprecht/depthpred/NYU_FCRN-checkpoint.zip) and place them into the `tensorflow/models` folder (these files are too big to store on github). To run the webcam implementation, simply run it in python3 on a command line. To run the prediction algorithm with a single file, run the `predict.py` file in an interpreter by typing `python -i predict.py` (or python3 depending on your setup). Then, process your image with Pillow with `img = Image.open('file path to your image')`. Then, run the predict function with `pred = predict('models/NYU_FCRN.ckpt', img)`. Pred will be the matplotlib plot that can be plotted using similar settings to those shown in the `plot_mpl` function.
### Dependencies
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

