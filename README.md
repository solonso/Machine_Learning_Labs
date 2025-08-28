## Machine Learning Labs

This repository contains a series of hands-on labs on supervised learning and neural networks. The exercises progress from fundamental optimization and regression methods to decision trees and convolutional neural networks. Each lab implements models from first principles or with PyTorch, supported by visualizations of training behavior and evaluation metrics.

### Lab 1: Gradient Descent for Linear Regression
- Implemented gradient descent from scratch to fit a line to synthetic data
- Update rule derived and applied for weight and bias
- Loss curve plotted across epochs
- Learning rate variation compared
- Convergence paths shown on cost surface

### Lab 2: Linear Regression
- Extended linear regression to closed-form and iterative solutions
- Analytical solution using normal equation
- Gradient descent formulation validated
- Plot of regression line against true data
- Residual error visualization

### Lab 3: Logistic Regression
- Formulated logistic regression for binary classification
- Sigmoid activation applied to linear model
- Loss and accuracy tracked during training
- Visualization of class separation
- Comparison of predicted vs. true labels

### Lab 4: Evaluation Metrics
- Compared classification metrics on sample tasks
- Confusion matrix visualized
- Precision-recall curve plotted
- ROC-AUC curve evaluated
- Trade-offs between metrics explained

### Lab 5: Fully Connected Neural Network 1
- Constructed a feedforward network in PyTorch with one hidden layer
- Forward and backward passes coded in PyTorch
- Cross-entropy loss and SGD optimization
- Training and validation curves plotted
- Activation functions tested

### Lab 6: Fully Connected Neural Network 2
- Extended network to deeper architecture with multiple hidden layers
- Multi-layer structure implemented in PyTorch
- Regularization with dropout applied
- Loss and accuracy monitored
- Comparison of shallow vs. deep networks

### Lab 7: Decision Trees
- Applied decision trees to structured data for classification
- Tree construction with Gini/entropy criteria
- Depth parameter tuned for over/underfitting
- Graphical tree structure shown
- Decision boundaries visualized

## Repository Structure
```
├── Lab01_Gradient_Descent.ipynb
├── Lab02_Linear_Regression.ipynb
├── Lab03_Logistic_Regression.ipynb
├── Lab04_Evaluation_Metrics.ipynb
├── Lab05_FCN1_PyTorch.ipynb
├── Lab06_FCN2_PyTorch.ipynb
└── Lab07_Decision_Trees.ipynb
```
Each notebook contains the implementation, code, and plots generated during training and evaluation.