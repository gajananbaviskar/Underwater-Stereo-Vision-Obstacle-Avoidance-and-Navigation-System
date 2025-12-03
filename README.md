# 🌊 Underwater-Stereo-Vision-Obstacle-Avoidance-and-Navigation-System

![Status](https://img.shields.io/badge/Status-Complete-success)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![Domain](https://img.shields.io/badge/Domain-Underwater%20Robotics-orange)

> **A computer vision system for Autonomous Underwater Vehicles (AUVs) that utilizes stereo image processing and pyramid-based disparity mapping to navigate complex underwater environments.**

---

## 📖 Table of Contents
- [Overview](#-overview)
- [Key Features](#-key-features)
- [Methodology](#%EF%B8%8F-methodology)
- [Project Structure](#-project-structure)
- [Installation & Usage](#-installation--usage)
- [Algorithm Details](#-algorithm-details)
- [Results](#-results)
- [Future Scope](#-future-scope)

---

## 🔍 Overview

Underwater navigation poses unique challenges due to low visibility, light refraction, and lack of distinct surface textures. This project implements a **Stereo Vision System** that simulates binocular human vision to estimate depth and detect obstacles in real-time.

Using the **FLSea Stereo Dataset** (Mediterranean Sea), this system processes left and right camera feeds to generate 3D depth maps. It autonomously determines the safest path through canyon-like terrain, issuing navigation commands (Stop, Turn Left/Right, Forward) based on the proximity of obstacles.

---

## 🌟 Key Features

* **Robust Preprocessing:** Handles turbid water conditions using Histogram Equalization and High-Boost Filtering to enhance edges and contrast.
* **Pyramid Stereo Matching:** Implements a multi-scale **Gaussian Pyramid** approach. This calculates disparity at coarse levels first and refines it at higher resolutions, significantly improving accuracy on smooth, texture-less underwater surfaces.
* **Depth Estimation:** Converts disparity maps into real-world distance metrics ($Z$) using camera focal length and baseline calibration.
* **Obstacle Avoidance Logic:** Segments the vision field into **Left, Center, and Right** zones to make intelligent navigation decisions.
* **Visual Feedback:** Generates an output video with overlayed navigation commands and distance warnings.

---

## ⚙️ Methodology

The pipeline consists of four main stages:

1.  **Image Enhancement:** Raw underwater images are processed to correct color absorption and sharpen features.
2.  **Disparity Calculation:**
    * Images are downsampled into pyramids (4 levels).
    * Stereo matching is performed at the smallest scale.
    * Results are upsampled and refined iteratively to the original resolution.
3.  **Post-Processing:** A **Median Filter** removes salt-and-pepper noise, and a threshold is applied to isolate immediate threats.
4.  **Navigation Decision:** The system calculates the average depth in three vertical strips. If the center path is blocked, it checks the sides for a viable path.

### Mathematical Model
The depth $Z$ is calculated as:
$$Z = \frac{f \cdot B}{d}$$
* $f$: Focal length
* $B$: Baseline (distance between cameras)
* $d$: Disparity value

---

## 📂 Project Structure

```bash
├── CV_CP Paper_G4_Final.pdf     # Research paper detailing the theoretical framework
├── Image_Preprocessing.ipynb    # Code: Histogram Equalization & basic enhancement
├── ImgPreproces.ipynb           # Code: Advanced High-Boost filtering logic
├── disparity.ipynb              # Core Code: Image Pyramids, StereoBM, & Object Detection
├── navigation.ipynb             # Code: Logic for path planning and Video generation
├── navigation_output.avi        # Result: Final video demonstration
└── README.md                    # Project Documentation
```

## 💻 Installation & Usage
### Prerequisites
- Python 3.7+
- OpenCV (opencv-python)
- NumPy
- Matplotlib
- Scikit-image

### Setup
#### 1. Clone the repository:

```bash
git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
```
#### 2. Install dependencies:

```bash
pip install numpy opencv-python matplotlib scikit-image
```
### Execution Order
1. Preprocessing: Run ImgPreproces.ipynb to clean the raw dataset images.
2. Disparity Map: Run disparity.ipynb. Note: Update the left_folder_path and right_folder_path variables to point to your dataset.
3. Navigation: Run navigation.ipynb. This script reads the processed maps and generates navigation_output.avi.

## 🧠 Algorithm Details

### Why Image Pyramids?
Standard Block Matching (StereoBM) often fails underwater because sandy bottoms look uniform (low texture). By using **Image Pyramids**, we match large structures at low resolution first. This "coarse" disparity map guides the matching process at higher resolutions, preventing the algorithm from getting lost in the noise.

### Navigation Logic
The decision tree for the AUV is:

* **STOP:** If obstacles are critically close in all zones (< Threshold).
* **TURN LEFT:** If Center and Right are blocked, but Left is clear.
* **TURN RIGHT:** If Center and Left are blocked, but Right is clear.
* **FORWARD:** If Center is clear.

---

## 📊 Results

The system was tested on the Canyon dataset sequences.

* **Accuracy:** Successfully detected canyon walls and large rocks.
* **Performance:** The Pyramid approach reduced noise by **~40%** compared to standard StereoBM.
* **Output:** The final video (`navigation_output.avi`) demonstrates the robot successfully navigating the canyon without collision.

![Output Visualization](path/to/your_screenshot.png)
*(Note: Replace the path above with a screenshot of your disparity map or output video frame)*

---

## 🚀 Future Scope

* **Deep Learning:** Implementing PSMNet or other CNN-based stereo matchers for denser depth maps.
* **Sensor Fusion:** Integrating IMU and Sonar data to navigate in zero-visibility (muddy) water.
* **SLAM:** Extending the system to perform Simultaneous Localization and Mapping to build a 3D model of the terrain.
