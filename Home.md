Welcome to the DAT-9-HW wiki!

# Conway's Comments

Your project seems quite challenging! Although getting a .506 accuracy is certainly a vast improvement from 0.17. 

I am surprised competition opening year and not competition distance was a predictive feature. It certainly seems like the hardest part of this project is narrowing down a feature set and thinking of new features to add. A heatmapping of the feature correlations may help. 

When you mention that the data is seasonal, do you mean that it follows some sort of sinodic curve like what we encountered with the Capital Bikeshare data? I wonder if Sales Month is too broad or too discrete to capture the seasonal variation.

Since we just learned clustering, perhaps running a clustering model will yield some better insights into what features will be predictive. Of course, it could also lead you astray-- altering the number of clusters will probably alter what features are representative of that cluster.

# Mark's Comments

Hey Jamie, I echo Conway's comment about this seeming like a very challenging problem! My main curiosity about your approach is your decision to bin the response/dependent variable. Unless I am misunderstanding, you effectively converted your regression problem into a classification problem. Is this because you specifically wanted to use KNN? It makes sense that bigger bins gives you higher accuracy, but that doesn't really help solve the problem.

Assuming you want to stick with classification models, have you tried using a logistic regression classifier or trees / random forest? I have had really good luck with logistic regression for my classification problem.

One other question, what kind of performance have other kaggle competitors been able to attain? It might be interesting to look at the leaderboard to see how much room for improvement there is.

Good luck! 

P.S. It just occurred to me that, if you hadn't already, you might want to normalize/scale your features if you're using KNN because it treats each variable as though they are all on the same scale.