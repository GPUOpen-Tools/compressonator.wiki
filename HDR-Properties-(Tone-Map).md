In V2.5, HDR Properties setting are enabled for EXR and float DDS uncompressed images as well as BC6H type image (data types that support HDR images).
For these types of image, users can choose to apply tone-mapping by adjusting the exposure, defog, and knee low as well as knee high properties of the image so that it can be viewed on the monitor.
The properties window is disabled (hidden) by default. It can be enabled and shown by choosing the “HDR Properties…” from the “View…” drop down list:

[[assets/compressonator_hdr_dropdown.png]]

After clicking on “HDR Properties…” the window below will pop up, showing the default values:

[[assets/compressonator_hdr_prop.png]]

Exposure: control the exposure of the displayed image.  It lightens or darkens the displayed image, allowing user to reveal detail in the high or low end.

Defog: remove "fog" from the image, defog value is subtracted from pixel values to compensate for fogging due to stray light. 

Knee Low & Knee High: pixel values between kneeHigh and kneeLow set the white level of the displayed image, determining which value is mapped to the maximum intensity of the monitor 


[![Analytics](https://ga-beacon.appspot.com/https://github.com/GPUOpen-Tools/Compressonator/wiki/HDR-Properties-%28Tone-Map%29)](https://github.com/igrigorik/ga-beacon)