## DepthViewer

A branch with a version of the app that is ready for users. This current version of Depth Viewer, as of July 22, 2021, uses [FCRN](https://arxiv.org/pdf/1606.00373.pdf) to detect the depth of the central pixel and provide basic audio and haptic feedback. This feedback is proportional to the registered depth of the central pixel. The interface of the app has two buttons at the top of the screen for toggling between meters and feet for when distances are read out to the user. There are other buttons that can be uncommented from the `ContentView` for either debugging or other testing options. Reading the comments explains their purposes.

Since this app was duplicated from the `firebase` branch, it uploads data to Firebase. For the majority of phones without LiDAR, it will upload the image, the depth map rendered by FastDepth, the detected planes, the camera intrinsics, and the pose of the phone. (There will be a spot in the `framemetadata.json` file where data from a raycast belongs, but for most phones, the raycast will be empty.) LiDAR phones, such as the iPhone 12 Pro, will also upload data like collected meshes and the point cloud data from that specific frame. 

**Note:** This app does not collect raycasting data because raycasting slows down the frame rate. This ability can be turned back on, however, if need be.

<img src="https://github.com/occamLab/DepthPrediction/blob/DepthViewer/Depth%20Viewer/Assets.xcassets/AppIcon.appiconset/Untitled-1.png" alt="AppIcon" width="256"/>

*Figure 1: Depth Viewer app icon*
***

### Function

The app uses the [FCRN](https://github.com/iro-cp/FCRN-DepthPrediction) CoreML model `FCRN.mlmodel` to create a heat map of a two-dimensional image, where the pixels in the map get darker the farther away that pixel is. Likewise, points in an image that are closer get represented by lighter pixels in the heat map. The interface of the app shows the live camera input and the heat map of what is in the camera. 

For testing with users and co-designers, there are two buttons on top for switching between announcing the depth of the center pixel in "Meters" and "Feet". There are other controls that are commented out in the ContentView that can be enabled. For example, there is a toggle that can change whether the phone predicts depth with FCRN or ARFeaturePoints. Additionally, there is a "Capture" button that saves information about the current frame, including the pointcloud produced by FCRN and LiDAR, if the user has a LiDAR phone. This data gets saved into the AppData and can be accessed later. For more information about this, please reference the [Mesh Rendering via AppData](https://github.com/occamLab/DepthPrediction/wiki/DepthViewer#mesh-rendering-via-appdata) section.

With the initialization of a class we made called `TrialManager`, which manages stages of data collection, the app collects data from every tenth `ARFrame`. In the `session(_:didUpdate:)` function, a block of code was added that initializes an `ARFrameDataLog`, which includes a JPEG image of the camera's input, a JPEG image of the heat map, a JPEG image of a depth map (if device has LiDAR), the camera intrinsics, the detected planes, the device's pose, and true North, if that is defined. This is initialized using an extension of `ARFrame` called `toLogFrame(type:trueNorthTransform:)` (our code sets `trueNorthTransform` to **`nil`**). Afterwards, this frame data log is compiled as metadata and converted into a JSON (with the exception of the JPEG files). When the button "Upload Data" is pressed, one trial ends and another begins. When the trial is ended, the `metadata.json`, `frame.jpg`, `heatmap.jpg`, `depthmap.jpg` (removed/commented out) and `meshes.pb` are pushed into Firebase under a folder that represents the trial's name. Outside of these folders labeled after the frame they were captured on, there are two more JSON files with data that was logged throughout the whole process under `log.json` and `poses.json`. All these trial folders are saved in Firebase under the directory of the user's UID, which is a unique ID that every user gets when they install Depth Viewer. (The link above to the Firebase server brings you to data from `ndhulipala1`'s phone, an iPhone SE 2nd gen. (no LiDAR))
***

### Structure

In the Xcode project, there are four folders, with the program files of the app located in `Depth Viewer`. Since this app is written in SwiftUI, there are no `.storyboard` files, and the views are programmed solely in Swift. There are four files: [`AppDelegate.swift`](https://github.com/occamLab/DepthPrediction/blob/NewFastDepth/Depth%20Viewer/AppDelegate.swift), [`ContentView.swift`](https://github.com/occamLab/DepthPrediction/blob/NewFastDepth/Depth%20Viewer/ContentView.swift), [`ARViewProvider.swift`](https://github.com/occamLab/DepthPrediction/blob/NewFastDepth/Depth%20Viewer/ARViewProvider.swift), and [`PointCloud.swift`](https://github.com/occamLab/DepthPrediction/blob/NewFastDepth/Depth%20Viewer/PointCloud.swift). Alongside those files are other program files such as `Experience.rcproject`, which is a file that would normally include the virtual objects that would interact with the user through augmented reality (note: this file is empty since we are using augmented reality for analysis), `Assets.xcassets` which houses the app's icon, and the folder `mlmodel`, which consists of the CoreML model off which this app predicts depth. 

There are a few key files that have been added to the Depth Prediction app's architecture to collect and upload data to Google Firebase as well. Two of these files are [`TrialManager.swift`](https://github.com/occamLab/DepthPrediction/blob/firebase/Depth%20Viewer/TrialManager.swift) and [`ARExtensions.swift`](https://github.com/occamLab/DepthPrediction/blob/firebase/Depth%20Viewer/ARExtensions.swift). There are multiple other files in the [`FirebaseHelpers`](https://github.com/occamLab/DepthPrediction/tree/firebase/Depth%20Viewer/FirebaseHelpers) folder that are called on by these two files. 

#### AppDelegate.swift

A file that handles with the application's lifecycle events. The methods within this file are mostly empty but are meant to handle functions such as when the app is launched, running the background, running the foreground, and collecting data. We did not find a use for changing the AppDelegate from its original default script, since the app only has one state.

#### ContentView.swift

A file that handles the user interface. Within the file, an `ARViewProvider` class (defined in our `ARViewProvider.swift` file) is instantiated as an `ObservedObject`, which is a property wrapper that allows the view to observe the `ARViewProvider`, since that class's state changes constantly but the view's does not.

Inside the body of the `ContentView` struct is a `VStack` that displays, from top to bottom, the "Meters" and "Feet" buttons, the live camera feed, and the depth map. This content is displayed on the screen when the app is running in this order. There is also a struct called `ARViewContainer`, which instantiates an `ARView` that is defined within the `ARViewProvider` class. This view is empty of virtual objects, so in essence this structure does not do a whole lot.

#### PointCloud.swift

A file that creates point clouds for phones with LiDAR. If a phone is detected to have LiDAR technology, methods from the `ARViewProvider` class will be called, and those methods reference this `PointCloud` class. Some of the functions in `ARViewProvider` that create and store point clouds from the depth map take inspiration from those in this class. The main functions of this class are to create the points for a point cloud and convert those points into Strings that can be written into a CSV file. Because of how these methods are written, they only create point clouds from LiDAR input, although there is the potential to refactor the program to make point clouds from both LiDAR data and depth map data.

#### ARViewProvider.swift

The most important file in the application. This file includes the `ARViewProvider` class, which configures the app, runs the app sessions, and accounts for most of the functionality of this app. In the `session(_:didUpdate:)` function, point clouds are written from both LiDAR data (if applicable) and depth map data if the "Capture" button is pressed. The `visionRequestDidComplete(request:error:)` function runs once a request has finished being sent to the vision model (instantiated in the function `runModel()`). The function checks that `VNCoreMLFeatureEvaluation` has a value, and if so processes that value. First, it creates an MLMultiArray variable that takes in the data. The MLMultiArray is a 224x224 matrix where each cell of the matrix contains the depth value for the corresponding pixel in the image. It then converts the MultiArray to a UIImage to be displayed in the app UI and a nested array of floats to allow for easier image parsing/processing. This depth information is then announced through VoiceOver to the user.

One other important function in the program is `getPointCloud(frame:imgArray:)`, the function that creates point clouds from the depth map. The function starts by initializing the camera intrinsics matrix, which is defined by the type of camera on the user's phone, the transform matrix, which depends on the position of the user's phone relative to where the user start his or her phone, and the rotation matrix, which rotates the point cloud 90 degrees counterclockwise around the z-axis due to how the map renders. The app loops through a new array of 128x160, since the point cloud must be rendered in 4:3 resolution. The outer edges of the photo will be filled in by empty pixels. Each pixel within the image will be converted to a vector and normalized. Finally, using the transform and rotation matrices, the point cloud is then rotated and transformed before it is returned. The function `saveSceneDepth(depthMapBuffer:confMapBuffer:getConfidenceLevels:)` is similar, except it calls functions from the `PointCloud` class and is used specifically for creating LiDAR point clouds. 

Finally, there are multiple functions that *write* data and store them into files within the application's data (e.g. `write(pointCloud:fileName:frame:)`). The structure for these functions is very similar, especially if they are being written into CSV files. Firstly, the numerical data is converted into a String. If the data is in the form of an array or matrix, each row is written in the format of `"\(array[0]), \(array[1]), ... \(array[n-1]), \(array[n])\n"`. The `"\n"` at the end is a line break, indicating that this is one row of a matrix. The subsequent rows would be written afterwards. This process could be achieved using a `for` loop. Once this is done, the Documents Directory of the App Data is initialized and all of the data is written into it. The example below is from the `write(pointCloud:fileName:frame:)` function, where `cloudData` is a massive String with all the points of a point cloud. 

    let documentsDirectory = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
    let url = documentsDirectory.appendingPathComponent(fileName)
    if let cloudData = pointCloudData.data(using: .utf8) {
        try? cloudData.write(to: url, options: [.atomic])
    }

This block of code is relatively consistent between all the write functions. It initializes the `documentsDirectory`, creates a file with the name `fileName`, checks that the data `cloudData` (a String of the format shown above) is parsable, and writes that data into the newly made file.

#### TrialManager.swift

A file that manages data collection and uploading that data to Firebase. While there are many files that are responsible for some of these individual tasks (e.g. `FirebaseHelpers/UploadManager.swift` holds the function that uploads data of any type to Firebase), `TrialManager.swift` calls functions from these files. The file begins with a structure called `ARFrameDataLog`, which is defined as holding data such as the timestamp, the JPEG data of both the camera input, the heat map, and a depth map (if the phone has LiDAR), the detected planes, the pose of the phone, the intrinsics, true North, and any collected meshes, given a frame. This struct has two functions, one which writes a majority of said data into a JSON file (`metaDataAsJSON()`) and another that writes the meshes into a protobuf format (`meshesToProtobuf`). 

Following the struct, there is the class `TrialManager`, which manages trials, or spans of time where data is collected and stored. Within the class is mostly functions designed to log data, such as `logString`, which logs any data in the form of a `String`. This logged data is uploaded as JSON files within the trial directory in Firebase but not within the individual folders of frames themselves. One other important function is `uploadAFrame(baseTrialPath:frameSequenceNumber:frame:)`, which uploads `metadata.json`, `frame.jpg`, `heatmap.jpg`, `depthmap.jpg` (currently commented out), and `meshes.pb` into a directory named after the frame numbers. Finally, there are three functions that manage the state of a trial. The function `finalizeTrial()` ends a trial, as well as uploading different logged data, such as general messages and dictionaries, poses, and configurations (needs clarification). The function `startTrial()` creates a new trial under the user's UID. Finally, the function `resetInternalState()` resets all the state variables to 0, empty, or `nil`, depending on the type of variable. 

#### ARExtensions.swift

A file which consists of extensions to three main ARKit classes that are used frequently in Depth Viewer: `ARPlaneAnchor`, `ARCamera`, and `ARFrame`. These extensions include various functions that display properties of the three classes. There are a few important functions that are used in `TrialManager.swift` that are especially important. For example, under `ARFrame`, the function `toLogFrame(type:trueNorthTransform:logMeshes:)` is used to create the `ARFrameDataLog` necessary to add and upload frames to Firebase. This function is called in `ARViewProvider.swift` to initialize a data log on line 101 (as of July 2, 2021).

Another important function is `getMeshArrays()`, which extracts the meshes created within an `ARFrame`. These meshes are uploaded onto Firebase before getting pulled, converted to a CSV file, and mapped.

#### AppDelegate.swift

This file, which initializes and defines certain states of the app, has been modified to allow for Firebase connectivity. The main `application(_:didFinishLaunchingWithOptions:)` function has been modified to generate a unique UID for every user that uses the app for the first time. This UID is useful, since it helps to connect every section of logged data to a user. The other functions remain untouched. Below is the code, which is very universal and can be applied to any application under the `application()` function.

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        FirebaseApp.configure()
        if (Auth.auth().currentUser == nil) {
            Auth.auth().signInAnonymously() { (authResult, error) in
                guard let authResult = authResult else {
                    print("login error", error!.localizedDescription)
                    return
                }
                print("successful login \(String(describing: Auth.auth().currentUser?.uid))")
            }
        }
        //
        // Here would be the code that would open your ContentView/ViewController
        //
        return true
    }

**Note** that the UID is a completely random string and does not store any of the user's personal information. 
***

### Firebase

A variation of NewFastDepth with a pipeline to a [Google Firebase](https://firebase.google.com) server. [This branch](https://github.com/occamLab/DepthPrediction/tree/firebase/Depth%20Viewer) uploads data to Firebase that can be later read and analyzed, such as images, detected planes, camera intrinsics, the transform matrix, and the phone's pose, as well as any additional information that can potentially be added. The system is also useful for collecting depth maps from a LiDAR phone. This app currently uploads this data to the Clew Sandbox server. This branch was [merged](https://github.com/occamLab/DepthPrediction/pull/4) with the [main](https://github.com/occamLab/DepthPrediction/tree/main) branch on June 30, 2021.

Click [here](https://console.firebase.google.com/u/1/project/clew-sandbox/storage/clew-sandbox.appspot.com/files/~2FPvak87CpnfXCxHwyyXP8t9P7auY2) for an example of some of the data being uploaded to Firebase. (Note: This link can only be accessed by those with permissions to view data in the Clew Sandbox server on Firebase.) The folders are different trials, and inside of the folders are more folders with frame numbers. The data stored for each frame will include an image captured by the camera, a depth map (if the phone collecting this data has a LiDAR camera, which this does not), and a *metadata.json* file that includes data such as the detected planes, the camera intrinsics, and other specs. 

<img src="https://firebase.google.com/downloads/brand-guidelines/PNG/logo-standard.png" alt="firebase_logo" width="450"/>

*Figure 2: Firebase Logo*

***

### Mesh Rendering via AppData

To view point clouds, you need access to your phone's App Data. After running the Depth Viewer app and grabbing some point clouds by pressing the "Generate Cloud" button while aiming your camera at objects and rooms you want to capture. Once you are done, plug your phone into your machine running Xcode with the Depth Viewer program. On the top menu, click `Window --> Devices and Simulators` (the keyboard shortcut for this is Shift + Command + 2). If your iPhone (or other device that this app is running on) is connected to your machine, a Window like that of Figure X will show. Click on "Depth Viewer" to highlight it before clicking on the Gear icon located just below it, and click "Download Container." Then, click "Save", and a Finder window should open with the `.xcappdata` file highlighted.

You may notice that double clicking this file opens a blank window. To access the app data, right click on the file and click "Show Package Contents." This will open another Finder window. Open the "AppData" folder and then the "Documents" folder. Inside here will be data that were written in by the write functions in `ARViewProvider.swift`, or the point clouds, which are stored as CSV files.

To view these point clouds, move these CSV files onto your Desktop. In the main/master repository, there is a file `ptcloud.m`, which is a basic MATLAB script that displays point clouds. Open this file on MATLAB. After navigating to your Desktop through MATLAB's terminal (or using the File Explorer option MATLAB provides), copy the name of the file of the point cloud you want to read and paste it into line 3, which reads `ptCloud = readmatrix('fileName.csv')`. Replace `'fileName.csv'` with the name of your point cloud file. After running the script, your point cloud will appear in a new window. Fair warning: rotating point clouds or any 3D plot on MATLAB can be a bit of a hassle. Good luck!

### Mesh Rendering via Firebase

As of July 9, 2021, this app creates and uploads meshes onto Firebase, if the phone being used is a LiDAR phone. These meshes are uploaded as Protobuf files, where they then can be read, rewritten as PLY (Polygon) files, and displayed. Below I will show how to read and display these meshes, since they are uploaded from the application automatically. This is assuming you have went through the setup process of setting up your Google credentials locally and installed `gsutil`. If you have not, [click here](https://github.com/occamLab/DepthPrediction/wiki/Setting-Up-Credentials-and-gsutil).

<img src="https://github.com/occamLab/DepthPrediction/blob/main/Pictures/mac_hallways.png" alt="Mac_meshes" width="450"/>

*Figure 3: Rendered mesh of parts of the first and second floor of the Miller Academic Center*

1. Once you have uploaded your data to Firebase by just scanning the space you want to scan with your phone, go to the [Clew Sandbox in Firebase](https://console.firebase.google.com/u/1/project/clew-sandbox/storage/clew-sandbox.appspot.com/files/~2F) and find the folder with your phone's UUID on it. (If you run the app for the first time with your computer connected, your UUID will be printed along with the trial string. Search for it in the logs.) There will be a collection of folders with trial identifiers on it. Whichever trial you want to use, copy that name along with the UUID, as shown in Figure 3.

<img src="https://github.com/occamLab/DepthPrediction/blob/firebase/Pictures/trial_path.png" alt="trial_path" width="550"/>

*Figure 4: The path to the trial used in the example. Extracted from Firebase by highlighting the path once you are inside the directory.*

2. Open Terminal, and copy the following lines, and `cd` to your DepthPrediction directory in your computer. (Make sure you have `git checkout`ed to the `firebase` branch.) Now locate to the `Proto` folder from earlier with the following line.

        cd Depth\ Viewer/FirebaseHelpers/Proto/

    Before running the program, it is important to clear out a meshes folder within the same directory, if there is one. This is where all of the data from Firebase will be written to. You can do this by simply just deleting the entire folder, as the program will create this folder if it does not already exist. To run `mesh_proc.py`, there are three arguments required: a desired name for the resulting mesh PLY file, the trial path (which was copied from step 1), and the frame number with the raycast that you want turned into a heat map and point cloud. The format of these arguments will appear as below.

        python3 mesh_proc.py filename trial_path raycast_frame

    An example of running the file might look like this:

        python3 mesh_proc.py object xoFB0BSavaYuBc6ghQMfWPzSMyv2/494F813F-E7AD-4E4D-89DB-F1C637CE735A 16

    The `mesh_proc.py` script will look under the directory in Firebase specified by your trial path, and it will proceed to download every single file from that trial. It will then filter through the Protobuf files, localize the vertices into the global coordinate system, and write these points down onto one PLY file, which will be called `object.ply` in this case and will be located in the same folder as `mesh_proc.py`. Additionally, since you specified frame 16 as the frame from which you want the raycast data, that data will be extracted from the `framemetadata.json` file and parsed into two PLY files. One will be a heat map called `raycast_heatmap.ply` and the other will be a point cloud called `raycast_pointcloud.ply`. All three of these PLY files will be found in the `mesh_plys` folder.

3. There are many ways to render a PLY file. One of those ways is by using MATLAB. After opening MATLAB, use the command/terminal window to `cd` to the `Proto` folder again. The PLY files will be written into the `mesh_plys` folder so `cd` into there as well. Copy the following lines into the terminal.

        cloud = pcread('object.ply')
        pcshow(cloud)

    Replace `'object.ply'` with the appropriate filename, if applicable. Now you should get a pop up page with your rendered mesh and rendered raycast data!
