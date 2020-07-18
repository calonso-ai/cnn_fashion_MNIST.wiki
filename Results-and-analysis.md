This project is about the design and creation of two deep learning models, which goal is classifying fashion MNIST data. 

First created model consists in a deep convolutional neural network featured with:

-Two convolution layers of 32 and 64 kernels, size 3x3 and stride 1, both with ReLU activation.

-A maxpooling layer with a kernel size (2x2) and stride 2.

-A dropout layer (with probability equal to 0.25).

-A flatten layer.

-A dense layer of 128 neurons with reluctance activation.

-A dropout layer (with probability equal to 0.5).

-A dense layer with softmax activation.

Below graph represents train and test set accuracy evolution after 12 epochs.

![Accuracy evolution](https://user-images.githubusercontent.com/42323322/87850839-8740cb00-c8f3-11ea-9d0d-c2349ed702cd.png)