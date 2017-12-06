
Welcome to the Compressonator wiki. You can find additional information in the sidebar on the right.


## Quick navigation

| Overview            | Guides             | Releases         | Documentation              |
|---------------------|---------------------------------|--------------------|--------------------------------------|
|  |   |   |   |
|[About compressonator](https://github.com/GPUOpen-Tools/Compressonator/wiki/About-Compressonator)|[Getting Startd](https://github.com/GPUOpen-Tools/Compressonator/wiki/Getting-Started)|[Download](https://github.com/GPUOpen-Tools/Compressonator/wiki/Download)|[Technical Documentation](https://github.com/GPUOpen-Tools/Compressonator/wiki/Technical-Documentation)|

## Compressonator under Development

* Improvements to existing Compression Codecs
  * Fix for R & B channel swizzling

* Model Mesh Optimization
  * 3D triangle mesh optimization that improves on existing mesh preprocessing techniques
    * Vertex cache optimization
    * Overdraw optimization
    * Vertex prefetch cache optimization
  
* 3D Model viewer features and modifications
  * Fix for Aspect Ratio when scaling views
  * Selectable 3D Model views with DX12, Vulkan and OpenGL
  * Multi GPU Node usage stats
  * Real time GPU profiler chart with Total GPU Time stats
  * Animation (on/off)
  * Glow
  * Spot lighting 
  * Shadow maps
  * Selection of tone mapper ("Timothy", "DX11DSK", "Reinhard", "Uncharted2Tonemap")
  * Exposure setting (0.0 to 1.0)
  * iblFactor (0.0 to 2.0)
  * Show Bounding Boxes
  * Show Sky dome
  * Wire mesh views
 
* 3D Model Image Diff viewer 
  * Selectable animation rates 
  * Manual mode to flip views
  * Option to enable or disable Textures rendering


## Compressonator V2.7 Features

* **Linux support on SDK and Command line tools**
* **Preview of 3D Model viewer and asset compression**
  * Compare compressed models with original
  * View 3D Models with DX12 using glTF file format
  * Compress model images
  * [[3D Model Compression|3D Model Compression]]

## Compressonator V2.6 features
* **Improved Image Diff**
  * Adding ability to compare any two image files either from project tree or external files
  * [[Image Diff Analysis|Image Diff Analysis]]

* **ASTC codec update**
  * various improvements in code

* **Adaptive Channel Formatting**
  * Compress or Transcode LDR/HDR images into any 8 bit per channel compression codecs or images
  * Compress or Transcode 8 bit per channel images to LDR/HDR images
  * Options are provided to adjust the conversions as needed from channel defaults, such as Exposure, Knee, Defog, etc..
  * [[Adaptive Channel Formatting|Adaptive Channel Formatting]]

## Compressonator V2.5 features
**BC6H Improvements**

* **Added HDR Support** 
  * Added support for Channel Data formats Float32 (Float 128 bpp) and Float16 (Half 64 bpp)

* **Added Signed Compression Support**
  * Changed Dynamic Range for Quantization to (-1.0 .. 1.0) from (0.0 .. 1.0)

* **Improved HDR light-map Compression**
  * Increased Block Partition and developed new code for Quantization to improve quality

* **Added New Algorithms for HDR Image**
  * When encoding modes with low bits per channel a averaging algorithm is applied to avoid any
 channel peaks that cause color artifacts due to quantization errors
  * Remapping quantized End Points for all BC6H modes
  * High resolution Float16 calculations of End Points

**GUI Improvements**
  * Added HDR image properties dialog for setting Exposure, Defog, Knee Low and Knee High values ([wiki page](https://github.com/GPUOpen-Tools/Compressonator/wiki/HDR-Properties-(Tone-Map)))
  * Added HDR transcoding for image view ([wiki page](https://github.com/GPUOpen-Tools/Compressonator/wiki/HDR-Transcoding))
  * Users can now save Image views to file ([wiki page](https://github.com/GPUOpen-Tools/Compressonator/wiki/Saving-an-image-view-to-file))
  * Save mip map images to file ([wiki page](https://github.com/GPUOpen-Tools/Compressonator/wiki/Creating-and-Saving-MIP-MAP-images))
  * Simplified compression steps for multiple image files using a single compression setting
  * Support for BC6H and BC6H_SF 
  * Support for RGBE format

**Upgrade and Bug Fixes**
  * Upgraded OpenEXR to v2.2.0 for EXR plugin support
  * Fixed conversion from ARGB_32F EXR to ARGB_32F DDS file
  * Removed VS2013 files

## Compressonator V2.4 features

**Features**
* Improved performance of ASTC compression
* Performance adjusted according to quality settings
* Fast multi-threaded implementation
      Example: Boat.png sample image with Quality = 0.05 and BitRate = 8.0
over 40% faster for single threaded compression compare with v2.3
35x faster for multi threaded (8 threads on a 8 Core CPU) compression
* Support MipMap generation in KTX files
* Added TGA image plugin
* Added Vulkan GPU based decompression and viewing of compressed image
* 64 bit support added to Command Line and GUI applications

**Known issues and limitations**
MipMap views is not supported in GPU based decompression
 
**Bug Fixes and Changes**
* GUI application no longer requires GPUOpen CodeXL components
  * Replaced Progress Bar
  * Replaced About Box
  * Replaced Welcome Page
  * Removed Crash Reports
* To build GUI and CLI applications from source, it is required to install Qt v5.7 first (Qt v5.5 in common folder is no longer required)
* The path setting for 32 and 64 bit Qt files is set in a shared VisualStudio project file Compressonator_RootDev.proj 
* Fixed the problem of corrupted BlockRate values in GUI when loading project files and processing
* Fixed the corrupted image block problem when "BlockRate" width is not equal to height during ASTC CPU based decompression
* Added check on valid ASTC user input block size (WxH) parameter
* Fixed ATC_RGB channel swizzle
* Fixed missing decompressed image output to TGA file (replaced Qt plugins with Compressonator's own TGA plugin)




