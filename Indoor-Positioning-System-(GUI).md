## Overview

This is a main GUI of our system, which facilitates user interaction with various features and functionalities, as follows:

- Aligns (synchronizes) and visualizes video and UWB data
- Allows to use the Pixel-To-Real modeal and Optical method for people localization
- Exports data, e.g., for model training, but not restricted to it
- Loads / Plays / Pauses / Seeks data streams

![IndoorPositioningSystem](https://github.com/Razyapoo/Master-Thesis/blob/main/Archive/Documentation/Images%20for%20wiki/main_window_gui.png)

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

    ![Select the folder with video and UWB data](https://github.com/Razyapoo/Master-Thesis/blob/main/Archive/Documentation/Images%20for%20wiki/options.png)

- This will provide you with four different options:
    - **"Open video and UWB data":** Select the folder with the video and UWB data as a single project / folder, which corresponds to the Experiment folder. The sample experiments are located at [Data for Indoor Positioning System (GUI)](https://github.com/Razyapoo/Master-Thesis/tree/main/Data%20for%20Indoor%20Positioning%20System%20(GUI)).
    - **"Load pixel to real model params":** Select the folder with the parameters for the Pixel-To-Real model.
    - **"Load camera intrinsic params":** Select the folder with the intrinsic parameters for the camera.
    - **"Load human detection model weights":** Select the folder with the weights (both .weights and .cfg together as a single folder) for the human detection model.

3. **Enter the anchors' positions:**
    
    ![Input for anchors' positions](https://github.com/Razyapoo/Master-Thesis/blob/main/Archive/Documentation/Images%20for%20wiki/anchors_input.png)

    - The GUI will require you to enter the anchors' positions
    - These positions can be found in the description in [Data for Indoor Positioning System (GUI)](https://github.com/Razyapoo/Master-Thesis/tree/main/Data%20for%20Indoor%20Positioning%20System%20(GUI)).
    - The GUI requires to set the **origin** anchor, which represents the origin of the UWB coordinate system. This allows to extend the UWB coordinate system to match the actual size of the environmental area.
    - It is possible to add as many anchors as you wish. 
    - It is **allowed to overwrite** an already existing anchor by writing its ID again with new coordinates.
    - Once all positions of anchors are entered, it is possible to close the input window by pressing "**Finish adding**". After this the GUI will start playing the data stream.

4. **Main view of the GUI:**

    ![Main view](https://github.com/Razyapoo/Master-Thesis/blob/main/Archive/Documentation/Images%20for%20wiki/main_view.png)

    - **Area 1**: represents the stream of video data, consisting of Frame ID and its timestamp
    - **Area 2**: represents the UWB data stream. Both Video and UWB streams are synchronized using the closest timestamps.
    - **Area 3**: dedicated to the UWB data. It allows for correcting the data by analyzing them and showing the estimated UWB coordinates.
    - **Area 4**: intended to run Pixel-to-Real and Optical methods and show their results.
    - **Area 5**: responsible for exporting the data. Note that this export process is very time-consuming. There is another option to export the data, which can be performed in the Data Analysis window.

5. **Data Analysis:**

    ![Main view](https://github.com/Razyapoo/Master-Thesis/blob/main/Archive/Documentation/Images%20for%20wiki/data_analysis.png)

    - Allows to correct the descripancies in UWB distance measurements
    - First, the time rage should be set
    - Then, the pair of interest (tag and anchor) should be selected
    - **IMPORTANT:** this analysis is intended only for tags, and only in pair with one anchor
    - This allows for more detailed examination of measurements

    The main process of analysis:
        
    1. Set the time range of interest 
    2. Select a tag and an anchor pair 
    3. Split the dataset by window (rolling deviation)
    4. Set a threshold to identify standing periods
    5. Assign each period with corresponding ground truth distance
    6. Calculate the polynomial regression to correct distance measurements for the entire range of tag-anchor pair
    7. Export data for the selected tag-anchor pair
    8. By selecting representatives of standing periods, it helps to reduce data export time and collect more distinc coordinates for machine learning training.

6. Description of other functionalities will be added soon.