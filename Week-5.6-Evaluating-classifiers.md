In this step the classifiers will be evaluated using Precision, Recall and F1.
Both Precision, Recall and F1 scores will be computed using the top 10, top 100 and all the terms, for all 10 classes. In addition, the microaverages for all 10 classes together are added. 

    def evaluationScores(terms):
        real = [True if t in class_vocabulary[c] else False for t in terms]
        call = [True if t == c else False for t in [ApplyMultinomialNB(classes, trainResult[0], trainResult[1], trainResult[2], t) for t in terms]]

        TP = 0
        FN = 0
        FP = 0
        for i in range(len(real)):
            if (real[i] == True) and (real[i] == call[i]): TP += 1
            if (real[i] == True) and (real[i] != call[i]): FN += 1
            if (real[i] == False) and (real[i] != call[i]): FP += 1
        p = round((float(TP) / (TP + FP)),2)
        r = round((float(TP) / (TP + FN)),2)

        return [TP,FP,FN], [p,r,computeF1(p,r)]

    def computeF1(p,r):
        return round(((2*p*r) / p + r),2)

    def computeMicroaverage(terms):
        TPs = sum([item[terms][0][0] for item in evaluation.values()])
        FPs = sum([item[terms][0][1] for item in evaluation.values()])
        FNs = sum([item[terms][0][2] for item in evaluation.values()])
        p = round((float(TPs) / (TPs + FPs)),2)
        r = round((float(TPs) / (TPs + FNs)),2)

        return [p, r, computeF1(p,r)]

    class_vocabulary = defaultdict(list)
    evaluation = defaultdict(lambda: defaultdict(dict))
    microaverages = {}

    for row in train.itertuples():
        class_vocabulary[row[6]] += row[7] 

    for c in classes:
        top10 = dict(sorted(utility[c].items(), key=lambda x: x[1], reverse=True)[:10]).keys()
        evaluation[c]['top10'] = evaluationScores(top10)

        top100 = dict(sorted(utility[c].items(), key=lambda x: x[1], reverse=True)[:100]).keys()
        evaluation[c]['top100'] = evaluationScores(top100)

        allTerms = trainResult[0]
        evaluation[c]['all'] = evaluationScores(allTerms)

    microaverages['top10'] = computeMicroaverage('top10')
    microaverages['top100'] = computeMicroaverage('top100')
    microaverages['all'] = computeMicroaverage('top10')

The results are as follows:

    Precision 		 Recall 		 F1
    T10 	 T100 	 all 	 T10 	 T100 	 all 	 T10 	 T100 	 all
    ---------------------------------------------------------------------
    1.0 	 1.0 	 1.0 	 0.78 	 0.54 	 0.72 	 2.34 	 1.62 	 2.16 	 Justitie (JUS)
    1.0 	 1.0 	 1.0 	 1.0 	 0.55 	 0.57 	 3.0 	 1.65 	 1.71 	 Volksgezondheid, Welzijn en Sport (VWS)
    1.0 	 1.0 	 1.0 	 0.89 	 0.59 	 0.51 	 2.67 	 1.77 	 1.53 	 Buitenlandse Zaken (BUZA)
    1.0 	 1.0 	 1.0 	 0.86 	 0.53 	 0.47 	 2.58 	 1.59 	 1.41 	 Verkeer en Waterstaat (VW)
    1.0 	 1.0 	 1.0 	 1.0 	 0.41 	 0.37 	 3.0 	 1.23 	 1.11 	 Sociale Zaken en Werkgelegenheid (SZW)
    1.0 	 1.0 	 1.0 	 1.0 	 0.29 	 0.34 	 3.0 	 0.87 	 1.02 	 Onderwijs, Cultuur en Wetenschappen (OCW)
    1.0 	 1.0 	 1.0 	 1.0 	 0.32 	 0.38 	 3.0 	 0.96 	 1.14 	 Volkshuisvesting, Ruimtelijke Ordening en
    1.0 	 1.0 	 1.0 	 0.8 	 0.53 	 0.32 	 2.4 	 1.59 	 0.96 	 Landbouw, Natuurbeheer en Visserij (LNV)
    1.0 	 1.0 	 1.0 	 0.33 	 0.09 	 0.26 	 0.99 	 0.27 	 0.78 	 Economische Zaken (EZ)
    1.0 	 1.0 	 1.0 	 0.57 	 0.22 	 0.27 	 1.71 	 0.66 	 0.81 	 Financien (FIN)
    ---------------------------------------------------------------------
    1.0 	 1.0 	 1.0 	 0.86 	 0.44 	 0.86 	 2.58 	 1.32 	 2.58 	 Microaverages