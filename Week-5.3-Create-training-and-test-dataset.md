In order to successfully train and test the algorithms, the data needs to be split up in a training set and a test set. For this, a 80%-20% split will be used.

Before splitting the dataset, an extra column "tokenized" is added containing the tokenized text:

    def tokenize(text):
        return [re.sub(r'[^\w\s]','',w) for w in nltk.word_tokenize(text.lower()) if re.sub(r'[^\w\s]','',w) != '']
   
    # Create a new column with contents from 'titel', 'vraag' and 'antwoord' tokenized 
    kvrdf2['tokenized'] = kvrdf2.apply(lambda row: tokenize(row.titel+row.vraag+row.antwoord), axis=1)
kvrdf2.head()

After this new column is added, the data is split up in the training set and the test set:

    msk = np.random.rand(len(kvrdf2)) <= 0.8
    train = kvrdf2[msk]
    test = kvrdf2[~msk]