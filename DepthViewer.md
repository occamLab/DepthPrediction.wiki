## DepthViewer

A branch with a version of the app that is ready for users. This current version of Depth Viewer, as of July 22, 2021, uses [FastDepth](https://github.com/occamLab/DepthPrediction/wiki/NewFastDepth) to detect the depth of the central pixel and provide basic audio and haptic feedback. This feedback is proportional to the registered depth of the central pixel. The interface of the app has no buttons or text; only the feed from the rear-facing camera is displayed. 
This means a lot of the writing functions from the NewFastDepth branches, as well as the "Upload Data" button from the [`firebase`](https://github.com/occamLab/DepthPrediction/wiki/firebase-mesh-rendering) branch have been removed. Additionally, the image rendered by the FastDepth algorithm has been removed from the interface.

Since this app was duplicated from the `firebase` branch, it uploads data to Firebase. For the majority of phones without LiDAR, it will upload the image, the depth map rendered by FastDepth, the detected planes, the camera intrinsics, and the pose of the phone. (There will be a spot in the `framemetadata.json` file where data from a raycast belongs, but for most phones, the raycast will be empty.) LiDAR phones, such as the iPhone 12 Pro, will also upload data like collected meshes and the point cloud data from that specific frame. 

**Note:** This phone does not collect raycasting data because raycasting slows down the frame rate.

<img src="https://github.com/occamLab/DepthPrediction/blob/DepthViewer/Depth%20Viewer/Assets.xcassets/AppIcon.appiconset/Untitled-1.png" alt="AppIcon" width="256"/>

*Figure 1: Depth Viewer app icon*

The Depth Viewer version located in `firebase` is more suitable for data collection, since frame rate does not matter as much. Note that if co-designers or potential users do not want data collected, a feature to turn off data collection must be implemented.
