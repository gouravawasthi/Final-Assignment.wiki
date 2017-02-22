# Code Book 
This code book includes information about the source data, the Processing after collecting the data and some information about the variables of the resulting data sets.
##Process 

1. Start Fresh by deleting other variables in R workspace, Download data-set and unzip.


2. Read Activity Lablels and Features.


3. Pick only those Features which are on mean or standard deviations and their names.


4. Read the datasets for train and test . Merge and summarize based on subject and activity.


5. Change activity as factor with levels as activity labels.


6. Write data to file tidy.txt.

Please refer to [run_analysis.R](https://github.com/gouravawasthi/Final-Assignment/blob/master/run_analysis.R) for implementation details.


subject: 1 to 30 each representing a participant in the study


activity: The activity that the subject was doing at the time of the measurement

Variable -> ("BodyAccmeanX", "BodyAccmeanY", "BodyAccmeanZ", "BodyAccstdX", 
"BodyAccstdY", "BodyAccstdZ", "GravityAccmeanX", "GravityAccmeanY", 
"GravityAccmeanZ", "GravityAccstdX", "GravityAccstdY", "GravityAccstdZ", 
"BodyAccJerkmeanX", "BodyAccJerkmeanY", "BodyAccJerkmeanZ", "BodyAccJerkstdX", 
"BodyAccJerkstdY", "BodyAccJerkstdZ", "BodyGyromeanX", "BodyGyromeanY", 
"BodyGyromeanZ", "BodyGyrostdX", "BodyGyrostdY", "BodyGyrostdZ", 
"BodyGyroJerkmeanX", "BodyGyroJerkmeanY", "BodyGyroJerkmeanZ", 
"BodyGyroJerkstdX", "BodyGyroJerkstdY", "BodyGyroJerkstdZ", "BodyAccMagmean", 
"BodyAccMagstd", "GravityAccMagmean", "GravityAccMagstd", "BodyAccJerkMagmean", 
"BodyAccJerkMagstd", "BodyGyroMagmean", "BodyGyroMagstd", "BodyGyroJerkMagmean", 
"BodyGyroJerkMagstd", "BodyAccmeanX", "BodyAccmeanY", "BodyAccmeanZ", 
"BodyAccstdX", "BodyAccstdY", "BodyAccstdZ", "BodyAccmeanFreqX", 
"BodyAccmeanFreqY", "BodyAccmeanFreqZ", "BodyAccJerkmeanX", "BodyAccJerkmeanY", 
"BodyAccJerkmeanZ", "BodyAccJerkstdX", "BodyAccJerkstdY", "BodyAccJerkstdZ", 
"BodyAccJerkmeanFreqX", "BodyAccJerkmeanFreqY", "BodyAccJerkmeanFreqZ", 
"BodyGyromeanX", "BodyGyromeanY", "BodyGyromeanZ", "BodyGyrostdX", 
"BodyGyrostdY", "BodyGyrostdZ", "BodyGyromeanFreqX", "BodyGyromeanFreqY", 
"BodyGyromeanFreqZ", "BodyAccMagmean", "BodyAccMagstd", "BodyAccMagmeanFreq", 
"BodyBodyAccJerkMagmean", "BodyBodyAccJerkMagstd", "BodyBodyAccJerkMagmeanFreq", 
"BodyBodyGyroMagmean", "BodyBodyGyroMagstd", "BodyBodyGyroMagmeanFreq", 
"BodyBodyGyroJerkMagmean", "BodyBodyGyroJerkMagstd", "BodyBodyGyroJerkMagmeanFreq")



Value : Numeric value of variables
