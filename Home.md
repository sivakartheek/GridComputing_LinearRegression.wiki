# Linear Regression Analysis - Least Square and Correlation 
This project work is done by SivaKartheek Sreeram, Karthik Krishnamurthy and Chaiki Inamori    
# Introduction  
The scope of this project deals with Least-Squares Linear Regression model, applied on the data set containing details of 420 cars from the models introduced in the year 2004. A Linear regression method attempts to model the relationship between two variables by fitting a linear equation to the observed data. One variable is considered to be an independent variable, and the other is considered to be a dependent variable. The most common method for fitting a regression line is the method of least-squares. This method calculates the best-fitting line for the observed data by minimizing the sum of the squares of the vertical deviations from each data point to the line. Because the deviations are first squared and then summed, there are no cancellations between positive and negative values.
In our analysis we model the relationship between the engine size and average mileage. A linear regression line has an equation of the form Y = a + bX, where X is the independent variable and Y is the dependent variable. The slope of the line is b, and a is the intercept (the value of y when x = 0). From the available data set, Engine Size is considered as X and the Mileage in city & highway is averaged to be considered as Y. The computation was carried out using the python script submitted in the Grid via gLite Middleware System
*** 
# Preliminary Analysis  
The dataset from the file 04cars.dat containing details of the 420 car models was extracted for analysis. But before attempting to fit a linear model to dataset, whether there is a relationship between the variables of interest or not, was determined. If there appears to be no association between the independent and dependent variables, then fitting a linear regression model to the data probably will not provide a useful model. So a scatter plot was used to plot the dataset in the local machine. The plot indicated a decreasing trend which was satisfactory to proceed.
As a test run, a simple job file was created and submitted in the grid to analyse the scatter plot. But the output message in std.err indicated the non-availability of the matplot library in the Grid. Hence the python script was divided into two parts. The first script file consists of the codes for extraction and calculation of the given dataset. This python script was submitted in the Grid and the output data was extracted as pickled file data.pickle. The second program extracts data from pickled file and plots the regression graph in the local machine.
***  
# Python Script  
# **1. calculation.py**  
Description: Python script calculation.py extracts data from the file 04cars.dat and computes the linear regression using least-squares model. A detailed alignment description of the data variables in the 04cars.dat file was referred for accessing the specific data location. Extraction of the desired values were done line by line and stored/appended in the corresponding list variables. The unavailable data denoted by "*" in 04cars.dat were neglected and only the available data was considered for calculation. A counter variable n was used to store the number of accepted data for calculation. The formula used in the calculation is given below: 
![](https://github.com/sivakartheek/LinearRegressionAnalysis/blob/master/Formula.jpg)  
The extracted values and the calculated slope, y-intercept & correlation are stored as dictionary as exported as a pickle file data.pickle.  
# **2. graph.py** 
Description: Python script graph.py unpickles the data.pickle file and stores them in the object data. The values stored in the dictionary form are accessed and stored into different lists. These values are then plotted using matplotlib.pyplot library. The independent and the dependent variables are plotted as scatter graph. Using the class matplotlib.lines.Line2D, Linear regression line with equation a*x+b is plotted. The graph is exported as a .png file for documentation purpose. The slope, intercept and correlation values are displayed in the terminal.   
# **3. JDL** **(regression.jdl)**  
Description: The JDL is a type Normal with input files "calculation.py" & "04cars.dat". The output data.pickle is retrieved from the /temp/... folder where it is stored by default. StdError was encountered while trying to import matplotlib.pyplot library. As mentioned in the earlier section, this was rectified by splitting the script file into calculation.py and graph.py.  

***

# Job Submission  
In order to submit the job into the Grid, proxy was initiated by the command: **voms-proxy-init --voms ghep** Once successfully logged in, the environment variables were set:  
**export LCG_CATALOG_TYPE=lfc**    
**export LFC_HOST=grid-lfc.desy.de**    
  

A directory was created to store all the input, output & script files of this project.  
lfc–mkdir /grid/ghep/Avengers_linreg
The jdl file is submitted into grid using the command:
**glite-wms-job-submit -o trial1 -a regression.jdl**    
  
 
Connecting to the service https://grid-wms11.desy.de:7443/glite_wms_wmproxy_server ====================== glite-wms-job-submit Success================= The job has been successfully submitted to the WMProxy Your job identifier is: https://grid-wms11.desy.de:9000/hQubctacohWJodhje1hf-w The job identifier has been saved in the following file: /lustre/Sreeram/trial1 ====================================================================  
Status check: **glite-wms-job-status -i trial1**    
======================= glite-wms-job-status Success =============== BOOKKEEPING INFORMATION:  
  
Status info for the Job : https://grid-wms11.desy.de:9000/hQubctacohWJodhje1hf-w Current Status: Done(Success) Logged Reason(s): - Transfer to CREAM failed due to exception: Failed to create a delegation id for job https://grid-wms11.desy.de:9000/hQubctacohWJodhje1hf-w: reason is std::exception - Job Terminated Successfully Exit code: 0 Status Reason: Job Terminated Successfully Destination: lcg-cream.ifh.de:8443/cream-pbs-ghep Submitted: Tue Jan 28 20:05:41 2014 CET ================================================================  
Output check: **glite-wms-job-output -i trial1**   
Connecting to the service https://grid-wms11.desy.de:7443/glite_wms_wmproxy_server ================================================================ JOB GET OUTPUT OUTCOME Output sandbox files for the job: https://grid-wms11.desy.de:9000/hQubctacohWJodhje1hf-w have been successfully retrieved and stored in the directory: /tmp/jobOutput/sreeram_hQubctacohWJodhje1hf-w ================================================================ [sreeram@fugg2 sreeram_hQubctacohWJodhje1hf-w]$ ls data.pickle std.err std.out   
  
Copy output file to local directory **lcg-cp --vo ghep -D srmv2**     **file://lustre/sreeram/temp/jobOutput/sreeram_hQubctacohWJodhje1hf-w/data.pickle**   
**file://lustre/sreeram/data.pickle**  
After plotting the graph, all the files related to the project were uploaded to the SE directory Avengers_linreg:  
**lcg-cr --vo ghep -d dcache-se-desy.desy.de -D srmv2 -l**   
**lfn:/grid/ghep/Avengers_linreg/calculation.py file:///lustre/sreerama/calculation.py**  

**lcg-cr --vo ghep -d dcache-se-desy.desy.de -D srmv2 -l**  
**lfn:/grid/ghep/Avengers_linreg/graph.py file:///lustre/sreerama/graph.py**  
  
**lcg-cr --vo ghep -d dcache-se-desy.desy.de -D srmv2 -l**   
**lfn:/grid/ghep/Avengers_linreg/linearrig.png file:///lustre/sreerama/linearrig.png**  
  
**lcg-cr --vo ghep -d dcache-se-desy.desy.de -D srmv2 -l**   
**lfn:/grid/ghep/Avengers_linreg/regression.jdl file:///lustre/sreerama/regression.jdl**  

**lcg-cr --vo ghep -d dcache-se-desy.desy.de -D srmv2 -l**   
**lfn:/grid/ghep/Avengers_linreg/04cars.dat file:///lustre/sreerama/04cars.dat**
***
  
  
# Result Analysis  
Executing the python script graph.py displays the following result:  
sivakartheek@linux-6h39:-> python graph.py  
The slope : -3.79511817293  
The intercept : 35.6569290044  
The correlation coefficient : -0.717048895768    
![](https://github.com/sivakartheek/LinearRegressionAnalysis/blob/master/result%20(1).png)  
The correlation coefficient of -0.71705(approx.) indicates lesser dependencies between the variables. The reduction in the correlation factor is mainly caused due to the outliers. These points that lie far from the cluster of points have large residual values and cause significant impact on the slope of the curve. The three outlying points (above 45 miles/gallon) were neglected and the program was run again. The results indicate a 7% (approx.) increase in correlation of the variables.
sivakartheek@linux-6h39:-> python graph.py
The slope : -3.46192153399
The intercept : 34.370555003
The correlation coefficient : -0.780957363333
Visual observation of the plot also shows satisfactory linear scattering pattern of the data. Further trimming the analysis within the confidence region enhances the correlation between the variables.
***
  

