# Video Input

Video Input streams frames from a webcam, a video file or a folder of images into a volume in Slicer. Other modules can then use this volume. For example, [Bronchoscopic Depth Map Generation](Bronchoscopic-Depth-Map-Generation) can make a depth map of each frame.

![Video Input playing the porcine sample frames](https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_1.png)

## Tutorial

This tutorial uses a porcine sample recording. See [Sample data](Home#sample-data).

### Stream from a camera

1. Set **Input Type** to **Webcam**.
2. Pick the camera in **Camera**. If it isn't listed, connect it and click **Refresh**.
3. Click **Play**.

Some systems may appear as a camera, but others may require a video capture device to stream to a computer.

https://github.com/user-attachments/assets/885d67a4-162c-49ad-a6ce-2d19c89f0132
<p align="center">· · ·</p>

### Play a video file

1. Set **Input Type** to **Video**.
2. In **Video File**, enter the path to your video
3. Select or create an **Output Volume**. If skipped, a volume will be created when you press Play.
4. Click **Play**. Change **Playback Speed** to play slower or faster than the video's own frame rate. Tick **Loop video** to start over at the end. Click **Pause** to stop. Drag the **Position** slider to step through the images, even while paused.

https://github.com/user-attachments/assets/7df8424a-594d-461f-9498-21c5897c8df1
<p align="center">· · ·</p>

### Play an image sequence

1. In **Input / Output**, set **Input Type** to **Images**.
2. Click **Image Directory** and choose your image folder. 
   - **File Filter** chooses which files in the folder are used. The default includes common image formats.
   - Images are played in file name order (e.g. image2.png would come before image10.png)
3. Select or create an **Output Volume**. If skipped, a volume will be created when you press Play.
4. Click **Play**. The frames appear in the slice view, at the rate set in **Frame Rate**. Tick **Loop image sequence** to start over at the end. Click **Pause** to stop. Drag the **Position** slider to step through the images, even while paused.

https://github.com/user-attachments/assets/3f2151f0-5efa-4310-9a42-aa7ecd920b35
<p align="center">· · ·</p>

### Convert to Grayscale

- Depending on the type of Output Volume selected or created, the image may be in RGB or Grayscale. A Vector Volume for RGB and a Scalar Volume for Grayscale.
- Note: The default model of Bronchoscopic Depth Map Generation requires grayscale images, however an RGB image will be automatically converted to grayscale and can be used as an input.

https://github.com/user-attachments/assets/606625d2-b339-4441-aeb3-5b896852773e
<p align="center">· · ·</p>

### Adjust the image

The **Parameters** section changes the image before it is written to the output volume. These may be necessary if the video from the device or recording contains unwanted borders.

- **Flip horizontally** and **Flip vertically**
- **Crop Horizontal** and **Crop Vertical**
- **Rotation**, **Zoom**, **Horizontal Position** and **Vertical Position**

https://github.com/user-attachments/assets/362bb51e-e321-4c28-ae74-9f08011b903d
