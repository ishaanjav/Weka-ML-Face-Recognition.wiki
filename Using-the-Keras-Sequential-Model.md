*(With some code and Explanations)*
# Steps for training and testing a basic neural network:

<img align="right" src="https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Neural%20Network%20Diagram.PNG" width="500">

 ### 1. [Model Creation](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Using-the-Keras-Sequential-Model#model-creation)
 ### 2. [Model Compilation](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Using-the-Keras-Sequential-Model#model-compilation) 
 ### 3. [Training](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Using-the-Keras-Sequential-Model#training)
 ### 4. [Evaluation](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Using-the-Keras-Sequential-Model#evaluation)

<br>

## Model Creation

**First, the model must be created by instantiating an object of the Sequential model through its default constructor:** `model = Sequential()`. In the creation process, the density of the model and type of activation function for each layer is defined.

**Sample Code:**
    #Create the Sequential model
    model = Sequential()
    #Add 8 layers to the model with the softmax activation.
    model.add(Dense(8, activation = "softmax", input_dim = 4)) #input_dim is # of feature

 - **Density** - The density is the number of layers in a model.
 - **Activation:** The activation parameter in the Dense() specifies how input from one layer will be processed to give output to the next layer which will then be received as input. 
   - **Examples:** *Common examples of activation functions are -*
     <img src="https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Activation%20Functions.PNG" width="700">
 - **Vanishing Gradient Problem:** Gradient-based activation function methods understand the values of parameters by “learning” how a change in the parameters’ values can affect the neural network’s output. However, if the change in the parameters’ values is very insignificant, then the neural network can’t understand the parameter’s effectively. This is known as the **Vanishing Gradient Problem.** 
   - **Cause** - The cause of this problem is **due to the choice of the activation functions**. Activation functions such as tanh and sigmoid can be considered to “squash” their input into a very limited range when compared to activation functions like ReLU, (the graphs are shown above). While sigmoid has a range of 0 to 1and tanh has a range of -1 to 1, ReLU’s range is from 0 to infinity because it maps x to max(0,x).

_____
## Model Compilation 
**After creating the model, it must be compiled.** In this stage, the type of *loss function* that the neural network will train based off of and the *optimizer method* will be declared. Additionally, other hyperparameters such as the *momentum* and *learning rate* can be specified. 

**Sample Code:**

    #The optimizer being used is Adamax. The learning rate is 0.002. The momentum hasn’t been declared since it has a default value.
    opt = optimizers.Adamax(lr=0.002, beta_1=0.9, beta_2=0.999, epsilon=None, decay=0.0)

    #compile the model with the optimizer, metrics, and loss function of “mean_absolute_error”.
    model.compile(optimizer = opt, loss = "mean_absolute_error", metrics = ['accuracy'])

 - **Optimizer:** The optimizer is a method that is used to minimize the loss function during the training process of a model. 
   - **Examples:** Adam, Adagrad, RMSProp.
   - **Learning Rate:** One of the parameters that can be passed into the optimizer method is the learning rate of the model. *The learning rate specifies how quickly a model is going to update its weights when given new data.*
 - **Loss Function:** While going through iterations of data (aka epochs), the model also works on reducing its loss. There are many ways in which it can calculate its loss for minimizing, one of which is Mean Squared Error (MSE). Some others include Root Mean Squared Error (RMSE) and Mean Absolute Error (MEA).
 <img src="https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Gradient%20Descent.PNG" align="right" width="320">`
 - **Gradient Descent:** Gradient descent is a popular optimization method that can be used for every type of neural network. **It is an optimization algorithm used while training a model and it tweaks its parameters repeatedly to minimize the given loss function to its local minima.** It can be thought of as the process of climbing down to the bottom of the valley (which represents minimizing the loss). The diagram below represents the gradient and the local minima. 

### Importance of Learning Rate in Gradient Descent
<img src="https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Big%20Learning%20Rate.PNG" align="right" width = "160">

<img src="https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Small%20Learning%20Rate.PNG" align="right" width = "160">

The importance of the learning rate in gradient descent is that it determines how big the “steps” are to reaching the minima. **In order for gradient descent to reach the minima, it is imperative to find the right learning rate.** 
 - If the learning rate is too high, then the descent may bounce off the other sides of the convex gradient. 
 - If it’s too low it may take too much time to reach the minima.


<img src="https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Learning%20Rate%20Graph.PNG" align="left" width = "250">
 
<br><br>
**The optimal learning rate is one which is not too high or too low.** It should be able to minimize the loss faster than a slower learning rate, but not be so fast that it cannot efficiently minimize the loss:

<br><br>

_____
## Training
Now that the model has been created, with its multiple layers, and compiled, with the optimizer and loss function, it is time to train the model on the dataset. *The code below just represents an example of how to train the model.*
 
**Sample Code:**

    #The fit method is used to train the model on the data. X_train contains the data values while y_train contains the expected outputs.		
    model.fit(X_train, y_train, epochs = 2500, batch_size = 10, class_weight = None)

 - **Epochs:** The epoch is the **number of iterations** of the dataset that the neural network will train on. The goal of multiple epochs is to minimize the loss of the model. 
 - **Batch Size:** The batch size is the **number of samples per gradient update**. It specifies how many rows to train the model on at a time. A batch size of 1 leads to what is known as stochastic gradient descent.
 - **Class Weight:** Optional dictionary mapping indices (integers) to a weight (floats) used for **weighting the loss function** during training. It can be useful for telling the model to “pay more attention” to certain attributes by giving them a higher weight.

_____
## Evaluation
Finally, the model has been successfully trained on the data. It is now time to feed the model data to test on. In this process, the model does not learn from the testing data, it simply **makes predictions and calculates its testing accuracy** by dividing the number of correctly classified instances by the number of instances. 

**Sample Code:**
    #The evaluate method is use for the model to evaluate itself on the testing data.
    scores = model.evaluate(X_test, y_test)

    #Print the accuracy of the model on the testing data.
    print("\n%s: %.2f%%" % (model.metrics_names[1], scores[1]*100))

_____
## Up Next
### [Using the Keras Sequential Model (with code)](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Using-the-Keras-Sequential-Model)
#### Check out the [Google Doc](https://docs.google.com/document/d/1MPb9NvLHH7HILxdQKbFph6x14ld89SYwnsY7pTAi75U/edit?usp=sharing) for better formatting, colors, images, diagrams, and more.
