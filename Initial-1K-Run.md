Run with 1k generated images (600 training, 400 test) ran about 10,000 steps (approx 1.5 hour run time).  
Poor performance - Training loss seems to stagnate and fluctuate between 7-4 after an initial sharp decline. 
![](https://raw.githubusercontent.com/Hriste/AutomaticLP/original1k/Screenshot%20from%202020-04-04%2021-31-39.png)
  
Played with a number of different evaluation methods (still trying to determine which one (or which combination)) gives me the most useful metrics - or would allow me to produce more useful metrics. Below are screen captures of sample plate images run against the trained network, note performance is non-existent or very poor. And output of the trained network confusion matrix. Because these are experimental at this point they were run on my local machine against a different test dataset (same size).
![](https://raw.githubusercontent.com/Hriste/AutomaticLP/original1k/Screenshot%20from%202020-04-05%2013-40-21.png)  
![](https://raw.githubusercontent.com/Hriste/AutomaticLP/original1k/Screenshot%20from%202020-04-05%2013-40-40.png)  

[pipeline config HERE](https://github.com/Hriste/AutomaticLP/blob/original1k/trainingOutput/pipeline.config)  
[Jupyter Lab Training Run Export HERE](https://github.com/Hriste/AutomaticLP/blob/original1k/GPUTraining.html)