## FannToolExpanded Features

This is a non-exhaustive list of FannToolExpanded features. These include not only added features but also already existing features from the original project.


***

### Detect Functions
There are two detect functions, Optimum Training Algorithm, and Optimum Activation Function.

The Detect Optimum Training Algorithm function will train the supplied dataset for 2'000 Epochs in each of the 5 Training Algorithms:

Fann_Train_Incremental, Batch, Rprop, Quickprop, and Sarprop.

At the end of the training session, the log will output in red which training method had the lowest error rate.

The Detect Optimum Activation Functions will try all combinations of the Activation Functions for the Hidden Nodes and Output nodes. The program will do this by training for 2'000 Epochs sequentially all 13 Activation Functions:

Fann_Linear, Sigmoid, Sigmoid_Stepwise, Sigmoid_Symmetric, Sigmoid_Symmetric_Stepwise, Gaussian, Gaussian_Symmetric, Elliot, Elliot_Symetric, Linear_Piece, Linear_Piece, Symmetric, Sin_Symmetric, and Cos_Symmetric.

Just as in the other detection functions, after trying all combinations, the program will output in the log which combination of Activation Functions had the lowest error rate.