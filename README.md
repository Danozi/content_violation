Jigsaw Agile Community Rules Classification
Overview
This project focuses on building a model to determine whether a comment violates subreddit-specific rules (0 = complies, 1 = violates). Three fine-tuning approaches were applied to a decoder-based model. Each part of the project used the Kaggle Jigsaw dataset and logged experiments to Weights & Biases (W&B).
Data and Splits
Dataset Information
Source: Kaggle Competition Data
Files Used:
•	train.csv – Used to create the training and validation splits
•	test.csv - Used for the final inference and Kaggle submission

The data was divided into training (80%), validation (10%), and test (10%) sets. Inference was also performed on a held-out test split.
Model and Training Overview
All models used the 'google/gemma-2-2b' backbone with LoRA fine-tuning via the PEFT library. Quantization to 4-bit was applied to reduce memory requirements.  The model was accessed via HuggingFace.
In this setup, a binary classification head was added to the base decoder. The model was trained to output 0 or 1, representing ‘complies’ or ‘violates’ respectively. A decision threshold was optimized on the validation set to maximize the F1-score, achieving an optimal threshold around 0.292. A custom evaluation pipeline was implemented to compute the F1 score. This approach produced balanced precision and recall, resulting in a strong F1 score.
Results Summary
The table below summarizes the main evc
Evaluation results for each setup:
Setup	Validation	Test
Classification head	F1 = 0.780 	F1 = 0.77

W&B Project Links
https://wandb.ai/ozidan-utd/jigsaw_binary2025?nw=nwuserozidan

