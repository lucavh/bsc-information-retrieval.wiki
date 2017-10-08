# Utility score using mutual informaiton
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
 
# Top words per class
After computing the utility score, we can list the top 10 words for each class:

    for c,scores in utility.iteritems():
        print "Class: %s" % c
        for t in sorted(scores.items(), key=lambda x: x[1], reverse=True)[:10]:
            print "  %s (score: %s)" % (t[0], t[1])
        print ''

The result is as follows: 

**Class: Financien (FIN)**
* dnb (score: 0.00872356232802)
* criminaliteitsbeeld (score: 0.00434216431158)
* beleidsinitiatieven (score: 0.00434216431158)
* kusters (score: 0.00434216431158)
* 273 (score: 0.00235568942462)
* snelle (score: 0.00222581451178)
* onderwerpen (score: 0.00172232825567)
* onttrekken (score: 0.0016574704928)
* bewust (score: 0.00146052865647)
* rechterlijke (score: 0.00137353727957)

**Class: Justitie (JUS)**
* rechterlijke (score: 0.010755212348)
* ambtsberichten (score: 0.00977189062443)
* machtig (score: 0.00731500455745)
* china (score: 0.00486745097508)
* onbepaalde (score: 0.00486745097508)
* ontstaat (score: 0.00331073073397)
* ontstaan (score: 0.00283058575443)
* opmerking (score: 0.00263757816431)
* demotiverend (score: 0.00242914422406)
* 274 (score: 0.00242914422406)

**Class: Economische Zaken (EZ)**
*   drenthe (score: 0.00447018322928)
*   verlening (score: 0.00186300203334)
*   onderwerpen (score: 0.00157891742089)
*   onnodige (score: 0.000783316729539)
*   voorbehouden (score: 0.000704438579876)
*   absolute (score: 0.000640486860826)
*   heroverwegen (score: 0.000625682873686)
*   opmerking (score: 0.000625682873686)
*   adviseert (score: 0.000468537274929)
*   hermann (score: 0.000390146628362)

**Class: Verkeer en Waterstaat (VW)**
*   hermans (score: 0.0102012615343)
*   waterschap (score: 0.00678123042388)
*   snelle (score: 0.00531531420708)
*   verdubbeling (score: 0.00338091484467)
*   toestel (score: 0.00338091484467)
*   travel (score: 0.00338091484467)
*   ontstaan (score: 0.00326907032397)
*   rechterlijke (score: 0.00266901535365)
*   verlening (score: 0.00182759268941)
*   onnodige (score: 0.00166011914272)

** Class: Volksgezondheid, Welzijn en Sport (VWS)**
*   hermann (score: 0.00756370543576)
*   tehuis (score: 0.00549958037999)
*   kalenderjaar (score: 0.00375163060542)
*   ontstaan (score: 0.00326644955055)
*   verbanden (score: 0.00290496215534)
*   adviseert (score: 0.00282085586751)
*   icopnamen (score: 0.00274386531437)
*   meldingsregeling (score: 0.00274386531437)
*   afschuift (score: 0.00274386531437)
*   voorlegt (score: 0.00274386531437)

**Class: Onderwijs, Cultuur en Wetenschappen (OCW)**
*   kids (score: 0.0036638189956)
*   taakverdeling (score: 0.0036638189956)
*   ontstaat (score: 0.00302542676866)
*   secundaire (score: 0.00272208228959)
*   snelle (score: 0.00246742048604)
*   duale (score: 0.00172774003811)
*   verlening (score: 0.00149948778944)
*   onnodige (score: 0.00136209158629)
*   voorbehouden (score: 0.00122491326111)
*   heroverwegen (score: 0.0010879521235)

**Class: Landbouw, Natuurbeheer en Visserij (LNV)**
*   ontstaat (score: 0.00544480411293)
*   onnodige (score: 0.00436528559445)
*   vervuiling (score: 0.00426253872048)
*   omliggend (score: 0.00426253872048)
*   erfpachtrecht (score: 0.00426253872048)
*   verblijfsrecreactie (score: 0.00426253872048)
*   opmerking (score: 0.00236034104662)
*   270 (score: 0.00228079079748)
*   273 (score: 0.00228079079748)
*   279 (score: 0.00228079079748)

**Class: Sociale Zaken en Werkgelegenheid (SZW)**
*   verantwoordelijkheidsverdeling (score: 0.00739782099969)
*   prestatiebudget (score: 0.00351567388033)
*   baangarantie (score: 0.00351567388033)
*   begrotingen (score: 0.00351567388033)
*   categoriaal (score: 0.00351567388033)
*   uitvoeringsformule (score: 0.00351567388033)
*   bijstandsdossiers (score: 0.00351567388033)
*   rentegratieregelingen (score: 0.00351567388033)
*   golden (score: 0.00351567388033)
*   illegaliteit (score: 0.00351567388033)

**Class: Volkshuisvesting, Ruimtelijke Ordening en Milieubeheer (VROM)**
*   ingelicht (score: 0.00478642026741)
*   nietradioactieve (score: 0.00374379761024)
*   overheidseigendom (score: 0.00374379761024)
*   scheepsbrandstof (score: 0.00374379761024)
*   invloedssfeer (score: 0.00374379761024)
*   scheepsmotoren (score: 0.00374379761024)
*   gefabriceerd (score: 0.00374379761024)
*   absolute (score: 0.00188175684506)
*   voorbehouden (score: 0.00115874031789)
*   adviseert (score: 0.000770672208843)

**Class: Buitenlandse Zaken (BUZA)**
*   persberichten (score: 0.00661300156347)
*   1176 (score: 0.00661300156347)
*   vreemdelingendiensten (score: 0.0052611334777)
*   ontstaat (score: 0.00391154026592)
*   ontstaan (score: 0.00347700717678)
*   276 (score: 0.00329739310283)
*   mensenrechtengoed (score: 0.00329739310283)
*   tegenwerkte (score: 0.00329739310283)
*   controverse (score: 0.00329739310283)
*   vnlidstaten (score: 0.00329739310283)
