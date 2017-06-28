
### Score Function
Maps raw input to class scores, for e.g. y = f(x) = Wx + b. W is Weight Vector and b is Bias

### Loss Function
Quantifies difference between predicted class scores and ground truth labels, for e.g. 0.5*(t-y)^2

## Types of Activation Functions
* Perceptron  
  Accepts binary input and outputs binary digit. 

* Linear Neuron  
  Output is Weighted sum of real valued inputs (W*X + b). Output is also real valued.

* Logistic Unit  
  Output is logistic of weighted sum of read valued inputs. Output is real valued and bounded between 0 and 1. Logistic output is interpreted as probability that an example belongs to a class.

* Softmax  
  Output is multinomial logistic of weighted sum of real valued inputs. Output is real valued and bounded between 0 and 1. Sum of all outputs is 1. So, each node output is the probability of an example belonging to that class

## Types of Cost Functions
* Sum of Squared Errors
* Hinge Loss
* Cross Entropy
* L2-SVM Loss