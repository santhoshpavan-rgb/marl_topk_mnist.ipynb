# marl_topk_mnist.ipynb:
OVERVIEW:
This project explores a novel application of Multi-Agent Reinforcement Learning (MARL) in computer vision.
Instead of processing the entire image, multiple agents collaboratively learn to select the most informative patches that contribute to accurate image classification.

We apply this approach on the MNIST dataset, where agents decide where to focus using reinforcement learning.

PROBLEM STATEMENT:

Traditional image classification models process full images, which can be computationally expensive and may include irrelevant information.

GOAL:
Train multiple agents to select only the most important K patches from an image, improving efficiency while maintaining accuracy.

KEY IDEA:
*Each image is divided into multiple patches
*Each patch is treated as an agent
*Agents share a common policy network
*Each agent decides whether its patch is important
*A Top-K constraint selects the best K patches
*The selected patches are used for classification

MULTI AGENT SETUP:
Agents: Image patches
Environment: MNIST image grid
Action: Select or ignore patch
Policy: Shared neural network

 LEARNING ALGORITHM:
Policy Gradient Method: REINFORCE
Reward based on:
Classification accuracy
Efficient patch selection
