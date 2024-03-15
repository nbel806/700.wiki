Welcome to the 700 wiki!

Ethical Framework github by Hydracerynitis

AIF360: tabular data
Discrimination-aware classification problem: The inputs are a labelled dataset including a tuple of data and a label based on past data and one or more sensitive attributes
output: a classifier which can look at new tuples of data and predict a label without discrimination based on the sensitive attribute.
Example: 
data: bank customers have a tuple of their details including: age, gender, income, credit score, race, occupation. Each bank customer also has a label such as whether or whether they have not defaulted previously. The sensitive attribute will be race

Then a classifier can be used which when given a new customer tuple of details to predict whether or not it believes the customer will default 
