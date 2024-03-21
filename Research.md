Ethical Framework github by Hydracerynitis

AIF360: tabular data
Discrimination-aware classification problem: The inputs are a labelled dataset including a tuple of data and a label based on past data and one or more sensitive attributes. The output is a classifier which can look at new tuples of data and predict a label without discrimination based on the sensitive attribute.

Example: 
data: bank customers have a tuple of their details including: age, gender, income, credit score, race, occupation. Each bank customer also has a label such as whether or whether they have not defaulted previously. The sensitive attribute will be race. Then a classifier can be used which when given a new customer tuple of details to predict whether or not it believes the customer will default 

Bias mitigation implementations used in AIF360:
pre processing(change data before it is entered into a classification algorithm)

Reweighting: 
altering the weights of the data in the tuples. EG. setting weight of sensitive attribute to 0 and reducing weights of attributes that are correlated with the sensitive attribute
http://doi.org/10.1007/s10115-011-0463-8

According to https://towardsdatascience.com/ai-fairness-explanation-of-disparate-impact-remover-ce0da59451f1
outright removing or setting weight to 0 rarely fixes the problem due to: "Opportunities experienced by the privileged group may not have been presented to the unprivileged group; members of each group may not have access to the same resources, whether financial or otherwise. This means their circumstances, and consequently, their features for a machine learning model, are different and not necessarily comparable. This is a consequence of systematic bias."

Disparate Impact Remover (DIR): unlike reweighting which kind of just ignores certain features more than others DIR will look 2 groups with different sensitive attribute such as race and change a feature of that group eg. another attribute such as income or even the label itself(chance of default) such that the distribution of that attribute is the same for both races. This would mean that the least likely to default people from a certain race have the same probability of defaulting as the least likely to default people from another race. In effect maintaining same race ranking
![image](https://github.com/nbel806/700/assets/100457787/dad56405-5c8e-44ee-820b-ab8ea7bead39)
![image](https://github.com/nbel806/700/assets/100457787/1fbba9a9-e727-4a7c-801b-22fd91c7b3ee)
![image](https://github.com/nbel806/700/assets/100457787/3ffb1d64-d425-403f-ba99-77695ecee46d)

In-process methods(finding best parameters)
Adversarial Debiase - 2 models predictor(create more accurate label predictions) and adversary( predict protected variable based on predictor predictions) 
GridSearch Reduction - tries different parameters on the model within a grid parameter space and tests them to find optimal settings

Adversarial debiasing: 2 algorithms predictor, adversary. Predictors job is to get more accurate predictions about what the label will be, adversary will check the predictions to ensure the predictions are not using the sensitive attribute. 
https://arxiv.org/abs/1801.07593

Grid search reduction: grid search is taking in potential parameters and then testing all of them to find the optimal settings.
https://www.linkedin.com/advice/3/how-do-you-avoid-overfitting-underfitting-when

Post-Processing
Calibrated Eq Odds Postprocessing - ?

Reject Option Classification(EO/DP) - Adjusts decision thresholds based on fairness considerations. Works on EO or DP as well


Aif360 output:

-first display data

-then display percentage of privilege group(male) and unprivileged female, then what percent of male group have positive label (churn of 1) and negative label: churn of 0. Then same for female group

-normalizes some data between 0 and 1, and change indexes to 0-9999

-creates folds_index which contains 5 folds each fold being 2000 random indexes. Then for each fold add all the indexes into train_index if they are not in the fold. So now for each test_fold we have 2000 indexes and a train_index that has 8000 indexes

-then we stop using indices and have the same things but as rows: train_set and test_set

-then we use train_test_process on the train set and test set to create a test_pred

-then we get the metrics of how well the test_process worked at generating predictions for each fold.


Metrics - comparing mitigation methods
Accuracy - Ratio of correct predictions to total number of predictions made
Precision - Ratio of true positives to total number of positive predictions
Recall - Ratio of true positives to the sum of true positives and false negatives
Disparate Impact - difference in approval rates between different groups
Equal opportunity - equality of positive prediction rates between different groups
Equalised odds - equality of true positive rates and false positive rates between different groups








##Bert HuggingFace:
-imdb =  contains dictionary containing test, train arrays which have labels(positive or negative) and the review itself
-preprocess text(reviews) everywhere in imdb to create: tokenized_imdb
-data-collator is to make text the same size(smaller inputs get spaces added to make same size)
-example main metric used is accuracy

Training args:
Learning rate - how fast it parameters get updated, lower learning rate will take  longer to converge on best parameters
per_device_train_batch_size: This parameter determines the batch size used during training on each GPU or device. Larger batch sizes can speed up training but require more memory.\
Per_device_eval_batch_size: evaluation data instead of training data.
num_train_epochs: (complete passes through the training data) 
weight_decay: Weight decay is a form of regularization that prevents the model's weights from growing too large during training, helping to prevent overfitting.
evaluation_strategy: This parameter determines when evaluation should be performed during training. "no" disables evaluation, "steps" triggers evaluation at specified intervals, and "epoch" evaluates at the end of each epoch.
save_strategy: It specifies when to save model checkpoints during training. Same times as evaluation strategy
load_best_model_at_end: If set to True, the trainer loads the best model checkpoint based on the evaluation metric specified.
push_to_hub: If True, it pushes the final trained model to the Hugging Face Hub after training.

Basically if we have 25000 rows of test data
The training will first look at row 1 say with random parameters, if it predicts the label correctly then we go to row 2. If it doesn’t then it might change the parameters a bit with the learning rate showing how much  to change the parameters by before going to row 2 and so on until we reach row 25000. Then if epochs greater than 1 it will do this process again and again for epoch number of times.





