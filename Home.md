Welcome to the DAT-9-HW wiki!

# Conway's Comments

Your project seems quite challenging! Although getting a .506 accuracy is certainly a vast improvement from 0.17. 

I am surprised competition opening year and not competition distance was a predictive feature. It certainly seems like the hardest part of this project is narrowing down a feature set and thinking of new features to add. A heatmapping of the feature correlations may help. 

When you mention that the data is seasonal, do you mean that it follows some sort of sinodic curve like what we encountered with the Capital Bikeshare data? I wonder if Sales Month is too broad or too discrete to capture the seasonal variation.

Since we just learned clustering, perhaps running a clustering model will yield some better insights into what features will be predictive. Of course, it could also lead you astray-- altering the number of clusters will probably alter what features are representative of that cluster.

