# JPEG Compression Data Augmentation

## imgaug
Tensorflow's Object Detection API has a Random JPEG Compression data augmentation method. I had a hard time using it - I was getting an error and didn't see an easy path to resolution. Moving forward there are a number of data augmentation techniques we want to (or may want to) use that aren't built into tensorflow. In looking into how to do data augmentation for tensorflow not with the tool I came across the [imgaug](https://github.com/aleju/imgaug) python project which is used widely and has [pretty much any data augmentation method we could want](https://imgaug.readthedocs.io/en/latest/source/overview_of_augmenters.html). Some of the notes around this also make the point that it's harder to manipulate a tensor (which is what you would use in the pre-processor class) rather than an image or numpy array as this does since you then have all the numpy and opencv tooling available to you.  

**TLDR** I decided to use this library to implement JPEG Compression Data augmentation (and will use for motion blur) 

This modifies the generation path as follows:
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/Augmentation.png)

### To Do
There are some updates needed to make this work (coming soon)
- [ ] Update Set Up to include libraries needed for this [(installation notes)](https://imgaug.readthedocs.io/en/latest/source/installation.html)
- [ ] Improve user interface plugin to our script for selecting augmenters to use (right now it's a y/n for jpeg)

## Actual Test Run
Ran a run on a 2k full image set (800 test images)   
Model was Faster RCNN Resnet 50   
Ran for ~1400 steps loss ~.1  

imgaug has 5 levels of JPEG compression - this was run with 2 [(API)](https://imgaug.readthedocs.io/en/latest/source/overview/imgcorruptlike.html#jpegcompression)

![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/JPEG_2/TrainingLoss.png)  

Perfect Results !   
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/JPEG_2/table.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/JPEG_2/ConfusionMatrix.png)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/JPEG_2/4JJ1541.jpeg)  
[100 Sample Images w/ Bounding Boxes Here](https://github.com/Hriste/tf_object_detection_cm/blob/master/jpeg2.zip)