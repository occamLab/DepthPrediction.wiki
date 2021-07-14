In order to [produce meshes](https://github.com/occamLab/DepthPrediction/wiki/firebase-mesh-rendering#mesh-rendering) or do pretty much anything else in terms of accessing Firebase through Terminal, setting up your Google Credentials locally is very important. Also, `gsutil` is very helpful in terms of accessing data that is logged on Firebase. 

<img src="https://images.g2crowd.com/uploads/product/image/social_landscape/social_landscape_0c51d2c2e5f85fe45126eb818f748267/google-cloud-sdk.png" alt="google_cloud_sdk_logo" width="450"/>

*Figure 1: Google Cloud SDK Logo*

## Setting up Credentials

To set up Credentials, it is important to first get a private key. You have to go into the [Project Settings](https://console.firebase.google.com/u/1/project/clew-sandbox/settings/serviceaccounts/adminsdk) of the Clew Sandbox, if you have been granted access. After clicking `Generate new private key`, Firebase will automatically download a JSON file into your computer which will include the private key. 

Once this JSON file has been installed, go into Terminal. You will need to add your Google Credentials to your `.zshrc` file. To do this, enter `nano .zshrc` (if on a Mac), and when the editing window opens, add the following line.

    export GOOGLE_APPLICATION_CREDENTIALS=~/Downloads/your-clew-sandbox-firebase-adminsdk-file.json

Replace `your-clew-sandbox-firebase-adminsdk-file.json` with the name of your JSON file. Hit `Ctrl-X` to exit the editor, and press `Y` to save changes. Then, check that your credentials have saved.

    echo $GOOGLE_APPLICATION_CREDENTIALS

If all went well, Terminal will print the path to your private key JSON file. Finally, activate these credentials.

    cat .zshrc

## Installing `gsutil` 

**Note**: This installation is for MacOS only, since the OCCaM Lab computers are all Macs. 

[`gsutil`](https://cloud.google.com/storage/docs/gsutil) is a Python tool that allows a user to access Cloud Storage from the Command Line, assuming they were granted permissions and credentials (see above). Currently, it is used in `mesh_proc.py` in the [`firebase mesh generation`](https://github.com/occamLab/DepthPrediction/wiki/firebase-mesh-rendering) branch to access the mesh files; however, it can also be used to remotely manage objects and buckets in the Cloud. 
There is a thorough tutorial on how to install `gsutil` [here](https://cloud.google.com/storage/docs/gsutil_install). Additionally, this tutorial will also offer some workarounds for issues we have encountered during the installation process.

1. It is crucial that you use Python 3 or later for `gsutil` to work. This is also highlighted in the main tutorial. Check what version of Python you have by running:

        python -V

    If you need to install a later version of Python, [click here](https://www.python.org/downloads/).

2. [The tutorial](https://cloud.google.com/storage/docs/gsutil_install) has links to install `.tar.gz` files which contain the package. When you click to download the file of your choice (I am using a 2020 M1 Macbook Pro so I went with the `arm-64` version), your Mac should unwrap it once you click on it in your Downloads folder. There will be a new folder called `google-cloud-sdk` in your Downloads folder.

3. In your Terminal, `cd` to your Downloads folder (or whereever you downloaded the `google-cloud-sdk` file) and execute the following command.

        ./google-cloud-sdk/install.sh
    
    This command reaches inside the newly downloaded folder and executes a shell file that installs the Google Cloud SDK onto your computer. It will prompt you three times. The first time, it will prompt you for if Google can access your computer to improve its software. That's your choice. If it prompts you a second time asking if it can modify the ZSH on your machine, say yes. The third time, just press enter. 
    
4. Go back to your home directory and check your ZSH file. Do this by executing `nano .zshrc` in your command line. If there are a series of new lines that look like they were entered in by Google Cloud SDK, just exit out and skip to the next step. Otherwise, enter this line into the ZSH file:

        export PATH=$PATH:~/Downloads/google-cloud-sdk/bin
    
    Replace the `Downloads` folder with the folder your `google-cloud-sdk` folder is located in as needed. Exit the ZSH file.

5. Run the ZSH file by executing `source ~/.zshrc` in your Terminal. To make sure that `gsutil` has been successfully installed on your device, type `gsutil help`. If everything worked out as it should, the help menu will load up in Terminal.

6. In the Downloads folder, initialize the Google Cloud SDK by running 

        ./google-cloud-sdk/bin/gcloud init

    When it prompts you to sign in, use the account that is linked to whichever account of yours can access the Clew Sandbox.
