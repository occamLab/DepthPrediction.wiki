This is the wiki page for all work regarding the retraining of Pointnet for detection of planes in LiDAR and FCRN generated point clouds

### Setup
All dependencies are contained within the `requirements.txt` file. To install these dependencies, run `pip install -r requirements.txt`. Since these packages are installed using pip, I recommend using venv rather than conda.

__M1 Macs__
Open3D doesn't have a build for M1 _(of course it doesn't)_, so you have to build it from source. Follow the instructions from the Open3D site, but be sure that you do them from a Rosetta Terminal. To get a Rosetta Terminal, open the Applications folder, right click on Terminal, go to 'Get Info', and enable the option to launch using Rosetta. _I recommend creating a clone of Terminal that only launches in Rosetta, as it's annoying to switch back and forth. Also, I haven't actually gotten Open3D to build on M1_

## Behind the scenes
### Generating Our Data
We are trying to compare pointnet ground truth data to FCRN generated data for this model, so we cannot use the ground truth depth clouds that the SUNRGBD dataset provides in their metadata matrices, as these depth clouds are in a very different coordinate system. Instead, we use the depth_bfx images provided (they are grayscale heatmaps similar to those produced by FCRN) in conjunction with the given segmentation matrix (labels each pixel with the object that pixel is inside of) to generate label files. We do this by first extracting segmentation data from the `seg.mat` file in a dictionary, where the object in the scene is the key and the corresponding value is a list of all the pixels that are inside of that object. We then generate a full-scene point cloud using the depth_bfx ground truth image and generate bounding boxes around groups of pixels that are marked in the segmentation dictionary. With these bounding boxes, we get a centroid point as well as extents in the x, y, and z direction (+x is right, +y is forward, +z is up) and heading vectors that can rotate these bounding boxes into the scene.

### Organization
Because the data that we need is different from that required in the original votenet model, we created a separate pipeline for the extraction of data. The extraction functions are made available in the `gen_data.py` file, but we also created an archive with pre-extracted data and generated ply files. 