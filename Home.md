Welcome to the High_Pass_Gaussian_Filter wiki!


## User Installation:

1. Download [High-Pass Gaussian Filter](files/High_Pass_Gaussian_Filter-0.1.0.jar "High_Pass_Gaussian_Filter-0.1.0.jar").

2. Move the downloaded JAR to your ImageJ plugins/ directory.

3. Start ImageJ: The plugin can be found under `Plugins > High-Pass Gaussian Filter > High-Pass Gaussian Filter`


## Usage Guide


* The plugin presents an initial dialog, where the `X Y Z sigma` levels can be set:

    + These are the RADII in each dimension of the image of the gaussian function to be applied to the image.

    + The gaussian function is applied to a copy of the image, and this result is SUBTRACTED from the original.

    + Thus, the plugin acts as a high-pass gaussian filter - subtracting the low-pass result from the initial gaussian filtering.


<p align="center">
  <img width="203" height="168" src="images/01_dialog.jpg">
</p>

