# The Different Branches
**[Very Useful Diagram](https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Machine%20Learning%20Branches.png)**
## Supervised Learning:
The model is **trained with label data**. This means that in addition to receiving features/attributes from the data, the model **also receives the expected output**. Then, when given new data the model can output its prediction. 
- **Branches:** 
    - **Classification:** Given data with labels of the class, the model trains to classify new data. ***The outputs are discrete values.*** 
        - **Examples:** Given 5 pictures of 5 students each along with their name, classify a new picture of a student. 
        - **Common Algorithms:**
            - [K Nearest Neighbors (KNN)](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Common-ML-Algorithms#k-nearest-neighbors) 
            - [Naive Bayes (NB)](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Common-ML-Algorithms#naive-bayes) 
            - [Support Vector Classifier (SVC)](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Common-ML-Algorithms#support-vector-classifier-svc) 
            - [Decision Trees (DT)](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Common-ML-Algorithms#decision-trees) 
            - Random Forests
            - [Logistic Regression (aka Logit Function/Sigmoid)](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Common-ML-Algorithms#logistic-regression)

    - **Regression:** The model is given data with the expected outputs and trains on the data to predict output for new data. ***The outputs are continuous values.***
        - **Examples:** Given data of bitcoin market share, trade volume, etc… and price, predict the price for new data. 
        - **Common Algorithms:** 
            - Linear Regression 
            - Polynomial Regression 
            - Support Vector Regression (SVR) 
            - K Nearest Neighbors Regression (KNNR) 

- **Purpose:** Supervised learning is used for training a model on data that contains the target values of the attributes. It can be used for predicting house price values given relevant data or for classifying plants. 

## Unsupervised Learning: 
The model is **trained with unlabeled data**. What this means is that it is **not told the class of the data or the expected values**. It has to determine on its own what to output. 
 
- **Branches:** 
    - **Clustering:** The model discovers inherent groupings in the data on its own. 
        - **Example:** Given 25 pictures with 1 student in each of them, match the face in a new picture with a face group from the 25 pictures. The model is not told how many faces there are or which faces are similar. 

    - **Association:** The model discovers rules that describe large portions of data, such as people that buy X also tend to buy Y. 

- **Purpose:** Unsupervised Learning is used on large data sets where it is very time-consuming for a human to go through and label the data for the model to learn from. Instead, the model predicts the values.


## Reinforcement Learning: 
- Aims at **using observations from training to maximize the reward while minimizing the risk.** The model learns from its experiences to explore a full range of possible states that it uses to make optimal decisions: 
- **Applications:** Used for training bots that play games. The model studies the possible moves that it can make and uses its past experience to determine which move will generate the highest reward.
_____
## Useful Image:
[<img align="center" src="https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Machine%20Learning%20Branches.png" width="750">](https://github.com/ishaanjav/Images-for-my-Other-Repostiories/blob/master/Weka%20ML%20Wiki/Machine%20Learning%20Branches.png)
_____
## Up Next
### [Common Machine Learning Classification Algorithms](https://github.com/ishaanjav/Weka-ML-Face-Recognition/wiki/Common-ML-Algorithms)

#### Check out the [Google Doc](https://docs.google.com/document/d/1MPb9NvLHH7HILxdQKbFph6x14ld89SYwnsY7pTAi75U/edit?usp=sharing) for better formatting, colors, images, diagrams, and more.