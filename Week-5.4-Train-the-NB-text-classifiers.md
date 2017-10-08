In this step the training set will be used to train the NB text classifiers for the 10 different classes (the ministeries).

    classes = ministeries
    %time trainResult = TrainMultinomialNB(classes, train)