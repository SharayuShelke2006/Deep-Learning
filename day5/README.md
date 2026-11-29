1. Why do we need a Loss Function?
In a perceptron, we use the perceptron trick to update weights when a point is incorrectly classified.

But there is a problem:
- We cannot directly use classification accuracy as a loss function.
- Accuracy only tells us whether the prediction is correct or incorrect.
- It does not tell us how far the point is from the decision boundary.
- Also, accuracy is not suitable for gradient descent because it is not differentiable.
Solution: We use a loss function to calculate the error and minimize it.
2. Perceptron Loss Function
The perceptron loss function calculates the error for incorrectly classified data points.

Formula:
\[
L = \max(0,-y_i(w^Tx_i+b))
\]

Where:
- \(y_i\) = Actual class (+1 or -1)
- \(w\) = Weights
- \(x_i\) = Input features
- \(b\) = Bias
- \(w^Tx_i+b\) = Linear output
For multiple data points:
\[
L = \sum_{i=1}^{n}\max(0,-y_i(w^Tx_i+b))
\]

3. How does it work?
There are two cases:

Case 1: Correctly classified point
- If the predicted class is correct, the loss is 0.
- No penalty is given.
Case 2: Incorrectly classified point
- If the predicted class is incorrect, the loss will be greater than 0.
- A penalty is given based on how far the point is on the wrong side of the decision boundary.
4. Example
Suppose:
\[
y_i=+1
\]

\[
w^Tx_i+b=-3
\]

Using the formula:
\[
L=\max(0,-(+1)(-3))
\]

\[
L=\max(0,3)=3
\]

Therefore, the loss is 3 because the point is incorrectly classified.

If the point is correctly classified:
\[
y_i(w^Tx_i+b)>0
\]

Then:
\[
L=0
\]

5. Why do we minimize Loss?
1. Calculate the loss for incorrectly classified points.
2. Calculate gradients using the loss function.
3. Update weights and bias using Gradient Descent.
4. Repeat until the loss becomes minimum.
Main objective: To find the best decision boundary that correctly classifies the data points.
6. Important points to remember
- Perceptron loss is used for binary classification.
- Correctly classified points have zero loss.
- Incorrectly classified points have positive loss.
- It helps in updating weights using gradient descent.
- The target labels are represented as +1 and -1.

Important distinction: The formula above is the perceptron criterion commonly explained in the lecture. It is not the same as Hinge Loss, which uses:
\[
L=\max(0,1-y_i(w^Tx_i+b))
\]

Hinge loss additionally requires a margin of 1, whereas perceptron loss only penalizes misclassified points.