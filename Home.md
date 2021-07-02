# Welcome to the DepthPrediction wiki!
### By: Neel Dhulipala, Mario Gergis, and Merwan Yeditha 📏

## Our Work
We have been working towards augmenting or emulating the functions of LiDAR and Apple ARKit and SceneKit in general to potentially help the Clew app, Invisible Map generation, or any other future projects. Mainly, we have been exploring ways to use machine learning and neural networks with our own, proprietary training data that can improve upon in-built Apple ARKit functions. Our main vessel for data collection and exploration into this field has been our Depth Viewer app created in SwiftUI. In this app, we utilize the [FastDepth](http://fastdepth.mit.edu/) algorithm, adapted to CoreML format by [Justin Fincher](https://github.com/mumer92/FastDepth-CoreML). Originally, we used the [FCRN depth algorithm](https://github.com/iro-cp/FCRN-DepthPrediction) adapted to CoreML. We developed an app using SwiftUI, basing our code off of the earlier linked repo by Justin Fincher and [tucan9389](https://github.com/tucan9389/DepthPrediction-CoreML).

Using the Fast Depth MLmodel algorithm, we are able to feed frames of a live video feed into a neural network and locally generate realtime heatmaps that detect depth using only a single camera.

### Point Cloud and Advanced Metric Generation
Using the generated heatmaps, this app is able to project the points into world-space using camera intrinsics and transformations, and can generate point clouds for given scenes. Within a single app session, these point clouds will all be in the same space, thus allowing for multiple point clouds to be plotted together. For LiDAR enabled phones, we also generate point clouds given LiDAR data.

## Wiki Overview
The pages in this wiki provide in-depth descriptions of the work done in each branch, as well as in-depth descriptions of the app architecture. In addition, we provide descriptions of our work implementing Google Firebase analytics and the process of setting up an Ubuntu machine to run some of the offline models and training scripts that we intend to run.