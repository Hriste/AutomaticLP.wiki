# Bits & Pieces
- [ ] Clean up comments in LPGenerator.py
- [ ] Rename ScriptForBash.py to something more logical
- [ ] Move bash start up still in jupyter notebook to startUpScript

# Training
This isn't all exhaustive but is some of the things I want to work with to improve training
- [ ] Try reducing class imbalance for training (we have a lot more numbers than letters)  
- [ ] Make sure the configuration is set up to shuffle dataset (since we're sorted alphabetically otherwise) 
- [ ] Try a different optimizer
- [ ] Increase / Decrease Batch Size (large batch size can reduce generality)
- [ ] Increase / Decrease Learning Rate (low learning rate causes slow convergence, high learning rate decreases loss quickly in the beginning but can have a hard time finding a good solution)
- [ ] Evaluate training performance with different sized anchor boxes
- [ ] Add LP Background to generated images

# Data Augmentation
These need pipeline development & training

- [ ] Motion Blurring
- [ ] Compression (JPEG) 
- [ ] Gaussian Noise 