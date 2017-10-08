In this step the utility for each term and each of the 10 classes will be computed using mutual information. For this the formula described in [paragraph 13.5.1 of MRS](https://nlp.stanford.edu/IR-book/pdf/13bayes.pdf) will be implemented:

    def computeUtilityMI(V,C):
        scores = defaultdict(lambda: defaultdict(dict))
        N = float(train.shape[0])

        for t in V:
            for c in C:
                N11 = 0 # Document does contain term and document in class
                N00 = 0 # Document does not contain term and document not in class
                N10 = 0 # Document does contain term and document not in class
                N01 = 0 # Document does not contain term and document in class

                for row in train.itertuples():
                    if row[6] == c:
                        if t in row[7]: N11 += 1
                        else: N01 += 1
                    else:
                        if t in row[7]: N10 += 1
                        else: N00 += 1

                N1x = N10 + N11
                Nx1 = N01 + N11
                N0x = N00 + N01
                Nx0 = N00 + N10

                try: w = (N11/N) * math.log((N*N11)/(N1x*Nx1))
                except: w = 0
                try: x = (N01/N) * math.log((N*N01)/(N0x*Nx1))
                except: x = 0
                try: y = (N10/N) * math.log((N*N10)/(N1x*Nx0))
                except: y = 0
                try: z = (N00/N) * math.log((N*N00)/(N0x*Nx0))
                except: z = 0

                scores[c][t] = w + x + y + z

        return scores

    %time utility = computeUtilityMI(list(trainResult[0])[:100],classes)
 

