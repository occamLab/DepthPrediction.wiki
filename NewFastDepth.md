## NewFastDepth

A [SwiftUI](https://developer.apple.com/documentation/swiftui/) implementation of the FastDepth app and algorithm with point cloud generation. This application was [merged](https://github.com/occamLab/DepthPrediction/pull/3) into the [main branch](https://github.com/occamLab/DepthPrediction/wiki/main-(master)) on June 22, 2021, and as a result, the structures of both applications are extremely similar. Shown below is the application icon.

![AppIcon](https://github.com/occamLab/DepthPrediction/blob/main/Depth%20Viewer/Assets.xcassets/AppIcon.appiconset/appicon.png)

*Figure 1: Original Depth Viewer app icon*
***

### Function

The app uses the [FastDepth](https://github.com/JustinFincher/FastDepth-CoreML/blob/master/Models/FastDepth.mlmodel) CoreML model `FastDepth.mlmodel` to create a heat map of a two-dimensional image, where the pixels in the map get darker the farther away that pixel is. Likewise, points in an image that are closer get represented by lighter pixels in the heat map. The interface of the app shows the live camera input and the heat map of what is in the camera. Figure 1 shows what the app's interface looks like. (For ideal results, make sure your device's rotation is locked on portrait and turn your phone sideways so that your camera is on the upper left side of your phone facing away from you.)

Additionally, there is a button on the top of the screen that reads "Generate Cloud" and a slider. The slider is there for debugging purposes and does not do anything when used. The button generates a CSV file that can be plotted as a point cloud of the camera input. The data points are generated based on the values of the predicted depth of each pixel, and the file `ptcloud.m` is a MATLAB script that can be used to visualize these point clouds. A step-by-step process on how to access and view these point clouds can be found in the section headed [Viewing Point Clouds](https://github.com/occamLab/DepthPrediction/wiki/NewFastDepth#viewing-point-clouds).
***

### Structure

In the Xcode project, there are four folders, with the program files of the app located in `Depth Viewer`. Since this app is written in SwiftUI, there are no `.storyboard` files, and the views are programmed solely in Swift. There are four files: [`AppDelegate.swift`](https://github.com/occamLab/DepthPrediction/blob/NewFastDepth/Depth%20Viewer/AppDelegate.swift), [`ContentView.swift`](https://github.com/occamLab/DepthPrediction/blob/NewFastDepth/Depth%20Viewer/ContentView.swift), [`ARViewProvider.swift`](https://github.com/occamLab/DepthPrediction/blob/NewFastDepth/Depth%20Viewer/ARViewProvider.swift), and [`PointCloud.swift`](https://github.com/occamLab/DepthPrediction/blob/NewFastDepth/Depth%20Viewer/PointCloud.swift). Alongside those files are other program files such as `Experience.rcproject`, which is a file that would normally include the virtual objects that would interact with the user through augmented reality (note: this file is empty since we are using augmented reality for analysis), `Assets.xcassets` which houses the app's icon, and the folder `mlmodel`, which consists of the CoreML model off which this app predicts depth. 

#### AppDelegate.swift

A file that handles with the application's lifecycle events. The methods within this file are mostly empty but are meant to handle functions such as when the app is launched, running the background, running the foreground, and collecting data. We did not find a use for changing the AppDelegate from its original default script, since the app only has one state.

#### ContentView.swift

A file that handles the user interface. Within the file, an `ARViewProvider` class (defined in our `ARViewProvider.swift` file) is instantiated as an `ObservedObject`, which is a property wrapper that allows the view to observe the `ARViewProvider`, since that class's state changes constantly but the view's does not.

Inside the body of the `ContentView` struct is a `VStack` that displays, from top to bottom, the "Generate Cloud" button, the live camera feed, the depth map, a slider, and a text box with the slider's value. This content is displayed on the screen when the app is running in this order. The button and slider call functions within the `ARViewProvider` class, and data from the depth map is also used as inputs for other functions. There is also a struct called `ARViewContainer`, which instantiates an `ARView` that is defined within the `ARViewProvider` class. This view is empty of virtual objects, so in essence this structure does not do a whole lot.

#### PointCloud.swift

A file that creates point clouds for phones with LiDAR. If a phone is detected to have LiDAR technology, methods from the `ARViewProvider` class will be called, and those methods reference this `PointCloud` class. Some of the functions in `ARViewProvider` that create and store point clouds from the depth map take inspiration from those in this class. The main functions of this class are to create the points for a point cloud and convert those points into Strings that can be written into a CSV file. Because of how these methods are written, they only create point clouds from LiDAR input, although there is the potential to refactor the program to make point clouds from both LiDAR data and depth map data.

#### ARViewProvider.swift

The most important file in the application. This file includes the `ARViewProvider` class, which configures the app, runs the app sessions, and accounts for most of the functionality of this app. In the `session(_:didUpdate:)` function, point clouds are written from both LiDAR data (if applicable) and depth map data if the "Generate Cloud" button is pressed. The `visionRequestDidComplete(request:error:)` function runs once a request has finished being sent to the vision model (instantiated in the function `runModel()`). The function checks that `VNCoreMLFeatureEvaluation` has a value, and if so processes that value. First, it creates an MLMultiArray variable that takes in the data. The MLMultiArray is a 224x224 matrix where each cell of the matrix contains the depth value for the corresponding pixel in the image. It then converts the MultiArray to a UIImage to be displayed in the app UI and a nested array of floats to allow for easier image parsing/processing. Finally, it activates haptics, which runs at a rate proportional to the perceived depth of the central pixel. (**Note:** In newer versions of this app, like the version updated with Firebase connectivity in [firebase](https://github.com/occamLab/DepthPrediction/wiki/firebase-mesh-rendering), haptics were removed due to strain on the processor. They still remain in this version for reference.)

One other important function in the program is `getPointCloud(frame:imgArray:)`, the function that creates point clouds from the depth map. The function starts by initializing the camera intrinsics matrix, which is defined by the type of camera on the user's phone, the transform matrix, which depends on the position of the user's phone relative to where the user start his or her phone, and the rotation matrix, which rotates the point cloud 90 degrees counterclockwise around the z-axis due to how the map renders. The app loops through a new array of 300x224, since the point cloud must be rendered in 4:3 resolution (instead of 1:1). The outer edges of the photo will be filled in by empty pixels. Each pixel within the image will be converted to a vector and normalized. Finally, using the transform and rotation matrices, the point cloud is then rotated and transformed before it is returned. The function `saveSceneDepth(depthMapBuffer:confMapBuffer:getConfidenceLevels:)` is similar, except it calls functions from the `PointCloud` class and is used specifically for creating LiDAR point clouds. 

Finally, there are multiple functions that *write* data and store them into files within the application's data (e.g. `write(pointCloud:fileName:frame:)`). The structure for these functions is very similar, especially if they are being written into CSV files. Firstly, the numerical data is converted into a String. If the data is in the form of an array or matrix, each row is written in the format of `"\(array[0]), \(array[1]), ... \(array[n-1]), \(array[n])\n"`. The `"\n"` at the end is a line break, indicating that this is one row of a matrix. The subsequent rows would be written afterwards. This process could be achieved using a `for` loop. Once this is done, the Documents Directory of the App Data is initialized and all of the data is written into it. The example below is from the `write(pointCloud:fileName:frame:)` function, where `cloudData` is a massive String with all the points of a point cloud. 

    let documentsDirectory = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
    let url = documentsDirectory.appendingPathComponent(fileName)
    if let cloudData = pointCloudData.data(using: .utf8) {
        try? cloudData.write(to: url, options: [.atomic])
    }

This block of code is relatively consistent between all the write functions. It initializes the `documentsDirectory`, creates a file with the name `fileName`, checks that the data `cloudData` (a String of the format shown above) is parsable, and writes that data into the newly made file.
***

### Viewing Point Clouds

To view point clouds, you need access to your phone's App Data. After running the Depth Viewer app and grabbing some point clouds by pressing the "Generate Cloud" button while aiming your camera at objects and rooms you want to capture. Once you are done, plug your phone into your machine running Xcode with the Depth Viewer program. On the top menu, click `Window --> Devices and Simulators` (the keyboard shortcut for this is Shift + Command + 2). If your iPhone (or other device that this app is running on) is connected to your machine, a Window like that of Figure X will show. Click on "Depth Viewer" to highlight it before clicking on the Gear icon located just below it, and click "Download Container." Then, click "Save", and a Finder window should open with the `.xcappdata` file highlighted.

You may notice that double clicking this file opens a blank window. To access the app data, right click on the file and click "Show Package Contents." This will open another Finder window. Open the "AppData" folder and then the "Documents" folder. Inside here will be data that were written in by the write functions in `ARViewProvider.swift`, or the point clouds, which are stored as CSV files.

To view these point clouds, move these CSV files onto your Desktop. In the main/master repository, there is a file `ptcloud.m`, which is a basic MATLAB script that displays point clouds. Open this file on MATLAB. After navigating to your Desktop through MATLAB's terminal (or using the File Explorer option MATLAB provides), copy the name of the file of the point cloud you want to read and paste it into line 3, which reads `ptCloud = readmatrix('fileName.csv')`. Replace `'fileName.csv'` with the name of your point cloud file. After running the script, your point cloud will appear in a new window. Fair warning: rotating point clouds or any 3D plot on MATLAB can be a bit of a hassle. Good luck!
