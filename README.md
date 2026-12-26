This [data set](https://texaspolitics.utexas.edu/polling-data-archive) [October 2026 data converted from a feather file to a .csv] is a collection of polling completed by YouGov of 1,253 Texas voters in the lead up to the 2026 midterm elections. The data was collected between September 25th and October 5th. YouGov, a data analytics company, collected a variety of data points, including political and socioeconomic stances, as well as demographic information. We are investigating whether Texans’ views on contemporary political issues can predict the outcome of the 2026 senate election. Accounting for demographics like family income, race, age, and education levels, can views on the economy and data centers predict the probability of an individual voting for Democratic Texas Senate candidate James Talarico?

In our analysis, we constructed a multiple logistic regression model with the binary response variable measuring the probability of an individual voting for Talarico. Success is when pollers voted for Talarico, and Failure is a vote to someone other than Talarico, such as Republican candidate Ken Paxton, or an undecided vote. We split the data 1:5 testing and training. The training dataset was further split into five reproducible folds, each containing 4/5 of the data. We applied automated stepwise selection with an AUC discriminator, with potential variables focusing 
on trending political issues in 2026 like data centers and the local economy, and demographics like gender, race, and education level. We also included presidential vote in 2024 as a proxy for political party membership. 

From our repeated models, we identified 2024 presidential vote, perspective on the local economy, and perspective on the voter's finances as the most powerful predictors of senate vote. The model achieved an out-of-sample ROC-AUC of 0.927 on the holdout set, indicating very strong discriminative ability: given a randomly selected Talarico voter and a non-Talarico voter, the model correctly assigns a higher predicted probability to the Talarico voter 92.7% of the time.

Our full report can be found in `final_project.pdf.` If you clone the entire repository and then hit render on `final_project.qmd,` it will fully generate an identical pdf as well. 

Figure 1 highlights the two key qualities of a strong predictor:

1) It must divide voters along party lines. Although data centers are a hot political issue, they were unpopular across all voter groups and did not sway intended vote choice toward Talarico.

2) It must have sufficient variation in responses to carry statistical power. On the data center question, so many respondents chose the same option that the remaining categories were too small to influence the model, even where a sharper split existed.

By contrast, a strong predictor like the economy question is both polarizing and well-distributed, allowing it to clearly distinguish between the two choices.

![Exploratory graph showing proportion of talarico voters for different issues](eda.png)

Figure 2 shows our final AUC curve, with our best Youden's index discriminant labeled at $\pi$ = 0.45. 
![graph showing roc curve with specificty, sensitivity coords](roc.png)
