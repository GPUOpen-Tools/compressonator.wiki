
Welcome to the Compressonator wiki. You can find additional information in the sidebar on the right..


## Quick navigation

| Overview            | Getting started             | Downloads          | Technical Documentation              |
|---------------------|---------------------------------|--------------------|--------------------------------------|
| [[assets/1.png]] | [[assets/2.png]] | [[assets/3.png]] | [[assets/4.png]] |
| [[About Compressonator|About Compressonator]] | [[Getting started|Getting-Started]]     | [[Download|Download]] | [[Technical Documentation|Technical Documentation]]|
| Introducing Compressonator |  | Guide to use Compressonator | Detailed technical documentation|


Reserved description.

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

To build GUI and CLI applications from source, it is required to install Qt v5.7 first (Qt v5.5 in common folder is no longer required)

The path setting for 32 and 64 bit Qt files is set in a shared VisualStudio project file Compressonator_RootDev.proj 
Fixed the problem of corrupted BlockRate values in GUI when loading project files and processing 
Fixed the corrupted image block problem when "BlockRate" width is not equal to height during ASTC CPU based decompression
Added check on valid ASTC user input block size (WxH) parameter
Fixed ATC_RGB channel swizzle
Fixed missing decompressed image output to TGA file (replaced Qt plugins with Compressonator's own TGA plugin)

**Up Coming features for the V2.5**
* Compute based compression
* Improved BC6H Codec
* Enhanced Data Transcoding


