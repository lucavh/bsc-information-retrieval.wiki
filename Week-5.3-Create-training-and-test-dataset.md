In order to successfully train and test the algorithms, the data needs to be split up in a training set and a test set. For this, a 80%-20% split will be used.

    # splitting dataframe to train (80%) and test data (20%)
    msk = np.random.rand(len(kvrdf2)) <= 0.8
    train = kvrdf2[msk]
    test = kvrdf2[~msk]