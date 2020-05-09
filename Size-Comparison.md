# Size Comparison
The goal of this set of test runs is to find the size threshold at which identification suffers.  
These were all run on a Faster RCNN Resnet 50 model, they are all run with a non-augmented 2K total dataset.
 
## Half Size (256 x 128)
There are a couple false positives but not enough that I would consider performance degraded significantly.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/HalfSizeTrainingLoss.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/halfSizeTable.png)

## Quarter Size (128 x 64)
Pretty much the same as half size.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/quarterSizeTable.png)

## Eighth Size (64 x 32)
This actually did better than the previous 2 sizes.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/eightSizeTrainingLoss.png)   
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/eighthTable.png)   
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/sampeEights.jpeg)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/ConfusionMatrix8.png)  

## Sixteenth Size (32 x 16) 
Getting here there are a lot of both false positives and false negatives - it's not atrocious but enough that I'm considering this the point at which the image is too small for accurate detection.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/sixteenth.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/sixteen.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/ConfusionMatrix16.png)  

You honestly can't really see the samples - and they don't zoom well, but here they are:  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/16.jpeg)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SizeTrials/16_2.jpeg)  