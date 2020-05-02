# Random Crop
All Runs below done with the Faster RCNN Resnet 50 model.  
[Pipeline Config HERE](https://github.com/Hriste/AutomaticLP/blob/master/configs/augumentation/faster_rcnn_resnet50_crop.config)

## 2K Dataset
It's annoying to train with the 10K datasets, especially when you do data augmentation since evaluation takes a really long time. I scaled the dataset back to 2K total images. There are a couple characters that ended up under 100 samples. 
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/NumTrainingImages.png)  
Ran for ~1040 steps and had < 1 loss.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/TrainingLoss.png)

Evaluation wasn't great....  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/Results.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/SmallerConfusionMatrix.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/fromSmallerRUN.png)  
[100 Sample Images w/ Bounding Boxes Here](https://github.com/Hriste/tf_object_detection_cm/blob/master/smallerDatasetCrop.zip)

## 10K Dataset
So I wasn't sure if the poor results were due to scaling back the amount of training data or if it was due to the data augmentation (Spoiler - it's due to the augmentation).   
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/largerTraininLoss.png)  
Most the error is from false negatives, just missing the characters completely - except for P which gets confused with R 
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/more%20data.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/LargerConfusionMatrix.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RandomCrop/fromLargerRun.png)  
[100 Sample Images w/ Bounding Boxes Here](https://github.com/Hriste/tf_object_detection_cm/blob/master/largerDatasetCrop.zip)  

## Conclusion 
Unlike the Gaussian noise data augmentation, random crop did impact the results of the model training mostly by not finding certain characters entirely. Training loss was continuing to go down when I stopped training despite the loss being less than 2 which is the recommended stop point I suspect that continuing to train the model may improve performance