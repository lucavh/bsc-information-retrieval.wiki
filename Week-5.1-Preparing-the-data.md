For this assignment, a collection of Dutch parliamentary questions will be used. The original dataset is in a CSV format. This CSV format needs to be converted to a Pandas data frame:

    kvrdf = pd.read_csv('http://maartenmarx.nl/teaching/zoekmachines/LectureNotes/MySQL/KVR.csv.gz', 
                   compression='gzip', sep='\t', encoding='utf-8',
                   index_col=0, names=['jaar', 'partij','titel','vraag','antwoord','ministerie']) 