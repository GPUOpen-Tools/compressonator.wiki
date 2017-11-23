## 3D model glTF texture compression

**Preview version**

**Known issues and limitations**
  * glTF viewer requires DX12 feature level 12, support only Win10 RS2 or later, also Window SDK 10.0.15063.0 is recommended for VS2015.sln build.
  * Some glTF view might appear zoom in or out. Please use the mouse wheel to zoom in/out for better view.
  * 32 bit application: Out of memory runtime exceptions for viewing models with large textures or running multiple views, Please use 64 Bit version to avoid this issue. 

Compressonator GUI application in V2.7 release supports glTF V2.0 file formats for viewing and processing. (Note: The CLI application does not support processing these files and will be updated in future revisions) 
This features requires:
**DX12 compatable hardware and drivers** and **Win10 RS2 or later**.

You can check if your system fulfills this requirement by running DirectX Diagnostic Tool (or dxdiag.exe) and refer to Win10 OS build 15063.xxx or later / Win 10 Version 1703 or later. Future releases will add support for Vulkan and OpenGL. 

You can check by running windows dxdiag.exe on your system and check that it matches what is highlighted below.

[[assets/dxdiag.png]]

To use this feature use the following steps:

**Step 1**: simply open a model with .gltf extension or drag and drop the file from a file explorer to the GUI Projects Tree view panel as shown below. The following steps is using the sample glTF file (SciFiHelmet.gltf) downloaded from https://github.com/KhronosGroup/glTF-Sample-Models/tree/master/2.0/SciFiHelmet

[[assets/gltfs1.png]]

Now that we have a .gltf source we can now add any number of new .gltf files to use for processing. 

**Step 2**: Clicking on (>) shows additional setting 

[[assets/gltfs2.jpg]]

Double click on "Add gtTF destination settings" to allow copying the original file to a new file for further processing. A Destination Setting window will pop up as shown as below, this set up is used to preserve the original file settings and allow users to change only copies of it:

[[assets/gltfs2a.png]]

On this new settings dialog, you can change the default destination file name and folder then save 
 
**Step 3**: The project tree will now display the copied gltf file. This copy still makes reference to the original sources images, cloud point data, meshes etc...

[[assets/gltfs3.png]]

To view the 3D model simply click on the item or its icon, the 3D model view will show up in the viewer panel as shown below: 

[[assets/gltfs3a.png]]

Note that the properties view has also been updated as shown above.
The 3D model view can be rotated and tilted by left mouse click and move on the view. To scale, use the mouse wheel in or out.
Note: By design all 3D views from any source are synced with mouse moves and scale.  To reset the views back to origin, click on the right mouse button.

**Step 4**: Now that we have a copy of the original we are ready to change the source assets to use compression. 
Clicking on (>) of the newly added glTF file to show additional setting. Double click on "Add Destination Settings.."  To show the Destination Settings Dialog as shown below:

[[assets/gltfs4.png]]

The Source drop down list will show all of the files that are available for compression in the selected model.

[[assets/gltfs4a.png]]

Select the source file, then set its destination and compression settings.
Select save to mark the content of the gltf file "SciFiHelmet_1.gltf" to reference the new destination file. 

[[assets/gltfs4b.png]]

(Note since we have not yet processed the new compression settings the contents of the copy has not been updated. It will only update when the settings have been processed without any errors.)

**Step 5**: You can repeat “Step 4” process of "Add Destination Settings for all or any number of the remaining texture files that are not previously selected. Note that the Source drop down list in the Destination Setting dialog will get smaller each time a file is selected for processing as we only allow one format to be selected for each texture within the glTF file. If you would like to try out different format on the specific texture, please repeat Step 2 to 4.

**Step 6**: Right click on the tree item to process the new settings

[[assets/gltfs6.png]]

or select the process all icon [[assets/processall.png]] on the tool bar.

**Step 7**: Once the process is complete and successful a new green icon will be displayed. At this point the SciFiHelmet_1.gltf file reference to the new destination file SciFiHelmet_BaseColor_PNG_BC7_1.dds file will be updated.

[[assets/gltfs7.png]]

## glTF 3D model diff

To view a 3D model diff, select the model copy "SciFiHelmet_1.gltf" and right mouse click on it. A new menu will display showing "View 3DModel Diff"

[[assets/diff3dmodel1.png]]

Once selected and after a few seconds of processing time. You will see the 3D Model image diff rendering of the original 3D model "SciFiHelmet.gltf" and it’s Compressed Version "SciFiHelmet_1.gltf" alongside an animated render of both on the same view panel. 

[[assets/diff3dmodel2.png]]

