# Training Run with Faster RCNN Inception Architecture 
[Config Spec HERE](https://github.com/Hriste/AutomaticLP/blob/master/configs/faster_rcnn_inception_v2_coco.config)  

This training worked remarkably well, loss was under 2 in less than 100 steps (granted these are ideal images). Ran for ~3000 steps only because I had to wait for a checkpoint file to be saved loss was reliably under 1 by that point.  

![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/faster_rcnn_inception.png)

Almost no false negatives ('N' struggled a little) and very few false positives. 

[100 image data set w/ bounding boxes HERE](https://github.com/Hriste/tf_object_detection_cm/blob/master/faster_rcnn_results.zip)  

![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/9YJ7057.png)

![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/faster%20RCNN%20CM.png)