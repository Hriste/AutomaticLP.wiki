# Affine
Affine Transform Augmented training image dataset (2k total images).  
Rotation bounded +/- 15 degrees.  
Scaling between 50% and 100% of the original image size.   

## Samples of Augmented Images
Because the bounding boxes are also transformed in the more extreme cases they overlap and possibly contain some of the other characters.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/affine/4WD4111_aug.jpg)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/affine/9HP4076_aug.jpg)

## Training Loss
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/affine/trainingLoss.png)  

## Test Results
There is a pretty significant loss for several of the characters, this might be resolved by a less severe affine transform (I started at +/- 45-degree rotation so I thought this was less severe) 
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/affine/Screenshot%20from%202020-05-18%2018-10-28.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/affine/ConfusionMatrix.png) 

Sample Test Image:  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/affine/5ZA3244.jpeg)

## Smaller Rotation
re-ran Affine test run with rotation bounded to +/-5 degrees rather than the +/- 15 degrees to see if that improved performance (all else being the same). This seems to clear up the issues with "E" and "F" but the issue with "7" and "Z" persists.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/affine/smallerAffine.png)