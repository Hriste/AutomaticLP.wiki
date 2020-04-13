10K (60% training, 40% testing) Image Run on MARCC (4/11/20)  
Updated pipeline config to match generated image size (128x64)  
[Pipeline Config HERE](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/trainingOutput/pipeline.config)

# Training & Loss
Attempted to run for 2 hours - at some point between 1.5 & 2 hours the jupyter lab webpage crashed (I walked away from the computer so I'm not sure exactly when), over 65000 steps, last checkpoint saved at 60219 (if we restart training this is where it will start from). Got down to a loss between 3-4 (spent a while in the 5-4 range so I'd expect running this longer may bring the loss down further).  
![Loss Graph](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/LossGraph.png)

# Test Image Output  
NOTE: these aren't the actual test images but locally generated one (I'm still running evaluation locally - should be able to run it on MARCC by the end of the weekend)  
![Sample Test Images](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/Images.png)

# Confusion Matrix
Confusion Matrix plotted based on 0.5 IOU

## 100 Images
I messed up my initial confusion matrix (I was running off an old set of detections), and I corrupted the TF records in the meantime so I generated 100 new test samples (total, so 40 test images) and got the following confusion matrix - looks all good 

Indexing in this plot is 1 off - now fixed

![Confusion Matrix plot](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/ConfusionMatrix.png)

![precision and recall chart](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/percisionANDrecall.png)

### 10K Images
To check that I could restart training on MARCC I made a new (as compared to what this was originally trained on) 10K image set (so 4K test image) and trained for another couple thousand steps (I got a checkpoint at 65K steps and stopped) and then evaluated this larger test image set... Not as good 
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/Screenshot%20from%202020-04-12%2015-13-25.png)

You can obviously tell there are a lot more samples, especially for the numbers but the better performance along the diagonal goes away.

(Side Note - tensorflow doesn't like a class id of 0 so the class id of 0 is 32 which is why it's on the bottom rather than with the other digits)

![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/Screenshot%20from%202020-04-12%2015-13-12.png)

#### Other IOUs
It occurred to me that an IOU of 0.5 may not be the right IOU / Confidence threshold to look at the confusion matrix with since it could be getting flooded with samples so I ran the confusion matrix with higher thresholds - you'll see these are better - basically, it's doing well sometimes but there's a lot of noise in the system still likely needing more training.

##### 0.8 IOU / Confidence Threshold
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/IOU8.png)
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/8table.png)

##### 0.9 IOU / Confidence Threshold
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/IOU9.png)
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/table9.png)

##### 0.95 IOU / Confidence Threshold
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/IOU95.png)
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/95table.png)

##### 0.99 IOU / Confidence Threshold
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/IOU99.png)
![](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/99table.png)