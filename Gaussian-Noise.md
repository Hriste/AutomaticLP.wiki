# Data Augmentation Testing with Gaussian Noise
Trained on a Faster RCNN Resnet 50 network. 
Training Dataset was 6K images with random Gaussian noise TF preprocessor data augmentation applied.  
Trained to ~.1 loss in just under 1400 steps.  

[Config Spec HERE](https://github.com/Hriste/AutomaticLP/blob/master/configs/augumentation/faster_rcnn_resnet50_brightness.config) (I know I need to rename it)

![Training Loss](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/GaussianNoise/TrainingLoss.png)

## Evaluation against baseline
The way the TensorFlow API is set up the data augmentation is not applied to the test image dataset. 
Here are the results of the evaluation against a non-augmented dataset of 4k images.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/GaussianNoise/0CS5282.png)  
[100 Sample Images w/ Bounding Boxes Here](https://github.com/Hriste/tf_object_detection_cm/blob/master/gaussianTrainingRegOutput.zip)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/GaussianNoise/BaselineTestSet.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/GaussianNoise/nonAugmented.png)  

## Evaluation against augmented
Wrote a [script](https://github.com/Hriste/AutomaticLP/blob/master/augmentedTestDatasets.py) to handle augmenting the images outside of TensorFlow (will add additional augmentation as needed). 

Generated 1k test images with applied random Gaussian noise.  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/GaussianNoise/1FK4871.png)  
[100 Sample Images w/ Bounding Boxes Here](https://github.com/Hriste/tf_object_detection_cm/blob/master/gaussianAugmented.zip)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/GaussianNoise/augmentedTesting.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/GaussianNoise/augmented.png)