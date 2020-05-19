# Data Augmentation Overview

# Augmentation Outside Tensorflow
Switched to using augmentation outside of tensorflow api, [imgaug description here](https://github.com/Hriste/AutomaticLP/wiki/JPEG-Compression-Data-Augmentation)
- [X] [JPEG Compression ](https://github.com/Hriste/AutomaticLP/wiki/JPEG-Compression-Data-Augmentation) (5/4/20)
- [X] [Motion Blur](https://github.com/Hriste/AutomaticLP/wiki/Motion-Blur-Data-Augmentation) (5/5/20)
- [X] [Affine](https://github.com/Hriste/AutomaticLP/wiki/Affine) (5/18/20)

# Tensorflow
Tensorflow Object Detection API groups its built-in data augmentation in the "preprocessor" functions which also includes some functions to convert input data into formats useable for a given model.  

[The complete list of preprocessor functions can be found here.](https://github.com/tensorflow/models/blob/master/research/object_detection/protos/preprocessor.proto)  

[Preprocessor function code & descriptions can be found here.](https://github.com/tensorflow/models/blob/master/research/object_detection/core/preprocessor.py)

## Built-In Data Augmentation Methods to Try
- [ ] Random Pixel Value Scale
- [ ] Random Image Scale
- [ ] Random Adjust Brightness
- [ ] Random Adjust Contrast
- [X] [Random Crop Image](https://github.com/Hriste/AutomaticLP/wiki/Random-Crop) (5/2/20)
- [ ] Random Pad Image
- [ ] Random Crop & Pad Image
- [ ] Random Black Patches
- [ ] Random JPEG Quality
- [X] [Random Patch Gaussian](https://github.com/Hriste/AutomaticLP/wiki/Gaussian-Noise) (5/1/20)
- [ ] Random Resize Image
- [X] [Random Rotate](https://github.com/Hriste/AutomaticLP/wiki/Rotate) (5/2/20)

### Try If Background (Color) is Applied
- [ ] Random RBG to Grey
- [ ] Random Adjust Hue
- [ ] Random Adjust Saturation
- [ ] Random Distort Color