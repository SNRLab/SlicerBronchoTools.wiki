# <img src="https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsLogo.png" alt="" width="56" align="absmiddle"> BronchoTools

BronchoTools is a [3D Slicer](https://www.slicer.org) extension with tools originally intended for image-guided bronchoscopy.

## Modules

| Module | Description | Screenshot |
|---|---|---|
| **[Video Input](Video-Input)** | Streams frames from a webcam, video file or image sequence into a volume. | <a href="https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_1.png"><img src="https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_1.png" alt="Video Input" width="320"></a> |
| **[Bronchoscopic Depth Map Generation](Bronchoscopic-Depth-Map-Generation)** | Estimates a depth map from a bronchoscope image, once or continuously on a live image, and can optionally render it as a 3D point cloud. | <a href="https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_2.png"><img src="https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_2.png" alt="Bronchoscopic Depth Map Generation" width="320"></a> |
| **[Endoluminal Phantom Builder](Endoluminal-Phantom-Builder)** | Turns a segmentation of the airways into a wall that can be 3D printed as a rigid phantom or as a mold for casting a phantom out of another material such as flexible silicone rubber. | <a href="https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_3.jpg"><img src="https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_3.jpg" alt="Endoluminal Phantom Builder" width="320"></a> |

## Optional extensions

- **PyTorch**, needed by Bronchoscopic Depth Map Generation. The module explains how to install it the first time you use it.
- **SlicerVMTK**, used by Endoluminal Phantom Builder to generate the centerline automatically.

Video Input installs the Python packages it needs (OpenCV) the first time they are used.

## Sample data

A short porcine bronchoscopy recording is included in the repository, in [BronchoscopicDepthMapGeneration/Resources/SampleData](https://github.com/SNRLab/SlicerBronchoTools/tree/main/BronchoscopicDepthMapGeneration/Resources/SampleData):

- `porcine.mkv`: the video
- `porcine_frames/`: its 90 frames as JPEG images

## Publications

### Depth estimation model

- **[Visually Navigated Bronchoscopy using three cycle-Consistent generative adversarial network for depth estimation](https://doi.org/10.1016/j.media.2021.102164)**<br>
  Banach A, King F, Masaki F, Tsukada H, Hata N<br>
  *Medical Image Analysis* 73 (2021) 102164

### Related work

The tools in BronchoTools build on some of the tools developed for the following works:

- **[Clinical feasibility study of generative depth estimation to diagnose airway stenosis using 3D Slicer](https://doi.org/10.1007/s11548-026-03721-0)**<br>
  Banach A, Naito M, King F, Masaki F, Tsukada H, Hata N<br>
  *International Journal of Computer Assisted Radiology and Surgery* (2026)
- **[Conditional Autonomy in Robot-Assisted Transbronchial Interventions](https://doi.org/10.1109/TBME.2025.3565915)**<br>
  Banach A, Masaki F, Athanasiou L, King F, Kharroubi H, Tfayli B, Tsukada H, Colson Y, Hata N<br>
  *IEEE Transactions on Biomedical Engineering* 72(11) (2025) 3256–3267
- **[Self-supervised direct pose estimation for vision-based tracking in navigated bronchoscopy](https://doi.org/10.1016/j.compbiomed.2025.110958)**<br>
  Kalia M, King F, Masaki F, Hata N<br>
  *Computers in Biology and Medicine* 197 (2025) 110958

Bronchoscopic Depth Map Generation is based on [Slicer-DepthMapTracking](https://github.com/SNRLab/Slicer-DepthMapTracking) and [Visually_Navigated_Bronchoscopy](https://github.com/SNRLab/Visually_Navigated_Bronchoscopy).

## Contact and issues

Report problems or ask questions on the [issue tracker](https://github.com/SNRLab/SlicerBronchoTools/issues).

## License

BronchoTools is distributed under the [BSD 3-Clause license](https://github.com/SNRLab/SlicerBronchoTools/blob/main/LICENSE.txt). The model weights are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Developed by [Franklin King](https://github.com/franklinwk) at the Surgical Navigation and Robotics Laboratory (SNR), Brigham and Women's Hospital.
