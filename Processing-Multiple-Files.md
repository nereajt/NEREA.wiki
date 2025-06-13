1. Open the NEREA executable. 

2. Click on the `Load Dataset...` button and select your folder.
    * Note: Alternatively, you can also open a folder using the menu `File-> Open Folder...`.

3. Adjust the parameters (`File-> Settings...`) on one image. Select a representative image, set your parameters (`File-> Settings...`) and click `Apply Settings...`. Then, click on the `Analyze Selected` button.
    * Note: Alternatively, you can also use the menu `Analyze-> Current File...`.
    * Note: A full guide on how to tune NEREA parameters on an image can be found in the [Adjusting Parameters](https://github.com/nereajt/NEREA/wiki/Adjusting-Parameters) page. We also offer settings files for different types of images that you can load and use as blueprint for your adjustments.

4. Once you have an optimal set of parameters, click on the `Analyze All...` button to analyze all of your images.
    * Note: Alternatively, you can also use the menu `Analyze-> Colder Content...`.

5. Read the warning message and click `Ok`.
    * Note: Do not open the `Results.csv` or `Results.xlsx` files until analysis is complete. If it is open, close it before running the analysis.

6. Wait for the analysis to finish. Once finished, a success message will appear. Click `Ok`.

7. To see the analyzed images, click on each file. The analysis results (skeleton, detected branches and branching points) will appear at the right.
    * Note: To see intermediate images (e.g., segmentation mask, raw skeleton...) click on `File-> Display...`, and select the step you want to see.
    * Note: If your results are not as expected, it is possible you have to tweak the parameters. See the [Adjusting Parameters](https://github.com/nereajt/NEREA/wiki/Adjusting-Parameters) page for more information).

8. To see the results, click on the `Results` tab.

9. You can also open the results folder to access to the generated images and `csv/xlsx` result files using the menu `Results-> Open Results Folder...`.
    * Note: Please, do not directly modify the information inside the `csv/xlsx` files, this could result in information loss. Instead, copy the files to another location and do your modifications/extended analysis there.
