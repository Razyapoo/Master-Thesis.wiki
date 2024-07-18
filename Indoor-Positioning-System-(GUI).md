## Overview

This is a main GUI of our system, which facilitates user interaction with various features and functionalities, as follows:

- Aligns (synchronizes) and visualizes video and UWB data
- Allows to use the Pixel-To-Real modeal and Optical method for people localization
- Exports data, e.g., for model training, but not restricted to it
- Loads / Plays / Pauses / Seeks data streams

![IndoorPositioningSystem](https://github.com/Razyapoo/Master-Thesis/blob/main/Archive/Images%20for%20wiki/main_window_gui.png)

The application is built using the Qt 6.6.1 framework.

## Requirements

- **Linux operating system**
  - Tested on Ubuntu 22.04.4 LTS
- **Qt6 Framework v6.6.1**
- **YoloV4** (.weights, .cfg)
- **OpenCV v4.7.0**
- **eXtream Gradient Boost**

## Installation

To install the Main GUI application, follow these steps:

1. **Clone the repository:**
   ```sh
   git clone https://github.com/Razyapoo/Master-Thesis.git
2. **Navigate to the `IndoorPositioningSystem` directory:**
```sh
   cd Master-Thesis/Implementation/IndoorPositioningSystem/
   ```
3. **Install the required dependencies:**
   - **Install XGBoost:**
        - Follow the [Installation Guide](https://xgboost.readthedocs.io/en/stable/install.html)
   - **Install OpenCV:**
        - Follow the [OpenCV installation guide](https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html).
   - **Install Qt6 Framework:**
        - Follow the [Qt6 installation guide](https://www.qt.io/download-qt-installer-oss?hsCtaTracking=99d9dd4f-5681-48d2-b096-470725510d34%7C074ddad0-fdef-4e53-8aa8-5e8a876d6ab4).
   - **Download YoloV4 configuration files:**
    ```sh
    wget https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v4_pre/yolov4-tiny.weights
    wget https://raw.githubusercontent.com/AlexeyAB/darknet/master/cfg/yolov4-tiny.cfg
    ```

4. **Build and run the application:**
```sh
   cd Implementation/IndoorPositioningSystem # enter the main folder of the application
   mkdir build && cd build
   cmake ..
   make
   ```


## Usage

1. **Open the Indoor Positioning System application:**
   - Run the executable `./IndoorPositioningSystem`.

2. **Navigate to the "File" in the top menu:**

    ![Select the folder with video and UWB data](https://github.com/Razyapoo/Master-Thesis/blob/main/Archive/Images%20for%20wiki/options.png)

- This will provide you with four different options:
    - **"Open video and UWB data":** Select the folder with the video and UWB data as a single project / folder. The folder corresponds to the Experiment folder. The sample experiments are located at Data for Indoor Positioning System (GUI)
    - **"Load pixel to real model params":** Select the folder with the parameters for the Pixel-To-Real model.
    - **"Load camera intrinsic params":** Select the folder with the intrinsic parameters for the camera.
    - **"Load human detection model weights":** Select the folder with the weights (both .weights and .cfg together as a single folder) for the human detection model.

2. **After the video and UWB are chosen:**
    - The GUI will require you to enter the anchors' positions
    - These positions can be found in the description fo the corresponding Experiment.




## Usage

1. **Open the Indoor Positioning System application:**
   - Run the executable `./IndoorPositioningSystem`.

2. **Navigate to the "File" in the top menu:**

    ![Select the folder with video and UWB data](https://github.com/Razyapoo/Master-Thesis/blob/main/Archive/Images%20for%20wiki/options.png)

    This will provide you with four different options:
    - **"Open video and UWB data":** Select the folder with the video and UWB data as a single project/folder. The folder corresponds to the Experiment folder. The sample experiments are located at `[Data for Indoor Positioning System (GUI)](https://github.com/Razyapoo/Master-Thesis/tree/main/Data%20for%20Indoor%20Positioning%20System%20(GUI))`.
    - **"Load pixel to real model params":** Select the folder with the parameters for the Pixel-To-Real model.
    - **"Load camera intrinsic params":** Select the folder with the intrinsic parameters for the camera.
    - **"Load human detection model weights":** Select the folder with the weights (both .weights and .cfg together as a single folder) for the human detection model.

3. **After the video and UWB are chosen:**
    - The GUI will require you to enter the anchors' positions.
    - These positions can be found in the description of .
