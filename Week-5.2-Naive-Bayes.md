The goal of this assignment is to perform text classification using the Naive Bayes algorithms. In this part, these algorithms will be implemented.

# Training algorithm
    def TrainMultinomialNB(C, D):
        class_vocabulary = defaultdict(list) # Initialize dictionary to store all text per class
        V = [] # Initialize list for vocabulary
        prior = {} # initialize list for prior scores
        condprob = defaultdict(lambda: defaultdict(dict))

        for row in D.itertuples():
            class_vocabulary[row[6]] += row[7] # add tokenized text for every doc to corresponding class
            V += row[7] # add tokenized text to vocabulary

        V = set(V) # vocabulary of corpus
        N = D.shape[0] # number of documents
    
        for c in C:
            Nc = len(D.loc[D.ministerie == c]) # number of documents in class c
            prior[c] = Nc / float(N) # save prior score to dict
    
            textc = class_vocabulary[c] # all text of class c
    
            for t in V: 
                Tct = textc.count(t) # term frequency of term t in collection c
                B = len(V) # size of the vocabulary
                condprob[t][c] = (Tct + 1.0)/(len(textc)+B) # save conditional probability score to dict
            
        return V, prior, condprob

# Testing algorithm
    def ApplyMultinomialNB(C, V, prior, condprob, d):
        scores = [] # initialize list for scores
        for c in C:
            score = prior[c] # start with Pc score
            for t in tokenize(text):
                if t in V:
                    score = score * condprob[t][c] # multiply Pc score with every Ptk score
                else:
                    score = score * (1.0 / len(V)) # this is for when a term doesn't occur in the vocabulary (so there is no Ptk score) 
            scores.append(score)
        return scores
