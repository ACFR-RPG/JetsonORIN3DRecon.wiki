
## 1. Setting up the local ZED real-time demo repository

The ZED demo `zed_demo.py` is based on the ARkit demo example provided in the NeuralRecon repository, with the added functionality of data collection using a connected ZED camera.

As this project depends on the NeuralRecon pipeline, you first need to make a local copy of the [NeuralRecon](https://github.com/zju3dv/NeuralRecon) repo. Copy the contents of the `NeuralRecon` folder in this repo over the NeuralRecon repository (No files should be overwritten). 

+ **N_WORKERS variable must be 0, or else it will hang.**

+ **PATH variable is not used in the real-time demo, as all fragments are kept in-memory.**


## 2. Running the ZED real-time demo

From your local NeuralRecon repository, with the new files copied over,
```
python zed_demo.py --cfg ./config/zed_demo.yaml
```