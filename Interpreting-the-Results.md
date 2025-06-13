## Interpreting Generated Images

To see intermediate images (e.g., segmentation mask, raw skeleton...) click on `File-> Display...`, and select the step you want to see. Here, we explain how to interpret the `overlay image`, `skeleton images`, and `segmentation mask images`.

### Overlay Image

In the overlay image, you can find the ramifications and branching points detected by NEREA, overlayed over your original image.

 - **Red Points**: The red points in the image are the detected branching points.
 - **Yellow lines**: The yellow lines in the image are the detected internal branches (both ends of the line are branching points).
 - **Green lines**: The green lines in the image are the detected terminal branches (at least one end of the line is not a branching point).
   - _Note_: If every line in your image is green, you possibly have `Sort Segments` disabled in [Settings](https://github.com/nereajt/NEREA/wiki/Adjusting-Parameters). In this case, every branch, independently of being an internal or terminal branch, is represented as green.

[IMAGE HERE]

### Segmentation Masks

In the segmentation mask images, you can find in white the area occupied by your network, and in black the background detected.

[IMAGE HERE]

### Skeleton Images

In the skeleton image, you can see the structure of your network in white, thinned to form a skeleton.

[IMAGE HERE]

## Interpreting Results Table

This is the description of each column in the results table.

 - **Image Name**: Original name of the image.
 - **Total Length Branches (µm)**: Sum of the length of all detected branches (length of the full network), calculated in µm.
 - **Num. Branches**: Number of detected branches. This includes both internal branches and tips. If `Sort Segments` is enabled in [Settings](https://github.com/nereajt/NEREA/wiki/Adjusting-Parameters), tips appear as green branches and internal branches appear as yellow branches in the overlay image.
 - **Avg. Length Branches (µm)**: Average length of a branch, calculated in µm.
 - **Avg. Diameter Branches (µm)**: Average diameter of a branch, calculated in µm.
 - **Num. Branch Points**: Number of points from where a branch is generated. Branching points appear as red points in the overlay image. 
 - **Num Tips**: Number of points in which a branch finishes without generating a new branch. If `Sort Segments` is enabled in [Settings](https://github.com/nereajt/NEREA/wiki/Adjusting-Parameters), tips appear as green branches in the overlay image.
 - **Total Length Branches (px)**: Sum of the length of all detected branches (length of the full network), calculated in number of pixels in the image.
 - **Avg. Length Branches (px)**: Average length of a branch, calculated in number of pixels in the image.
 - **Avg. Diameter Branches (px)**: Average diameter of a branch, calculated in number of pixels in the image.
 - **Occuped Pixel Area (px)**: Area in pixels occupied by your cells and branches in the image.
 - **Occuped Pixel Area (µm²)**: Area in µm² occupied by your cells and branches in the image.
 - **Empty Pixel Area (px)**: Area in pixels not occupied by your cells and branches in the image.
 - **Empty Pixel Area (µm²)**: Area in µm² not occupied by your cells and branches in the image.
 - **Proportion Occupied Area (%)**: Percentage of area occupied by your cells and branches in the image.
 - **Elapsed Time (s)**: Number of seconds that the analysis took for an image.

_Note_: All of the metrics in µm are calculated based on the `Pixel to µm` ratio, that can be set in [Settings](https://github.com/nereajt/NEREA/wiki/Adjusting-Parameters). This ratio can be extracted by generating a scale bar for your images and measuring its length in pixels. We are working to make this step automatic.

## Interpreting Branch Length Distribution

Work in progress...