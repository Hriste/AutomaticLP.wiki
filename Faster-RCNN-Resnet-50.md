# Faster RCNN Resnet 50
[Config Spec HERE](https://github.com/Hriste/AutomaticLP/blob/master/configs/faster_rcnn_resnet50_coco.config)  
In total 10K Image dataset.  

## Training 
Ran to 1423 steps - significantly less than 2 loss  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/Faster%20RCNN%20Resnet%2050/fasterRCNNResnet50-TrainingLoss.png)

## Precision & Recall
No false negatives & only 1 false positive

![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/Faster%20RCNN%20Resnet%2050/fasterRCNNResnet50.png)

## Confusion Matrix
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/Faster%20RCNN%20Resnet%2050/ConfusionMatrix.png)

## Samples
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/Faster%20RCNN%20Resnet%2050/2MH9130.png)  
[100 Sample Images w/ Bounding Boxes Here](https://github.com/Hriste/tf_object_detection_cm/blob/master/faster_rcnn_resnet50.zip)