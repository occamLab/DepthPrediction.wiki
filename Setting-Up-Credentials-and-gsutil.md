In order to [produce meshes](https://github.com/occamLab/DepthPrediction/wiki/firebase-mesh-rendering#mesh-rendering) or do pretty much anything else in terms of accessing Firebase through Terminal, setting up your Google Credentials locally is very important. Also, `gsutil` is very helpful in terms of accessing data that is logged on Firebase. 

## Setting up Credentials

To set up Credentials, it is important to first get a private key. You have to go into the [Project Settings](https://console.firebase.google.com/u/1/project/clew-sandbox/settings/serviceaccounts/adminsdk) of the Clew Sandbox, if you have been granted access. After clicking `Generate new private key`, Firebase will automatically download a JSON file into your computer which will include the private key. 

Once this JSON file has been installed, go into Terminal. You will need to add your Google Credentials to your `.zshrc` file. To do this, enter `nano .zshrc` (if on a Mac), and when the editing window opens, add the following line.

    export GOOGLE_APPLICATION_CREDENTIALS=~/Downloads/your-clew-sandbox-firebase-adminsdk-file.json

Replace `your-clew-sandbox-firebase-adminsdk-file.json` with the name of your JSON file. Hit `Ctrl-X` to exit the editor, and press `Y` to save changes. Then, check that your credentials have saved.

    echo $GOOGLE_APPLICATION_CREDENTIALS

If all went well, Terminal will print the path to your private key JSON file. Finally, activate these credentials.

    cat .zshrc

## Installing `gsutil` 