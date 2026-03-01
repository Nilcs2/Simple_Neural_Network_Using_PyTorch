# First Steps in PyTorch: Delivery Time Prediction

## Project Overview
As part of my transition into AI/ML Engineering, I am expanding my toolkit from standard Python/NumPy into industry-standard Deep Learning frameworks. This project is a foundational exercise in **PyTorch**, building a simple Neural Network to predict delivery times based on distance.

While the data is simple, the purpose of this project is to master the core mechanics of PyTorch, including Tensors, the Autograd system, and the training loop architecture.

## Core PyTorch Mechanics Explored
* **Tensor Manipulation:** Translating raw data into `torch.float32` tensors for model ingestion.
* **The `nn.Module` API:** Building a single-neuron linear network using `nn.Sequential(nn.Linear(1, 1))`.
* **The Training Loop:** Manually orchestrating the forward pass, loss calculation (`nn.MSELoss`), backward pass (`loss.backward()`), and optimizer stepping (`optim.SGD`).
* **Inference Mode:** Utilizing context managers (`with torch.no_grad():`) to safely detach from the computational graph for memory-efficient predictions.

## Visualizing the Model's Learning
After 500 epochs of training using Stochastic Gradient Descent, the model successfully converged, finding the line of best fit for the dataset.

![Actual vs Predicted](actual_vs_predicted.png)

## How to Run Locally
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the Jupyter Notebook: `jupyter notebook Simple_nn_pytorch.ipynb`

---
*Author: Nilesh Singh | Master's Student, Computer Engineering at SDSU*