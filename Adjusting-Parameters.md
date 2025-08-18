## Border Detection

**Border detection algorithm**:
 - **Otsu**: Thin structures
 - **Automatic Canny**: Thick structures

**Sensitivity**: Useful to control the number of structures detected.
 - **Lower**: Less structures detected
 - **Higher**: More structures detected

**Gap Closing Size**: Useful to close gaps in the segmentation mask.
 - **Lower**: Will not fill gaps, risk of gaps (loops) where there is nothing.
 - **Higher**: Will fill gaps, risk of closing loops that should not be closed.

## Delimit Area

**Intelligent Mask**: Useful for images with a clear defined area, like circles.
 - Will detect the biggest clear area and use it as an area of interest.

**Erosion iterations**: Useful if, after applying the intelligent mask, borders are detected as structures.
 - **Lower**: Will adjust the area of interest closer to the mask limits.
 - **Higher**: Will add some margin to the area of interest.

## Image Enhancement

**Invert Image**:
 - Only invert if your structures are darker than your background (Normally not required).

**Denoise level**: Useful if the image is pixelated or has sand-like noise.
 - **Lower**: Image will have no changes
 - **Higher**: Image is blurred, so noise is removed.

**Enhancement level**: Useful on low contrast images, but high values can result in "fake positives".
 - **Lower**: Image has contrast closer to the original.
 - **Higher**: Image contrast is enhanced, so structures are more visible. 

**Background Noise Removal**:
 - Useful if the image has cloudy texture-like noise.

**Sensitivity**: Useful when an image has noise systematically distributed throughout the entire image.
 - **Lower**: Low noise removal applied.
 - **Higher**: High noise removal applied. 

## Results Generation

**Min Blob Size**: Useful to remove small detected objects in the image that are not of interest, e.g., small, isolated cells.
 - **Lower**: Elements with smaller pixel area are kept in the image.
 - **Higher**: The higher, the bigger the elements are excluded.

**Pixel to um ratio**: Used to convert pixel units to um. Obtain by measuring pixels in your image scale indicator, or from your microscopy specs.

**Skeleton Prune Max Length**: Useful to remove small branches, probably detected because of noise.
 - **Lower**: Branches smaller than this value are removed.
 - **Higher**: The higher, the bigger the branches are excluded.

**Sort segments**: Differentiate between internal branches and tips. If not clicked, the analysis can be faster.

## Styles

- **Size Branches**: Width of overlayed skeleton.
- **Size branching points**: Width of branching points.

Overview of the settings window

<img width="542" height="1017" alt="Settings for AngioCells" src="https://github.com/user-attachments/assets/0afbc2a9-13ad-4ed1-b08c-90cc6f84a0a4" />

