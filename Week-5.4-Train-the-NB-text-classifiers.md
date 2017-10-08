# Train classifiers
In this step the training set `train` will be used to train the NB text classifiers for the 10 different classes (the ministeries). The training algorithm `TrainMultinomialNB`, as described in [https://github.com/lucaverhees/IK_zoekmachines/wiki/Week-5.2-Naive-Bayes](part 5.2) will be used:

    classes = ministeries
    %time trainResult = TrainMultinomialNB(classes, train)

Since the training set is relatively big, it takes around 5 minutes to execute this function.

# Test algorithm
After training the classifiers, we can now test the algorithm, using the following code:
    test_doc = test.titel[0] + test.vraag[0] + test.antwoord[0]
    %time result = ApplyMultinomialNB(classes, trainResult[0], trainResult[1], trainResult[2], test_doc) 

The class of the test document is "Buitenlandse Zaken (BUZA)", which is correctly classified by the classifier!
