# Run with Sizing & Normalization Errors Fixed
10K image dataset 

## Initial Training to 4379 Steps - Training Loss < 2
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/FixedSizeLoss.png)

Recall is significantly better for most characters (still low for some) precision has gotten worse for some but in general, is pretty good for an initial baseline (esp. given how little training was done)  
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/FixedSize1_Table.png)
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/FixedSize1_CM.png)

Still misses some characters totally - 5 does seem to be the worst for this
![](https://github.com/Hriste/AutomaticLP/blob/master/Documentation/FixedSize1/1WG5087.png)

[More Examples Here](https://github.com/Hriste/AutomaticLP/tree/master/Documentation/FixedSize1)