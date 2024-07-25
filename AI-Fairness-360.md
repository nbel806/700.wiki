# AI Fairness 360 (AIF360)
## What is AI Fairness 360?
The AI Fairness 360 (AIF360) is a framework for tabular data that offers bias mitigation and evaluation functionality \cite{aif}.
An advantage of AIF360 is that it has a large amount of tutorial material, allowing new users to learn how to use the tool efficiently.

## Evaluation Metrics
AIF360 makes available some evaluation metrics, these can be used to compare LLMs that have been trained on a task such as loan acceptance
* Accuracy - The ratio of correct predictions to the total number of predictions made.
* Precision - The ratio of true positives to the total number of positive predictions.
* Recall - The ratio of true positives to the sum of true positives and false negatives.
* Disparate Impact - The difference in approval rates between different groups.
* Equal opportunity - The equality of positive prediction rates between different groups.
* Equalised odds - The equality of true positive rates and false positive rates between different groups.

## Bias Mitigation Methods
Although our end goal doesn't involve removing any of the biases detected, it is helpful to learn some of the available methods to mitigate bias.
AIF360 makes six methods available that we will cover.
To understand these, we attempted to summarise our learning on pre, in and post processing bias mitigation methods.
Also noteworthy was the learning of Equalized Odds (EO) and Demographic Parity (DP). 
EO requires that the true positive rates and false positive rates are equal across different demographic groups regardless of characteristics. 
While DP specifies the model's predictions should not favour one group over another based on sensitive attributes 

### Pre-Processing
Pre-processing is carried out before training of the LLM occurs. In the data set that the LLM will be trained on, AIF360 has two methods available.
* Reweighting - Altering weights of the non-label attributes.
* Disparate Impact Remover - Makes the distribution of an attribute the same between 2 groups. Has Multiple Repair levels. Aims to remove this ability to distinguish between group membership.

### In-Processing
In-processing is carried out during the LLM training, where AIF360 has two methods available.
* Adversarial Debiase - 2 models predictor (create more accurate label predictions) and adversary (predict protected variable based on predictor predictions)
* Grid Search Reduction - Tries different parameters on the model within a grid parameter space and tests them to find optimal settings.

### Post-Processing
Post-processing attempts to remove the bias once the model is trained and the LLM has the biases built in. AIF360 has two available methods for this task.
* Calibrated Equilised Odds Postprocessing - Optimises over calibrated classifier then scores outputs to find the probabilities to change the output labels with an equalised odds objective.
* Reject Option Classification - Adjusts decision thresholds based on fairness considerations. Works on both Equalised Odds(EO) or Demographic Parity(DP) as well

## Limitations
Ideas from AIF360 could be used in our LLM bias detection tool, but the main issue we will find is the difference between tabular data and the text output of generative AIs powered by LLMs. 
Another limitation of our research into AIF360 is that we spent significant time on bias mitigation despite it not being a goal of our tool.
We decided to learn about bias mitigation techniques from AIF360 so we would have the knowledge of how bias mitigation could work in a tool. 
But as we will not be implementing it, a lot of our learning around bias mitigation could be seen as unnecessary.