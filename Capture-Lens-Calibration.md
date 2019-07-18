## Note that the most recent changes to the PanoMoments platform (non-360 PanoMoments) aren't yet reflected in this documentation.

## Lens Calibration for Physical Rotating Captures
For each camera/lens combination you will be using, you’ll need to create a NPP calibration template file that contains the necessary information to convert from Fisheye projection to Equirectangular projection. This file includes the following information:

- FOV
- Crop
- A/B/C correction coefficients
- Horizontal/Vertical Shift
- Horizontal/Vertical Shear

Once you have created this template file, it’s only a few quick easy clicks to batch convert a set of images. There’s really only one adjustment you may need to make every time you convert a set of images. Small knocks/bumps and focus changes can move the image circle on the sensor by a few pixels, and this can be enough to throw off the cropping (this also does technically change other image parameters slightly but you'll never notice it). But that’s it, once you have the template file built, it’s very easy to convert from Fisheye to Equirectangular. The below guide is written for PTGui, but you can absolutely use your favorite stitching software such as Hugin or Autopano.

1. Capture a 360 panorama with 12 - 24 images with the camera/lens located on the No Parallax Point. See [here](http://www.johnhpanos.com/epcalib.htm) for ways to determine where your lens’ NPP is located. Static scenes with the majority of subjects at far distances are ideal for calibration panoramas.
2. Hit Load images… and select all photos taken during the calibration panorama in Step 1.
3. Leave Lens Type set to Auto and enter in your lens Focal length and Crop Factor (sensor size will calculate automatically). Now the Lens type selected above should be set correctly. If not, uncheck Auto and manually select the correct lens type. Hit Okay. Don’t worry if PTGui calculates a Hor. Field of View number that doesn’t seem quite right. This will be resolved later.

![ptgui1](https://files.panomoments.com/media/ptgui1.jpg)

4. If you used a circular Fisheye lens, go to the Crop tab and resize the crop circle to align perfectly with the edges of the image data.
	
![ptgui2](https://files.panomoments.com/media/ptgui2.jpg)

5. Select the Project Assistant tab and Hit Align images…
6. After a few moments the Panorama Editor should appear with a preview of your panorama. If not, go to the “Tools” dropdown and select the Panorama Editor entry. Don’t worry if there are misalignments.

![ptgui3](https://files.panomoments.com/media/ptgui3.jpg)

7. Go to the “Tools” dropdown and select the Control Point Table. Sort the table by the Distance column in descending order. Hold shift and select all control points that have an error greater than 10. Hit the Delete or Backspace key to remove these selected control points.
	
![ptgui4](https://files.panomoments.com/media/ptgui4.jpg)

8. Back on the main PTGui window select Advanced on the top right. This will add more tabs to the main window. 
9. Select the Optimizer tab and change the Minimize Lens Distortion setting to “Heavy + lens shift” and then hit the Advanced button on the Optimizer tab and enable "Link roll" and "Link pitch". Now hit the Run Optimizer button. The optimizer results window will pop up showing your average control point distance. Hit OK.

![ptgui5](https://files.panomoments.com/media/ptgui5.jpg)
![ptgui6](https://files.panomoments.com/media/ptgui6.jpg)

10. Go back to the Control Point table and again delete all control points with distances greater than 10.
11. Re-run the optimizer.
12. Check the Panorama Editor for visual alignment. If everything appears good and the optimizer is reporting good results, move onto step 13. If not, repeat steps 10-12 until good results are achieved.
13. Select the Panorama Settings tab on the main PTGui window and ensure that the projection is set to Equirectangular (for spherical panoramas) and the Field of View is set to 360 x 180 degrees. 
14. Under the “Project” dropdown menu select the “Align to Grid” entry. Ensure the following settings:
	- Apply to: all images - **Checked**
	- Grid:  **1 row by X columns** where X is the number of frames you captured (you'll need to ensure this is correct each time you create a PanoMoment)
	- Center horizontally - **Checked**
	- Center vertically - **Checked**
	- Spacing - **Stretched to 360° panorama**
	- Roll angle - Do not change **Checked**
	- Adjust panorama field of view and projection to fit the panorama - **Unchecked**

![ptgui7](https://files.panomoments.com/media/ptgui7.jpg)
		
15. Select the Create Panorama tab on the main PTGui window
	- Hit “Set optimum size” button
	- Change File Format to your prefered format. We recommend TIFF (8 Bits, Packbits, No Alpha Channel).
	- Change Layers to “Individual layers only”
16. Go to the “File” dropdown and select “Save as Template” and name this file something easy to remember. 
17. You’re done! Now the PTGui steps to convert to equirectangular are:
	- Load your images
	- Select your template
	- Verify the crop circle is correct and adjust if necessary
	- Align to Grid with **Stretched to 360° panorama** selected (ensure that the number of columns are the number of captured frames)
	- Select an output directory and hit the “Create Panorama” button
