## Ongoing Issues

Sometimes, there is a lot to do. Below is a TODO list, issues that are presently prevalent with this repo and any work related to it.

### Training Models

- ~~FCRN rendering: the training set used to train the FCRN CoreML model is made up of photographs that have been rotated. As a result, rendering images that are the correct orientation is difficult.~~
- Whenever we use pools in `gen_data.py` in the pointnet branch, it freezes up the entire computer. Breaking jobs of 10,000 files into smaller jobs of around 250 images seems to be best for maintaining system performance (i'm just too lazy to change the old code -_-)

### Depth Viewer

- ~~After the implementation of [`firebase`](https://github.com/occamLab/DepthPrediction/tree/firebase), the app crashes randomly due to a memory error. Note that this error is not captured in any logs, and it does not seem to crash consistently on the same task.~~ **Update:** app will crash inevitably due to increasing RAM usage and there is no going around that. Maximizing the efficiency of the app is the only solution.

- ~~When meshes are being converted into protobufs, a unique identifier is embedded into each file. However, as the files are getting uploaded, meshes are getting deleted as the phone scans.~~

- ~~The project needs to get cleaned every time new code needs to get pushed to the phone; otherwise, there will be a SIGABRT thrown in `AppDelegate` and the app will crash.~~

- Since the Depth Prediction algorithm is not good at detecting the depth of close objects and perceives them as farther away, `rawFeaturePoints` are shown to be closer to the camera, while the actual objects produced in the point cloud by FCRN are farther away.

- **Important note**: As this is being written, Xcode 13 is in beta right now, as is iOS 15. If you are programming this in the beta version and other people in the occamlab are not using this, please do NOT push the `projectxcworkspace` file into Github. Otherwise, the code will not run on older versions of Xcode.

### Misc

- @mmyeditha keeps screaming for no reason, and @ndhulipala1 says stupid things for no reason. Needs debugging, implementation of a machine learning model that does the opposite of these things required. @mario88mg is a god.

- emojis used to be in code that existed in this repo. Don't even ask. They're gone now but we haven't really recovered from it I think
