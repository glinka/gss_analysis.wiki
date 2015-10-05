**Analysis of General Social Survey (GSS) data**

-------------------------
Background
-------------------------

The GSS is a near-annual survey of U.S. adults. It addresses basic demographic information such as sex and race, but also includes questions targeted at understanding Americans' changing culture, such as hours spent on the internet and whether or not the respondent believes in evolution. Our goal is to uncover hidden correlations within this dataset to shed new light on our cultural tendencies and to suggest areas for future investigation.

-------------------------
Exploratory analysis
-------------------------

To better understand the dataset, basic histograms were created. Additionally, PCA was performed on the four non-categorical variables.

********************
Dataset histograms
********************

We start by examining the makeup of the surveyed group in terms of sex and age as depicted in the histogram below. Both follow similar distributions, although females are over-represented.

[[figs/age-sex-hist.png]]

Next, we looked at average income as a function of education, here represented by the respondent's highest attained degree.

[[figs/avg-income-by-degree.png]]

********************
PCA
********************

Here we performed a principal component analysis on the variables {age, income, hours worked per week, age of first wedding}. To visualize the results, we projected this data onto the first two components and colored by sex and highest attained degree.

[[figs/pc1-pc2-sex.png]]

[[figs/pc1-pc2-deg.png]]
