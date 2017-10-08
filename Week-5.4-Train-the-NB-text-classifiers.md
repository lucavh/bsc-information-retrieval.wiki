In this step the training set `train` will be used to train the NB text classifiers for the 10 different classes (the ministeries). The training algorithm `TrainMultinomialNB`, as described in [https://github.com/lucaverhees/IK_zoekmachines/wiki/Week-5.2-Naive-Bayes](part 5.2) will be used:

    classes = ministeries
    %time trainResult = TrainMultinomialNB(classes, train)

Since the training set is relatively big, it takes around 5 minutes to execute this function.