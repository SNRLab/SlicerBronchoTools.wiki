Endoluminal Phantom Builder helps make a physical phantom of a hollow endoluminal structure such as airways starting from a segmentation of a lumen (the open space inside). It works in three steps:

1. **Initial Segmentation**: select the lumen, its centerline and the centerline endpoints.
2. **Wall**: build a wall around the lumen. This is what the finished phantom looks like and it can be 3D printed as-is.
3. **Mold**: build a mold around the wall for casting a flexible phantom (e.g. in silicone rubber). It can be 3D printed with the help of a dissolvable support material.

![The wall (purple) and the mold (orange) of an airway phantom](https://raw.githubusercontent.com/SNRLab/SlicerBronchoTools/main/Images/BronchoToolsScreenshot_3.jpg)

![A finished airway phantom](Images/EPB_FinishedAirwayPhantom.png)

## Tutorial

### Prerequisites

- **A segmentation of the lumen**: can be segmented within 3D Slicer manually or with assistance from an extension such as [Airway Segmentation](https://github.com/Slicer/SlicerAirwaySegmentation) or [Total Segmentator](https://github.com/lassoan/SlicerTotalSegmentator). It should be a single connected segment that extends as far as the phantom should go.
- **A centerline model and its endpoints**: one endpoint at the trachea and one at the end of each branch. These can be generated automatically if the [SlicerVMTK](https://github.com/vmtk/SlicerExtension-VMTK) extension is installed.

<p align="center">· · ·</p>

### 1. Initial Segmentation

1. In **Lumen Segmentation**, select the segmentation, then the lumen segment.
2. Select the centerline:
   - With SlicerVMTK: click **Auto-generate Centerline and Endpoints (Requires SlicerVMTK)**. This fills in **Centerline Model** and **Centerline Endpoints**.
   - Without SlicerVMTK: select a centerline model (not a markups curve) in **Centerline Model**, and a point list of the endpoints in **Centerline Endpoints**.

<img src="https://github.com/user-attachments/assets/5290b61d-6cb5-4e46-92e7-e5557f1754f2" />
<p align="center">· · ·</p>

### 2. Wall

1. Set **Wall Thickness**, the thickness of the phantom's wall.
2. Select or create a **Wall Segmentation**. If skipped, a segmentation named after the lumen segmentation ending in `_wall` is created. The lumen segmentation is not changed.
3. Set how the ends of the airways are opened:
   - Each end is opened by removing a sphere at its endpoint. **Opening Extra Diameter** makes these openings larger.
   - **Cut trachea opening flat** opens the trachea (the end with the widest lumen) with a flat cut across the airway instead. **Trachea Cut Extra Diameter** makes this cut wider.
4. Click **Create Wall**. Only the largest connected piece of the wall is kept. Clicking it again will replace the previously generated wall.
5. Adjust the result:
   - **Surface Smoothing**: higher values are smoother but can make thin parts thinner. Changing it updates the existing wall.
   - **Edit in Segment Editor**: opens the wall in the Segment Editor to fix it by hand, e.g. with Paint or Erase. You may need to assign a source volume to begin editing.
6. Click **Export and Save Model** to save the wall as a model file (an .STL for 3D printing). This step is not necessary to continue.

For a rigid phantom or one using a flexible 3D print material, the wall can be 3D printed as-is and no more steps are required.

<img src="https://github.com/user-attachments/assets/c7894848-3944-428b-b06d-6abaf3b21833" />
<p align="center">· · ·</p>

### 3. Mold

The mold is a shell around the wall. It covers the outside of the wall and lines the inside of the airways, so casting material poured into it takes the shape of the wall. **Due to the complexity and lack of access, 3D printing the mold usually requires a dissolvable support material such as PVA, [RapidRinse](https://ultimaker.com/materials/method-series-rapidrinse/), or [SR-30](https://ultimaker.com/materials/method-series-sr-30/).**

1. Set **Mold Thickness**, the thickness of the mold's shell. It should be thin enough that the mold is easy to remove from the cast.
2. Select or create a **Mold Segmentation**. If skipped, a segmentation ending in `_mold` is created.
3. **Cut trachea opening flat** opens the end of the mold at the trachea, so casting material can be poured in. **Trachea Cut Extra Diameter** makes this cut wider.
4. Click **Create Mold**.
5. Adjust the result:
   - **Surface Smoothing**: should be kept low for a thin mold, as more smoothing can make it fall apart.
   - **Edit in Segment Editor**: opens the mold in the Segment Editor to fix it by hand, e.g. with Paint or Erase. You may need to assign a source volume to begin editing.
6. Click **Export and Save Model** to save the mold as a model file (an .STL for 3D printing).

<img src="https://github.com/user-attachments/assets/a49043fc-bdf5-460b-a1bb-5c8f98855f05" />
<p align="center">· · ·</p>

### 4. Casting

1. After 3D printing the mold, removing any support material is the next step. How to do so will depend on the dissolvable support material used. Holes may be drilled in the shell in order to facilitate removal of the support material and can be sealed again before casting.
2. After pouring in your material of choice and letting it cure, the next step is to remove the outer shell. Take care not to damage the phantom during this process.
3. The final step is to remove the inner core of the mold. This can be done by breaking the pieces and extracting them using pliers. Heating the phantom can be done in order to soften the inner core to facilitate removal. Alternatively, the inner core material can be broken down through a chemical process.



<img height="350" alt="PhantomMold1" src="https://github.com/user-attachments/assets/a6e2a0d0-c692-4602-ba34-a46e36a8171e" />

<img height="350" alt="PhantomMold2" src="https://github.com/user-attachments/assets/34d3bf66-af60-4008-abf8-189ef8f80597" />
