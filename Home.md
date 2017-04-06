# LINEAR REGRESSION- Least Square and Correlation  
# Introduction  
The scope of this project deals with Least-Squares Linear Regression model, applied on the data set containing details of 420 cars from the models introduced in the year 2004. A Linear regression method attempts to model the relationship between two variables by fitting a linear equation to the observed data. One variable is considered to be an independent variable, and the other is considered to be a dependent variable. The most common method for fitting a regression line is the method of least-squares. This method calculates the best-fitting line for the observed data by minimizing the sum of the squares of the vertical deviations from each data point to the line. Because the deviations are first squared and then summed, there are no cancellations between positive and negative values.
In our analysis we model the relationship between the engine size and average mileage. A linear regression line has an equation of the form Y = a + bX, where X is the independent variable and Y is the dependent variable. The slope of the line is b, and a is the intercept (the value of y when x = 0). From the available data set, Engine Size is considered as X and the Mileage in city & highway is averaged to be considered as Y. The computation was carried out using the python script submitted in the Grid via gLite Middleware System.  
# Preliminary Analysis  
The dataset from the file 04cars.dat containing details of the 420 car models was extracted for analysis. But before attempting to fit a linear model to dataset, whether there is a relationship between the variables of interest or not, was determined. If there appears to be no association between the independent and dependent variables, then fitting a linear regression model to the data probably will not provide a useful model. So a scatter plot was used to plot the dataset in the local machine. The plot indicated a decreasing trend which was satisfactory to proceed.
As a test run, a simple job file was created and submitted in the grid to analyse the scatter plot. But the output message in std.err indicated the non-availability of the matplot library in the Grid. Hence the python script was divided into two parts. The first script file consists of the codes for extraction and calculation of the given dataset. This python script was submitted in the Grid and the output data was extracted as pickled file data.pickle. The second program extracts data from pickled file and plots the regression graph in the local machine.
# Result Analysis  
Executing the python script graph.py displays the following result:  
karthik@linux-6h39:~> python graph.py  
The slope : -3.79511817293  
The intercept : 35.6569290044  
The correlation coefficient : -0.717048895768    
![](https://github.com/sivakartheek/LinearRegressionAnalysis/blob/master/result%20(1).png)  
The correlation coefficient of -0.71705(~) indicates lesser dependencies between the variables. The reduction in the correlation factor is mainly caused due to the outliers. These points that lie far from the cluster of points have large residual values and cause significant impact on the slope of the curve. The three outlying points (above 45 miles/gallon) were neglected and the program was run again. The results indicate a 7% (~) increase in correlation of the variables.
karthik@linux-6h39:~> python graph.py
The slope : -3.46192153399
The intercept : 34.370555003
The correlation coefficient : -0.780957363333
Visual observation of the plot also shows satisfactory linear scattering pattern of the data. Further trimming the analysis within the confidence region enhances the correlation between the variables.  

