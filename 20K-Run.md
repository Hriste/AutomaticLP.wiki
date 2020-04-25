# 20K Images 
(12K training, 8K testing)  
Run on 4/18/20  

**NOTE: I've realized that I've been plotting the confusion matrices wrong (the precision, recall tables are ok though)**

## Confusion Matrix

"The final row and column correspond to the class “nothing” which is used to indicate when an object of a specific class was not detected, or an object that was detected wasn’t part of the ground-truth."  

That the biggest difference I notice between these two matrices, the 20K either by the additional images or more training has less relative entries in the "nothing" column. 

Here's the confusion Matrix for the 20K training to 168K steps.  
![](https://github.com/Hriste/AutomaticLP/blob/master/20CM.png)

For comparison here's the (real) confusion matrix for the 10K training to 90k steps
![](https://github.com/Hriste/AutomaticLP/blob/master/10KCM.png)

## Precision & Recall
Precision & Recall table for 20K training images dataset
![](https://github.com/Hriste/AutomaticLP/blob/master/20kPR.png)

## Deeper Look
TP = True Positive  
FP = False Positive  
FN = False Negative   
![](https://github.com/Hriste/AutomaticLP/blob/20k/Documentation/Screenshot%20from%202020-04-24%2021-41-02.png)

### Images W/ Grounding Boxes
Red is Ground Truth  
Blue is Detections  
![](https://github.com/Hriste/AutomaticLP/blob/20k/Documentation/0BZ9561.png)

[100 Images w/ Ground Truth & Detected Boxes HERE](https://livejohnshopkins-my.sharepoint.com/:u:/r/personal/cpaolic1_jh_edu/Documents/DetectionImages_2020-04-24_21-01.zip?csf=1&web=1&e=ifqNKx)