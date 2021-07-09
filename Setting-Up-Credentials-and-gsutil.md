In order to [produce meshes](https://github.com/occamLab/DepthPrediction/wiki/firebase-mesh-rendering#mesh-rendering) or do pretty much anything else in terms of accessing Firebase through Terminal, setting up your Google Credentials locally is very important. Also, `gsutil` is very helpful in terms of accessing data that is logged on Firebase. 

## Setting up Credentials

To set up Credentials, it is important to first get a private key. You have to go into the [Project Settings](https://console.firebase.google.com/u/1/project/clew-sandbox/settings/serviceaccounts/adminsdk) of the Clew Sandbox, if you have been granted access. After clicking `Generate new private key`, Firebase will automatically download a JSON file into your computer which will include the private key. 

Once this JSON file has been installed, go into 

## Installing `gsutil` 