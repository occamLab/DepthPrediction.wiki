## firebase

A variation of NewFastDepth with a pipeline to a [Google Firebase](https://firebase.google.com) server. [This branch](https://github.com/occamLab/DepthPrediction/tree/firebase/Depth%20Viewer) uploads data to Firebase that can be later read and analyzed, such as images, detected planes, camera intrinsics, the transform matrix, and the phone's pose, as well as any additional information that can potentially be added. The system is also useful for collecting depth maps from a LiDAR phone. This app currently uploads this data to the Clew Sandbox server. This branch was [merged](https://github.com/occamLab/DepthPrediction/pull/4) with the [main](https://github.com/occamLab/DepthPrediction/tree/main) branch on June 30, 2021.

Click [here](https://console.firebase.google.com/u/1/project/clew-sandbox/storage/clew-sandbox.appspot.com/files/~2FPvak87CpnfXCxHwyyXP8t9P7auY2) for an example of some of the data being uploaded to Firebase. The folders are different trials, and inside of the folders are more folders with frame numbers. The data stored for each frame will include an image captured by the camera, a depth map (if the phone collecting this data has a LiDAR camera, which this does not), and a *metadata.json* file that includes data such as the detected planes, the camera intrinsics, and other specs. 

<img src="https://firebase.google.com/downloads/brand-guidelines/PNG/logo-standard.png" alt="firebase_logo" width="450"/>

***

### Function

With the initialization of a class we made called `TrialManager`, which manages stages of data collection, the app collects data from every tenth `ARFrame`. In the `session(_:didUpdate:)` function, a block of code was added that initializes an `ARFrameDataLog`, which includes a JPEG image of the camera's input, a JPEG image of the heat map, a JPEG image of a depth map (if device has LiDAR), the camera intrinsics, the detected planes, the device's pose, and true North, if that is defined. This is initialized using an extension of `ARFrame` called `toLogFrame(type:trueNorthTransform:)` (our code sets `trueNorthTransform` to **`nil`**). Afterwards, this frame data log is compiled as metadata and converted into a JSON (with the exception of the JPEG files). When the button "Upload Data" is pressed, one trial ends and another begins. When the trial is ended, the `metadata.json`, `frame.jpg`, `heatmap.jpg`, `depthmap.jpg` (removed/commented out) and `meshes.pb` are pushed into Firebase under a folder that represents the trial's name. Outside of these folders labeled after the frame they were captured on, there are two more JSON files with data that was logged throughout the whole process under `log.json` and `poses.json`. All these trial folders are saved in Firebase under the directory of the user's UID, which is a unique ID that every user gets when they install Depth Viewer. (The link above to the Firebase server brings you to data from `ndhulipala1`'s phone, an iPhone SE 2nd gen. (no LiDAR))

***

### Structure
*This structure section refers to parts of the app that collect and upload data. For more on the app's general architecture, see [NewFastDepth (structure)](https://github.com/occamLab/DepthPrediction/wiki/NewFastDepth#structure).*

There are a few key files that have been added to the Depth Prediction app's architecture to collect and upload data to Google Firebase. Two of these files are [`TrialManager.swift`](https://github.com/occamLab/DepthPrediction/blob/firebase/Depth%20Viewer/TrialManager.swift) and [`ARExtensions.swift`](https://github.com/occamLab/DepthPrediction/blob/firebase/Depth%20Viewer/ARExtensions.swift). There are multiple other files in the [`FirebaseHelpers`](https://github.com/occamLab/DepthPrediction/tree/firebase/Depth%20Viewer/FirebaseHelpers) folder that are called on by these two files. 

#### TrialManager.swift

A file that manages data collection and uploading that data to Firebase. While there are many files that are responsible for some of these individual tasks (e.g. `FirebaseHelpers/UploadManager.swift` holds the function that uploads data of any type to Firebase), `TrialManager.swift` calls functions from these files. The file begins with a structure called `ARFrameDataLog`, which is defined as holding data such as the timestamp, the JPEG data of both the camera input, the heat map, and a depth map (if the phone has LiDAR), the detected planes, the pose of the phone, the intrinsics, true North, and any collected meshes, given a frame. This struct has two functions, one which writes a majority of said data into a JSON file (`metaDataAsJSON()`) and another that writes the meshes into a protobuf format (`meshesToProtobuf`). 

Following the struct, there is the class `TrialManager`, which manages trials, or spans of time where data is collected and stored. Within the class is mostly functions designed to log data, such as `logString`, which logs any data in the form of a `String`. This logged data is uploaded as JSON files within the trial directory in Firebase but not within the individual folders of frames themselves. One other important function is `uploadAFrame(baseTrialPath:frameSequenceNumber:frame:)`, which uploads `metadata.json`, `frame.jpg`, `heatmap.jpg`, `depthmap.jpg` (currently commented out), and `meshes.pb` into a directory named after the frame numbers. Finally, there are three functions that manage the state of a trial. The function `finalizeTrial()` ends a trial, as well as uploading different logged data, such as general messages and dictionaries, poses, and configurations (needs clarification). The function `startTrial()` creates a new trial under the user's UID. Finally, the function `resetInternalState()` resets all the state variables to 0, empty, or `nil`, depending on the type of variable. 

#### ARExtensions.swift

A file which consists of extensions to three main ARKit classes that are used frequently in Depth Viewer: `ARPlaneAnchor`, `ARCamera`, and `ARFrame`. These extensions include various functions that display properties of the three classes. There are a few important functions that are used in `TrialManager.swift` that are especially important. For example, under `ARFrame`, the function `toLogFrame(type:trueNorthTransform:logMeshes:)` is used to create the `ARFrameDataLog` necessary to add and upload frames to Firebase. This function is called in `ARViewProvider.swift` to initialize a data log on line 101 (as of July 2, 2021, shown below). 

    ...
    // Capture every tenth frame and prep it for uploading to firebase
    if self.frameCount % self.frameCaptureRate == 0 {
        // Instantiate ARFrameDataLog type from current frame
        let dataLog = frame.toLogFrame(type: "data", trueNorthTransform: nil, logMeshes: true)
        // Upload this frame
        if let dataLog = dataLog {
            TrialManager.shared.addFrame(frame: dataLog)
            print("Trial")
        }
    }
    ...

Another important function is `getMeshArrays()`, which extracts the meshes created within an `ARFrame`. These meshes are uploaded onto Firebase before getting pulled, converted to a CSV file, and mapped.

#### Modifications to AppDelegate.swift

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
