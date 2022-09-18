## Imaging timeline
* The first images included in the dataset were acquired on August 10th, 2021.
* The last images included in the dataset were acquired on March 29th, 2022.
* Imaging spanned 7.5 calendar months, but 96.5% of the images were acquired during the 4 months of November 2021 to February 2022. (The remainder of the time was spent upgrading or fixing the microscope, either its hardware or the control software.)

![righty_millions_of_images_per_day](https://user-images.githubusercontent.com/23616964/190912915-a28ec920-0d36-4678-a87c-d2b0dbcff426.png)

## Imaging hardware
* Microscope: JEOL 1200 EX
* Sample handling stage: [GridTapeStage](https://github.com/htem/GridTapeStage)
* Cameras: Four [Andor Zyla 4.2 cameras](https://andor.oxinst.com/products/scmos-camera-series/zyla-4-2-scmos) positioned in a 2x2 array

## Imaging run info – unlikely to be interesting to most readers
* Except for the ~500 sections where the neck connective was visible, each section contained the brain and VNC separated by empty space in between. These two separate islands of tissue were imaged in sequential imaging runs in order to skip imaging the empty space between. In total, 12050 imaging runs were performed to generate the data that was included in the final dataset.
* (Some additional imaging runs were performed that did not produce usable data, e.g. images were out of focus, images were too dark, or hardware or software errors occurred before the imaging run finished. We do not have a precise count of how many unused imaging runs were performed, but I estimate that there were between 500 and 1000 of these.)
* 6 imaging runs captured 2 separate regions of tissue that were processed independently during alignment. 1 imaging run captured 3 separate regions of tissue that were processed independently during alignment. Taking these into account, there were 12058 separate regions of tissue that were stitched independently. However, in rendering the final dataset, any regions that were part of the same physical tissue section were recombined.