Here,imported pandas and after reading dataset ,i have mapped the column row values with numericals because other columns also numerical , and then found the correlation between survived column and sex column as shown in the below screenshot
->using this feature we can know how many males and females survived

   
![](https://github.com/SumanthMedavarapu/pythonICP4/blob/master/output/correlation.JPG)

Here,imported required sklearn modules , and then we have taken "type" column as predicted column i.e, train_y and remaining values as train_x,later we used test_split for dividing the data into 2 parts by giving test size as 0.2 ,so that using GaussianNB model we trained 80% of data by naming as train_x and train_y,remaining 20% as test_x and test_y ,so that we can predict test_y values by giving test_x values to model
->later found the accuracy using ,metrics module and classification report,we get details of 7 labels or classes of precision,recall etc

![](https://github.com/SumanthMedavarapu/pythonICP4/blob/master/output/naive%20bayes.JPG)

->The same thing we have done with SVM model using linear kernel ,and we got more accuracy compare to naive bayes
in svm all features are related to each other ,whereas in naive bayes,features are independent to each other thatswhy svm has got more accuracy


![](https://github.com/SumanthMedavarapu/pythonICP4/blob/master/output/svm.JPG)


