
## 1. Setting up the local ZED real-time demo repository

The ZED demo `zed_demo.py` is based on the ARkit demo example provided in the NeuralRecon repository, with the added functionality of data collection using a connected ZED 2 camera.

As this project depends on the NeuralRecon pipeline, you first need to make a local copy of the [NeuralRecon](https://github.com/zju3dv/NeuralRecon) repo. Copy the contents of the `NeuralRecon` folder in this repo, which includes the real-time demo script and a preconfigured config file, over the NeuralRecon repository (No files should be overwritten). 

+ **`VIS_INCREMENTAL` controls the visualization of the reconstruction. It can be disabled for performance gain.**

+ **`N_WORKERS` must be 0, or else it will hang.**

+ **`PATH` is not used in the real-time demo, as all fragments are kept in-memory.**


## 2. Running the ZED real-time demo

Make sure that the hardware is set up. The demo was originally tested running onboard a 32 GB Jetson AGX Orin with a connected ZED 2 AI stereo camera. 

From your local NeuralRecon repository, with the new files copied over, you can run the demo in a `neucon` environment terminal with
```
python3 zed_demo.py --cfg ./config/zed_demo.yaml
```
As soon as script runs, begin scanning your surroundings with the camera to begin fragment collection. Fragments are formed from frames with sufficient relative angular / translational displacement, so try to move around. Repeat this process for as long as you wish to collect data.

+ **If no fragments are collected before model initiates, the script may crash.**

If `VIS_INCREMENTAL` is enabled, a live window will show the reconstructed scene mesh on each fragment. Otherwise, saved meshes can be found in the repository folder `/results`


