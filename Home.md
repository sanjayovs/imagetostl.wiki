# Image to .STL Tool

***

**Date:** 08/17/2018  
**Author:** Sanjay Sarma O V  
**Owner:** Dice Lab  
**Required Software:** Matlab 2017b or later  
**Contact:** sanjaysarmaov@uga.edu  
Note: Some of the functions used in this project are imported from Mathworks repositories.

***
**Instructions to Run the Program**
1. Download all the files on to a local repository, including the example files  
2. Open matlab, and run the file MainMenu.m
3. You must see a GUI like this
![](https://github.com/sanjayovs/imagesPages/blob/master/P1.JPG)


4. Click on Load Image and Select surface image. After you select, you should see all the fields filled with processed images.
![](https://github.com/sanjayovs/imagesPages/blob/master/P2.JPG)

5. Select the region to crop by clicking on Crop Region. Cropping can be done only on the region towards the left of the button. After you click, all the images update in the fields.
![](https://github.com/sanjayovs/imagesPages/blob/master/P3.JPG)

6. Labeled Image is the final image converted into an stl file. You can vary the region sizes to consider by moving the slider adjacent to 'VOID SIZE'text. This removes the regions which are small than a threshold number of pixels. A sample for the cropped image is shown below.
![](https://github.com/sanjayovs/imagesPages/blob/master/p4.JPG)

7. **Add extensions:**Some of the voids touch the edges, this is found to cause issues while processing in Ansys/ working with meshes. So, we add dummy pixels to the ends called the extensions. The sides to which the extensions are to be added are selected through the check boxes below 'Add Extension' title.
**Save Options:** Check boxes once checked, can save various images as seen on the screen, including the stl files. Label matrix used for generating labeled imaged can also be saved for any processing purposes.
Click on save once complete.
Note: Currently, 3D projection checkbox do not have a call back. So, it does not generate any output.
![](https://github.com/sanjayovs/imagesPages/blob/master/P5.JPG)

8. **Generating .stl files:** We are currently using an optimized code for generating .stl files from matlab 3D models. We are using a third party functions obtained from mathworks repositories. Though these codes are found to be efficient, we found issues with termination after .stl generation. Hence, while using the gui please look out in save folder, if the new stl file is generated. After a few seconds of finding it go to command window and press ctrl + c. Though this terminates the .stl generation process, the files are intact and should be able to reuse the GUI for more processing.
![](https://github.com/sanjayovs/imagesPages/blob/master/P6.JPG)



**Bug Reports and Updates**
A new bug was identified in the void region generation. Some material was observed in these regions and an update is made in the main file. Any such re occurances may be reported.
