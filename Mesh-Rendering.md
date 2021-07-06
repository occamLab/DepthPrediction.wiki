## Mesh Rendering

When using a LiDAR phone, data about objects in a room and the general space can be collected and stored for later analysis. In the `firebase` branch (now merged with `main`), mesh data from a LiDAR phone is captured and stored in the Firebase server as a Protobuf file (usually it is called `meshes.pb`). These Protobuf files can be parsed very quickly and efficiently compared to a CSV or a JSON. There are programs embedded into the app's architecture that can render these Protobuf files that you can run right from your Terminal/Command Window. 

### Getting Started

After opening up Terminal, first make sure you are on the right branch. Currently, these Python files are on `main` and `firebase`. If you are not currently on that branch, issue a `git checkout` command within the folder the repository is in. (For simplicity, let's call the folder `DepthPrediction_Core-ML`)

`$ git checkout main`

*Note: If you have any git merging conflicts and cannot check out of a current branch, try stashing any changes you may have made, or check out [this](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts) to resolve any other issues.*

Locate the `Proto` folder in the following directory. (You can also just copy the line.)

`$ cd Depth\ Viewer/FirebaseHelpers/Proto/`

If you `ls` this directory, you will notice a collection of different files, two of which are called `meshes_proc.py` and `dashapp_proc.py`. These two files are what we use to 1. process the Protobuf file and 2. plot it onto your local browser.

### Rendering Mesh Files

Once your meshes are downloaded in your `Downloads` folder (if you download files to a different folder, go through the steps accordingly), you can start running the code. First, make sure you are still in the `Proto` folder on your Terminal. This is so your Terminal can just call the Python files directly. Next, the mesh files need to be processed. 

`$ python3 mesh_proc.py foldername /Users/yournamehere/Downloads/meshes.pb` filename

The Python script accepts three arguments: a name for the folder you want to put it in (which will be created under the directory `3d_files`), the location of the mesh file in your computer, and a name for the mesh CSV. If you just want to render one mesh, the filename does not matter. However, if you want to render multiple mesh files on top of each other, make sure the `foldername` is the same for both files and the `filename` is different. 

Finally, plotting the mesh is as simple as the following command.

`$ python3 dashapp_proc.py`

This file reads the CSV files inside all directories in `3d_files` and creates a local host link where these plots can be viewed. Your output may look something like this:

    Dash is running on http://100.0.0.1:8000/
    
     * Serving Flask app 'dashapp_proc' (lazy loading)
     * Environment: production
       WARNING: This is a development server. Do not use it in a production deployment.
       Use a production WSGI server instead.
     * Debug mode: on

The link above (in this case `http://100.0.0.1:8000/`) is where your development server is. Copy this link into your local browser. On the screen should be a dropdown menu with the names of all the folders, where your meshes are saved. Clicking on a folder will plot all the CSVs within that folder at once. **Note:** If there are multiple CSVs, they will plot on top of each other.

**Note:** The example link above is an example IP address and port, and it is not real. Please be careful about posting a real link like this from your computer online.