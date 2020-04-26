# SSD Inception v2
[Config Spec HERE](https://github.com/Hriste/AutomaticLP/blob/master/configs/ssd_inception_v2_coco.config)  

# Training Loss
Ran for ~3800 steps, loss was less than 2.  

NOTE: we're comparing this with the runs for Faster R-CNN Inception and Faster R-CNN Resnet 101 (+ others to come), while there are more training steps for this (almost double compared to some) at this point the training loss for this network was barely below 2 at the point of evaluation for some of the other networks the training loss was below 1. You'll notice, therefore, the results for this network are not as good, to me, this indicates poor performance on the problem for a ssd network but it is possible that given additional training time this network could perform as well if not better than the other options.  Although loss decreased more slowly than in other models so getting to that point could take significant resources. 

![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SSD%20Inception/ssdInceptionTrainingLoss.png)

# Percision & Recall
You'll notice the false negatives are very high - this seems characteristic of SSD as an architecture - possibly would decrease with additional training.   
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SSD%20Inception/ssdInception.png)

# Confusion Matrix
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SSD%20Inception/ConfusionMatrix.png)

# Sample(s)
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SSD%20Inception/8BP7798.png)
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/SSD%20Inception/7PL6544.png)

[100 Sample Images w/ Bounding Boxes Here](https://github.com/Hriste/tf_object_detection_cm/blob/master/ssdInception.zip)