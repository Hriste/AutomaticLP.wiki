# Architecture / Model Comparison Summary

In general Faster RCNN has better performance than SSD. With a couple of exceptions, there's not a significant difference between the different Faster RCNN models. 

## SSD 
The biggest problem with the SSD Architecture is that for both [SSD Inception v2](https://github.com/Hriste/AutomaticLP/wiki/SSD-Inception-v2) & [SSD Mobilenet](https://github.com/Hriste/AutomaticLP/wiki/Fixed-Sizing-Issues---10K), while the precision is quite high the recall is quite poor. Inception is even worse than Mobilenet with some characters having 0 detections (this could be due to less training for Inception even given the low training loss).

## Faster RCNN
There are 6 different models for the Faster RCNN architecture  
1. [Faster RCNN Inception v2](https://github.com/Hriste/AutomaticLP/wiki/Faster-RCNN-Inception)
2. [Faster RCNN Resnet 101](https://github.com/Hriste/AutomaticLP/wiki/Faster-RCNN-Resnet-101)
3. [Faster RCNN Resnet 50](https://github.com/Hriste/AutomaticLP/wiki/Faster-RCNN-Resnet-50)
4. Faster RCNN Inception Resnet
5. Faster RCNN NAS
6. RFCN Resnet 101

The first three have pretty great performance. The Resnet models perform marginally better than Inception with Resnet 50 being very slightly better. RFCN performs about as well as Resnet 101. These slight differences could be explained by any marginal factor such as the order the training samples were shuffled - so I wouldn't discount the potential of any of these 4 based on the results of this comparison.

Faster RCNN Inception Resnet & Faster RCNN NAS had great performance from the perspective of training loss. Faster RCNN NAS was extremely slow with about 3 seconds per training step, luckily for this dataset it converged to a training loss < 2 in very few steps - evaluation, however, was a different story given that there were 4k test images back of the envelope calculations it would take 6 hours for evaluation. Faster RCNN Inception Resnet was about a 3x faster so about 1 second per training step - and estimated 2 hours for evaluation. (I didn't run either of these through evaluation due to the time and some file difficulties with github). Given that the other models perform well without the time sacrifice of these 2 I have a strong preference of not using these given the other options continue to work well as we move into augmentation (or running these against a smaller dataset if they are going to be used). 

## Conclusion
Moving forward I'm planning on switching to a Faster RCNN architecture. Moving towards data augmentation problems I think it's prudent to periodically reevaluate the different architectures.