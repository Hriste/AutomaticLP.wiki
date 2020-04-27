# RFCN Resnet 101
[RFCN description](https://medium.com/@jonathan_hui/understanding-region-based-fully-convolutional-networks-r-fcn-for-object-detection-828316f07c99)  
[Config Spec HERE](https://github.com/Hriste/AutomaticLP/blob/master/configs/rfcn_resnet101_coco.config)  
10 Image Dataset total.  

## Training
Trained to 2086 steps  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RFCN%20Resnet%20101/RFCN_resnet101_TrainingLoss.png)

## Precision & Recall 
No false negatives, 8 & 9 struggled the most with false positives - I suspect they're getting confused for each other.
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RFCN%20Resnet%20101/rfcn%20resnet%20101.png)

## Confusion Matrix
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RFCN%20Resnet%20101/ConfusionMatrix.png)

## Samples
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/RFCN%20Resnet%20101/5CR4502.png)

[100 Sample Images w/ Bounding Boxes Here](https://github.com/Hriste/tf_object_detection_cm/blob/master/rfcn_resnet_100.zip)