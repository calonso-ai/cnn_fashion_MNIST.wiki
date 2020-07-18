This project is about the design and creation of two deep learning models, which goal is classifying fashion MNIST data. 

First created model consists in a deep convolutional neural network featured with:

* Two convolution layers of 32 and 64 kernels, size 3x3 and stride 1, both with ReLU activation.
* A maxpooling layer with a kernel size (2x2) and stride 2.
* A dropout layer (with probability equal to 0.25).
* A flatten layer.
* A dense layer of 128 neurons with reluctance activation.
* A dropout layer (with probability equal to 0.5).
* A dense layer with softmax activation.

Below graphs represent train and test set accuracy and loss function evolution after 12 epochs.

![Accuracy evolution](https://user-images.githubusercontent.com/42323322/87850839-8740cb00-c8f3-11ea-9d0d-c2349ed702cd.png)

> ![Loss function](https://user-images.githubusercontent.com/42323322/87851237-0b488200-c8f7-11ea-8199-33e736a4e885.png)

Second created model consists in a deep convolutional network based on VGG architecture:

* First: CONV (32 kernels of size 3x3 and stride 1) => RELU => CONV => RELU => POOL (2x2, stride 2). After the activation layers we will add Batch Normalization (chanDim = -1) and after the pooling layer we will add a dropout = 0.25.
* Second: Same as the first part, but doubling the number of "feature maps" or kernels in the convolutional layers.
* Third: FC (Fully connected of 512 neurons) => RELU. Add Batch Normalization and Dropout = 0.5.
* Fourth: Finally we add the classifier (softmax with the corresponding number of outputs). 

Below graphs represent train and test set accuracy and loss function evolution after 12 epochs for model based on VGG.

![3](https://user-images.githubusercontent.com/42323322/87851317-e0aaf900-c8f7-11ea-99d8-390ff84e8a88.png)

> ![4](https://user-images.githubusercontent.com/42323322/87851319-e43e8000-c8f7-11ea-904a-67864dc1e6e6.png)


To close analysis chapter, given the size of the dataset, we use test set both to validate and to evaluate
the model. In the evaluation phase, we observe that for the **deep cnn model** we obtain an **accuracy of 91.62%**,
while for the **mini-VGG model** we get **93.10% accuracy**. We can affirm that the mini-VGG model classification ability is higher than deep cnn model, therefore, the model will have higher predictive ability.

In the case of the error, we observe in the graph "Loss mini-VGG", that lower values are reached before than in the model
deep cnn. As it is already known, a lower value of the loss parameter is associated with a better predictive ability of the
model, as the value of "categorical cross entropy" is lower.