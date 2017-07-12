This new feature (in v2.6) provides the ability to adapt source channel formats to either compress or transcode into multiple destination codec formats that are not directly compatible with each other. It is in early development and currently allows users to compress  Float 16 or Float 32 channels image into any block compressed formats that are 8 bits wide per channel. Users can also decompressed or transcode images of 8 bits per channel to HDR formats, currently for this release no scaling or special filters are applied during the conversion to Float 16 or Float 32 formats.
Conversion options are provided for processing a float (32 bits per channel) and half (16 bits per channel) to adjust the quality of the final image.
**For instance, BC7 (8 bits per channel codec) can process EXR or DDS float (32 bits per channel) and other half (16 bits per channel) type images.**
Various options are provided in the SDK, Command line and GUI Applications as described below.

## Option #1 Compressonator GUI app

On Compressonator GUI app, add a half/float type image file (e.g. Balls. exr file) to the Project tree view, then double click on "Add destination settings...",

[[assets/image2017-6-29-compapp.png]]

A "Destination Setting" dialog box will pop up as shown below:

[[assets/image2017-6-29-hdrprop.png]]

Notice that there are new "Input HDR image Properties" available in the destination setting dialog box, these properties setting only appear for the case of half/float input image being passed into a byte-based compress format, for example in this case it is an EXR input being processed with BC7 format. By default, the HDR properties for the input image is set at 0 (defog**), 0 (exposure**), 0 (knee low**), 5 (knee high**), 2.2 (gamma**), users can enter different inputs to these properties within the window.

**Note that :

**Exposure**: Controls the exposure of the input image. It lightens or darkens the displayed image, allowing user to reveal detail in the high or low end. (Range supported is -10 to 10)

**Defog**: Remove "fog" from the input image, defog value is subtracted from pixel values to compensate for fogging due to stray light. (Range supported is 0 to 0.01)

**Knee Low & Knee High**: Pixel values between kneeHigh and kneeLow set the white level of the input image, determining which value is mapped to the maximum intensity of the monitor (Knee low range is from -3.0 to 3.0 while knee high is from 3.5 to 7.5)

**Gamma**: Value used for gamma correction on the pixels of the input image. (Range supported is in 1.0 to 2.6)

The conversion from the 16 bits/32 bits per channel EXR image into 8 bits per channel data for BC7 process is done by:
1. First substract the Defog value from the raw pixel value to remove the fogging effect (by default this is set to 0, no fog).
2. Then multiply the pixel value with 2^(exposure + 2.47393)    to lightening or darkening the image with Exposure value.
3. Apply knee function which takes in Knee Low and Knee High Value and shifted the pixels value above knee low to map 2^kneehigh to 2^3.5
4. Gamma correct the pixels value by multiply r,g,b with inverse gamma.
5. Scale the pixels values according to the formula 255 x 2^(-3.5(1/gamma)) to adjust the middle gray pixels value to 3.5f stop below the maximum intensity (255 value) 
6. Clamp the pixels values to 0-255
7. Pass the clamped pixels values to 8 bits per channel codec for process.
These steps are done according to the OpenEXR standard. Please refer to http://www.openexr.com/index.html for more information on how to display the raw data image in bytes. 

## Option #2 Compressonator cmdline app

On compressonator command line, when users run BC7 command line on the EXR image (i.e. CompressonatorCLI.exe Balls.exr Balls_EXR_BC7_1.dds -fd BC7), default HDR setting will be used, The following optional commands can be used to adjust the desired HDR conversion properties as needed.
CompressonatorCLI.exe Balls.exr Balls_EXR_BC7_2.dds -fd BC7 -InDefog <defog_value> -InExposure <exposure_value> -InKneeLow <kneelow_value> -InKneeHigh <kneehigh_value> -Gamma <gamma_value>

## Option #3 Compressonator SDK

For Compressonator SDK, the following parameter can be used to set the desired HDR properties (replace <..> with value desired) before calling the API CMP_ConvertTexture to pass the parameters down for compression.

CompressOptions.fInputDefog      = <defog_value>;

CompressOptions.fInputExposure = <exposure_value>; 

CompressOptions.fInputKneeLow = <kneelow_value>; 

CompressOptions.fInputKneeHigh = <kneehigh_value>; 

CompressOptions.fInputGamma    = <gamma_value>;

