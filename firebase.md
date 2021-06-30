## firebase

A variation of NewFastDepth with a pipeline to a [Google Firebase](https://firebase.google.com) server. [This branch](https://github.com/occamLab/DepthPrediction/tree/firebase/Depth%20Viewer) uploads data to Firebase that can be later read and analyzed, such as images, detected planes, camera intrinsics, the transform matrix, and the phone's pose, as well as any additional information that can potentially be added. The system is also useful for collecting depth maps from a LiDAR phone. This app currently uploads this data to the Clew Sandbox server. This branch was [merged](https://github.com/occamLab/DepthPrediction/pull/4) with the [main](https://github.com/occamLab/DepthPrediction/tree/main) branch on June 30, 2021.

Click [here](https://console.firebase.google.com/u/1/project/clew-sandbox/storage/clew-sandbox.appspot.com/files/~2FPvak87CpnfXCxHwyyXP8t9P7auY2) for an example of some of the data being uploaded to Firebase. The folders are different trials, and inside of the folders are more folders with frame numbers. The data stored for each frame will include an image captured by the camera, a depth map (if the phone collecting this data has a LiDAR camera, which this does not), and a *metadata.json* file that includes data such as the detected planes, the camera intrinsics, and other specs. 

<img src="https://firebase.google.com/downloads/brand-guidelines/PNG/logo-standard.png" alt="firebase_logo" width="450"/>

***

### Function

With the initialization of a class we made called `TrialManager`, which manages stages of data collection, the app collects data from every tenth `ARFrame`. In the `session(_:didUpdate:)` function, a block of code was added that initializes an `ARFrameDataLog`, which includes a JPEG image of the camera's input, a JPEG image of the heat map, a JPEG image of a depth map (if device has LiDAR), the camera intrinsics, the detected planes, the device's pose, and true North, if that is defined. This is initialized using an extension of `ARFrame` called `toLogFrame(type:trueNorthTransform:)` (our code sets `trueNorthTransform` to **`nil`**). Afterwards, this frame data log is compiled as metadata and converted into a JSON (with the exception of the JPEG files). When the button "Upload Data" is pressed, one trial ends and another begins. When the trial is ended, the `metadata.json`, `frame.jpg`, `heatmap.jpg`, and `depthmap.jpg` (if applicable) are pushed into Firebase under a folder that represents the trial's name. All these trial folders are saved in Firebase under the directory of the user's UUID, which is a unique ID that every user gets when they install Depth Viewer. (The link above to the Firebase server brings you to data from `ndhulipala1`'s phone, an iPhone SE 2nd gen. 📱)

***

### Structure
*This structure section refers to parts of the app that collect and upload data. For more on the app's general architecture, see [NewFastDepth (structure)](https://github.com/occamLab/DepthPrediction/wiki/NewFastDepth#structure).*

There are a few key files that have been added to the Depth Prediction app's architecture to collect and upload data to Google Firebase. Two of these files are [`TrialManager.swift`](https://github.com/occamLab/DepthPrediction/blob/firebase/Depth%20Viewer/TrialManager.swift) and [`ARExtensions.swift`](https://github.com/occamLab/DepthPrediction/blob/firebase/Depth%20Viewer/ARExtensions.swift). There are multiple other files in the [`FirebaseHelpers`](https://github.com/occamLab/DepthPrediction/tree/firebase/Depth%20Viewer/FirebaseHelpers) folder that are called on by these two files, and some of these files will also be generally explained, although briefly. 

#### TrialManager.swift

*TODO*

#### ARExtensions.swift

*TODO*

#### Miscellaneous

*TODO*
