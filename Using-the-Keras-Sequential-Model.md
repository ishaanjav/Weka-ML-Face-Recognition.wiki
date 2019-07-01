*(With some code and Explanations)*

# Steps for training and testing a basic neural network:
 ### 1. [Model Creation]()
 ### 2. [Model Compilation]() 
 ### 3. [Training]()
 ### 4. [Evaluation]()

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
