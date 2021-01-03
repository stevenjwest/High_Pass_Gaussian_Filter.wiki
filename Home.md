Welcome to the High_Pass_Gaussian_Filter wiki!


## User Installation:

1. Download [High-Pass Gaussian Filter](files/High_Pass_Gaussian_Filter-0.1.0.jar "High_Pass_Gaussian_Filter-0.1.0.jar").

2. Move the downloaded JAR to your ImageJ plugins/ directory.

3. Start ImageJ: The plugin can be found under `Plugins > High-Pass Gaussian Filter > High-Pass Gaussian Filter`


## Usage Guide


The plugin presents an initial dialog, where the `X Y Z sigma` levels can be set:

<p align="center">
  <img width="203" height="168" src="images/01_dialog.jpg">
</p>

* These are the RADII in each dimension of the image of the gaussian function to be applied to the image.

    + The gaussian function is applied to a copy of the image, and this result is SUBTRACTED from the original.

    + Thus, the plugin acts as a high-pass gaussian filter - subtracting the low-pass result from the initial gaussian filtering.


* This plugin will work with multi-channel images and image stacks.


## Example: Confocal Series sample from ImageJ

Open the image in imagej:

* `File > Open Samples > Confocal Series`

<p align="center">
  <img width="411" height="481" src="images/confocal-raw.jpg">
</p>


Run High-Pass Gaussian Filter:

* Sigma X, Y, Z: 2


<p align="center">
  <img width="410" height="481" src="images/confocal-hpg2.jpg">
</p>

* Sigma X, Y, Z: 4

<p align="center">
  <img width="410" height="481" src="images/confocal-hpg4.jpg">
</p>


NOTE: More signal is passed passed with a higher radius - this is because the low-pass image created from a larger radius gaussian kernel will result in more blurring, and therefore more high-frequency content will be passed into the resultant image.


# Applications


This plugins output is suitable for use with [StereoMate](https://github.com/stevenjwest/StereoMate):

* The [SM Threshold Manager](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Threshold-Manager) requires that the output of a plugin modifies DIRECTLY the input image data:

    + This is because the image is open in an ImageWindowWithPanel, and direct modification is necessary to simply update the image without re-opening the large image window.
    
    
Therefore this plugin **directly modifies the input image, for use with StereoMate Threshold Manager Plugin:**

