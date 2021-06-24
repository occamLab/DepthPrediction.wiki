## The Open-CV model.
This branch contains the original DepthPrediction model written in Python and Matlab using tensorflow. 
### Program Architecture
The `predict.py` file handles sending the image to the tensorflow model and retrieves a matplotlib plot representing the heatmap. The input to the prediction function is a PIL object, which represents an image processed in Python's Pillow library. The `imgwrapper.py` file uses open-cv to capture images from the front camera and converts them to PIL files, which are then sent to the predict function. It also handles plotting the matplotlib plot.
### Running the model
We are using the version of the model trained on the NYUDepthV2 dataset. Details on the dataset can be found [here](https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html)