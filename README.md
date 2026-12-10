# Naveen_Reddy_AI_For_Business_Portfolio
Applied AI for Business Learning Portfolio – Hands-On Projects

Naveen Kumar Reddy Mudimelapu<br>
Southwest Baptist University | Applied AI: Sol Bus & Tech (CIS-5523-HYB2C) | Fall 2026<br> 
Reflection section<br> 
What I learned across all modules<br>
This course took me through the full machine learning workflow, from framing a problem and preparing data to training, tuning, evaluating and explaining a model. In Project 1 I worked through an end-to-end regression project on California housing data, where a decision tree with zero training error but a large validation error showed me why crossvalidation is essential for spotting overfitting. Project 2 taught me that accuracy alone can mislead: my MNIST "digit 3" detector reached about 95.8% cross-validated accuracy, but its recall was only 65.5%, so precision, recall, F1, ROC-AUC and the confusion matrix told the real story. In Project 3, feature scaling lifted a linear SVM on the Wine dataset from about 91% to 97.7% cross-validated accuracy, and a tuned RBF-kernel SVM reached 97.8% on the test set. Project 4 showed how a single decision tree (85.95% on the moons dataset) can be beaten by a majority vote of 1,000 small trees (87.30%), which is the core idea behind random forests. Project 5 showed that PCA is a trade-off: it sped up an SGD classifier and slightly improved its accuracy, but slowed down and weakened a random forest. In Project 6 I built a Keras neural network for MNIST, used a learning-rate finder to choose the learning rate, and reached about 98% test accuracy. Project 7 brought everything together in an NLP spam filter that scored 98.65% test accuracy, caught 90.6% of spam and wrongly flagged only 1 of 966 legitimate messages.<br>
Skills I developed<br>
Data preprocessing: imputation, standardization, feature engineering, stratified train/test splits, tokenization, stopword removal and Bag-of-Words vectorization<br>
Model building: linear and logistic models, SGD, SVMs (linear and RBF kernels), decision trees, ensembles and random forests, and dense neural networks in TensorFlow/Keras<br>
Model tuning: GridSearchCV, RandomizedSearchCV, cross-validation, learning-rate search, and early-stopping style monitoring of validation loss<br>
Evaluation: confusion matrices, precision/recall/F1, ROC-AUC, and comparing results against simple baselines such as always predicting the majority class<br> Dimensionality reduction and visualization: PCA, t-SNE and related manifold methods, decision-boundary plots, tree diagrams, learning curves and Matplotlib/Seaborn charts<br> 
Tools: Python, scikit-learn, TensorFlow/Keras, NLTK, pandas, NumPy, Jupyter and Google Colab<br> 
How these projects prepare me for real-world ML tasks<br> 
Real business problems rarely come with clean data or a single "right" metric. These projects trained me to start with a baseline, choose metrics that match the business cost of errors (for example, missed spam versus blocked legitimate messages), use pipelines so the same preprocessing is applied to training and new data, tune hyperparameters with crossvalidation instead of guessing, and explain results in plain language to non-technical stakeholders. I can now take a dataset, build and compare several models, and justify which one should be deployed and why.<br> 
AI Statement<br> I used generative AI assistants, including Claude, as a learning and productivity aid during this course. I used them to explain concepts from the textbook, help debug errors and library-version warnings in my notebooks, suggest clearer wording for the written answers and interpretations, and help organize this portfolio and README. I ran every notebook myself, checked the code and outputs, and verified that the reported results come from my own runs. All final submissions reflect my own understanding, and I take full responsibility for their content.<br>

Projects completed in this course:<br> Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br> 
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br> 
Project 7 Chapter 16: Natural Language Processing<br> 
Link to the Project Notebooks:<br>
Link to Project on Google<br>(https://drive.google.com/drive/folders/1cwJxZznAv68xk5zFKw8C1_WjWZ_7sTek?usp=sharing)

