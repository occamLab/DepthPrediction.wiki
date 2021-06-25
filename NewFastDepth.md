## NewFastDepth

A SwiftUI implementation of the FastDepth app and algorithm with point cloud generation. This application was [merged](https://github.com/occamLab/DepthPrediction/pull/3) into the main branch on June 22, 2021, and as a result, the structures of both applications are extremely similar. 
***

### Function

The app uses the FastDepth CoreML model `FastDepth.mlmodel` to create a heat map of a two-dimensional image, where the pixels in the map get darker the farther away that pixel is. Likewise, points in an image that are closer get represented by lighter pixels in the heat map. The interface of the app shows the live camera input and the heat map of what is in the camera. Figure 1 shows what the app's interface looks like. (For ideal results, make sure your device's rotation is locked on portrait and turn your phone sideways so that your camera is on the upper left side of your phone facing away from you.)

Additionally, there is a button on the top of the screen that reads "Generate Cloud" and a slider. The slider is there for debugging purposes and does not do anything when used. The button generates a CSV file that can be plotted as a point cloud of the camera input. The data points are generated based on the values of the predicted depth of each pixel, and the file `ptcloud.m` is a MATLAB script that can be used to visualize these point clouds. A step-by-step process on how to access and view these point clouds can be found in the section headed **Viewing Point Clouds**.
***

### Structure

In the Xcode project, there are four folders, with the program files of the app located in `Depth Viewer`. Since this app is written in SwiftUI, there are no `.storyboard` files, and the views are programmed solely in Swift. There are four files: `AppDelegate.swift`, `ContentView.swift`, `ARViewProvider.swift`, and `PointCloud.swift`. Alongside those files are other program files such as `Experience.rcproject`, which is a file that would normally include the virtual objects that would interact with the user through augmented reality (note: this file is empty since we are using augmented reality for analysis), `Assets.xcassets` which houses the app's icon, and the folder `mlmodel`, which consists of the CoreML model off which this app predicts depth. 

#### AppDelegate.swift

A file that handles with the application's lifecycle events. The methods within this file are mostly empty but are meant to handle functions such as when the app is launched, running the background, running the foreground, and collecting data. We did not find a use for changing the AppDelegate from its original default script, since the app only has one state.

#### ContentView.swift

A file that handles the user interface. Within the file, an `ARViewProvider` class (defined in our `ARViewProvider.swift` file) is instantiated as an `ObservedObject`, which is a property wrapper that allows the view to observe the `ARViewProvider`, since that class's state changes constantly but the view's does not.

Inside the body of the `ContentView` struct is a `VStack` that displays, from top to bottom, the "Generate Cloud" button, the live camera feed, the depth map, a slider, and a text box with the slider's value. This content is displayed on the screen when the app is running in this order. The button and slider call functions within the `ARViewProvider` class, and data from the depth map is also used as inputs for other functions. There is also a struct called `ARViewContainer`, which instantiates an `ARView` that is defined within the `ARViewProvider` class. This view is empty of virtual objects, so in essence this structure does not do a whole lot.

#### PointCloud.swift

A file that creates point clouds for phones with LiDAR. If a phone is detected to have LiDAR technology, methods from the `ARViewProvider` class will be called, and those methods reference this `PointCloud` class. Some of the functions in `ARViewProvider` that create and store point clouds from the depth map take inspiration from those in this class. The main functions of this class are to create the points for a point cloud and convert those points into Strings that can be written into a CSV file. Because of how these methods are written, they only create point clouds from LiDAR input, although there is the potential to refactor the program to make point clouds from both LiDAR data and depth map data.

#### ARViewProvider.swift

The most important file in the application. This file includes the `ARViewProvider` class, which configures the app, runs the app sessions, and accounts for most of the functionality of this app. In the `session(_:didUpdate:)` function, point clouds are written from both LiDAR data (if applicable) and depth map data if the "Generate Cloud" button is pressed. The `visionRequestDidComplete(request:error:)` function runs once a request has finished being sent to the vision model (instantiated in the function `runModel()`). The function checks that `VNCoreMLFeatureEvaluation` has a value, and if so processes that value. First, it creates an MLMultiArray variable that takes in the data. The MLMultiArray is a 224x224 matrix where each cell of the matrix contains the depth value for the corresponding pixel in the image. It then converts the MultiArray to a UIImage to be displayed in the app UI and a nested array of floats to allow for easier image parsing/processing. 
***

### Viewing Point Clouds

To view point clouds, you need access to your phone's App Data. After running the Depth Viewer app and grabbing some point clouds by pressing the "Generate Cloud" button while aiming your camera at objects and rooms you want to capture. Once you are done, plug your phone into your machine running Xcode with the Depth Viewer program. On the top menu, click `Window --> Devices and Simulators` (the keyboard shortcut for this is Shift + Command + 2). 





