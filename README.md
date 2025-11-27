# Cost-Function-Loss-Function-and-Gradient-Descent-
A python notebook to calculte the basics of how AI systems learn using cost functions, loss functions and gradient descent
# Understanding Loss, Cost & Gradient Descent — A Beginner-Friendly Python Notebook

## Overview
This project contains a beginner-friendly notebook that explains:

- Loss function  
- Cost function  
- Gradients  
- Gradient descent  
- Linear regression learning  

Everything is explained for non-math beginners using intuition, visuals, and clean code.

## Learning Objectives
By the end, learners understand:

- Prediction function: $\hat{y} = wx + b$  
- Loss vs Cost  
- Derivatives  
- Gradient descent update mechanisms  

## 📁 Notebook Structure
- Part 1: Fully guided example  
- Part 2: Practice section  
- Includes dummy dataset and visualizations  

## Key Formulas

### Loss (single example)
$$
\text{loss}^{(i)} = \frac12(\hat{y}^{(i)} - y^{(i)})^2
$$

### Cost (all examples)
$$
J(w,b)=\frac{1}{m}\sum_{i=1}^{m}\frac12(\hat{y}^{(i)} - y^{(i)})^2
$$

### Gradients
$$
\frac{\partial J}{\partial w} = \frac{1}{m}\sum(\hat{y}-y)x
$$

$$
\frac{\partial J}{\partial b} = \frac{1}{m}\sum(\hat{y}-y)
$$

### Gradient Descent
$$w := w - \alpha\frac{\partial J}{\partial w}$$  
$$b := b - \alpha\frac{\partial J}{\partial b}$$

##  Practice Section
Includes:

- Implementing cost function  
- Implementing gradients  
- Implementing gradient descent  
- Training on custom data  

## Running the Notebook
Open in **Google Colab** or any Jupyter environment.

## Contact
@hackrlife: X
dev@hackrlife.com
Open for collaboration, teaching use, and extensions.

