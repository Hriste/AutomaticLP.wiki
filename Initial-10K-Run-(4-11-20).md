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

I think the indexing in the plot is 1 off (will fix) but given that this is doing really well, better on the numbers than the letters but that is to be expected since there are just a lot more samples of the numbers than the letter - additional training (or samples) should help fix that. 

![Confusion Matrix plot](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/ConfusionMatrix.png)

# Precision & Recall
![precision and recall chart](https://github.com/Hriste/AutomaticLP/blob/10KInitialRun/Documentation/percisionANDrecall.png)
