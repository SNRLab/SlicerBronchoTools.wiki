Bronchoscopic Depth Map Generation uses a deep learning model (3cGAN by default) to estimate a depth map: an image representing how far away each part of an image is from the camera. It is for images from a monoscopic camera/endoscope rather than stereoscopic cameras/endoscopes. It was intended for use with [Video Input](Video-Input). In addition, the depth map can be reconstructed into a point cloud using the camera intrinsics, however the scaling will need to be manually adjusted as no true distance information is received.

![The bronchoscope image (bottom left), its depth map (bottom center) and the point cloud (top)](https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_2.png)

## Tutorial

This tutorial uses a porcine sample recording. See [Sample data](Home#sample-data).

### Prerequisites

This module requires PyTorch:

1. Install the **PyTorch** extension from the Extensions Manager and restart Slicer.
2. Open **Utilities > PyTorch Utils** and install PyTorch. This chooses the version that matches your GPU, if you have one.

The first time you generate a depth map, the module asks to download the model weights. They are saved in Slicer's cache folder.

<p align="center">· · ·</p>

### Generate a depth map of one image

1. Load an image. Either:
   - Add an image into Slicer, or
   - Use the volume from [Video Input](Video-Input)
2. In **Input / Output**:
   - **Input Volume**: select the image. It must be a single 2D image. Color images are automatically converted to grayscale.
   - **Output Volume**: create a volume or leave it empty. If left empty, a volume named `DepthMap` is created.
3. Click **Generate Depth Map**.

The depth map has the same size and position as the input. Brighter areas represent further distance from the camera.

- **Use GPU if available** is ticked by default.
- Without a GPU, the model runs on the CPU, which works but is slower.

https://github.com/user-attachments/assets/a69a9995-3fc3-48c9-ba1f-ad90793ee2c5
<p align="center">· · ·</p>

### Generate depth maps continuously

1. Start playing a video, image sequence or webcam in [Video Input](Video-Input).
2. In **Input / Output**:
   - **Input Volume**: select a volume.
   - **Output Volume**: create a volume or leave it empty. If left empty, a volume named `DepthMap` is created.
3. Click **Run Continuously**. A new depth map is generated each time the input image changes.
4. Click **Stop** to end.

- **Maximum Frame Rate** limits how many depth maps are generated per second. Lowering it reduces the load on the computer.

The depth map has the same size and position as the input. Brighter areas represent further distance from the camera.

- **Use GPU if available** is ticked by default.
- Without a GPU, the model runs on the CPU, which works but is slower.

https://github.com/user-attachments/assets/690cb245-715c-4919-8cf8-aed597125f13
<p align="center">· · ·</p>

### Generate a point cloud

1. Generate a depth map, once or continuously.
2. In **Point Cloud Generation**:
   - Tick **Enable Point Cloud**.
   - **Point Cloud**: create a model or leave it empty. If left empty, a model named `PointCloud` is created.
3. Show the point cloud in a 3D view. It is updated with each depth map, including while running continuously, and whenever a setting changes.

Camera settings:
- **Camera Intrinsics**: the focal lengths and principal point of the camera, in pixels of the depth map. If they are unknown, the defaults with **Principal point at image center** can be used.
- **Camera Transform** (optional): the position and direction of the camera. The point cloud will be placed under this transform.

Point settings:
- **Scale**: the size of the point cloud in millimeters at the farthest depth, across the image (**X**, **Y**) and along the viewing direction (**Z**).
- **Depth Range**: threshold out depths outside of this range. The model's accuracy can decline at close and far distances.
- **Pixel Density**: the percentage of pixels that are rendered as points.
- **Color points from the input image**: colors each point with the color of its pixel in the input image.

https://github.com/user-attachments/assets/bd030e31-69b8-4825-906d-1f9f78c54a6f

## Publication

Banach A, King F, Masaki F, Tsukada H, Hata N. Visually Navigated Bronchoscopy using three cycle-Consistent generative adversarial network for depth estimation. *Medical Image Analysis* 73 (2021) 102164. [doi:10.1016/j.media.2021.102164](https://doi.org/10.1016/j.media.2021.102164)
