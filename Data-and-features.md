Data was obtained from one customer service support in California. The number of sample points in data are 10924 from which 8640 samples were used for training the model which are the hourly data for 2014, and 2284 samples used for testing the model which are the hourly data for the first 10 days of each month in 2015. The original data contained 9 features and 1 labels classified as follows:

 **Date and Time**: Format is MM/DD/YYYY HH:MM

 **Season**: 1-Spring, 2-summer, 3-fall, 4-Winter

 **Holiday**: Binary

 **Working**: Day Binary

 **Service**: center temperature Celsius

 **Service**: center average wind m/s

 **Weather**: condition 1-clear, 2-partial cloudy 3- light rain, 4-heavy rain

 **Humidity**:Percent

 **calls**: Costumer call per hour

It can be seen from Table 1 that the date and time of each sample was given as one feature which made the feature difficult to interpret and incorporate in a model. Therefore, we split the date and time into 4 separate features: month, week day, and hour and we drop date since o This made the total number of features 12 - making it easier to integrate the features into the model. Note that we don’t use “year” since our data is only for one year.