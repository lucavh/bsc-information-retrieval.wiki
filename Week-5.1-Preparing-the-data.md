# CSV to Pandas dataframe
For this assignment, a collection of Dutch parliamentary questions will be used. The original dataset is in a CSV format. This CSV format needs to be converted to a Pandas data frame:

    kvrdf = pd.read_csv('http://maartenmarx.nl/teaching/zoekmachines/LectureNotes/MySQL/KVR.csv.gz', 
                   compression='gzip', sep='\t', encoding='utf-8',
                   index_col=0, names=['jaar', 'partij','titel','vraag','antwoord','ministerie']) 

This gives the following result:
![Pandas dataframe](https://i.imgur.com/nFDf9zl.png)


# Normalizing data
Since the column "ministerie" contains values like "Justitie" and "Justitie (JUS), the values in this column need to be normalized. Regex is used for normalizing the values: 

    kvrdf.ministerie = kvrdf.ministerie.str.replace('Justitie( \(JUS\))?', 'Justitie (JUS)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Volksgezondheid, Welzijn en Sport( \(VWS\))?', 'Volksgezondheid, Welzijn en Sport (VWS)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Buitenlandse Zaken( \(BUZA\))?', 'Buitenlandse Zaken (BUZA)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Verkeer en Waterstaat( \(VW\))?', 'Verkeer en Waterstaat (VW)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Sociale Zaken en Werkgelegenheid( \(SZW\))?', 'Sociale Zaken en Werkgelegenheid (SZW)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Onderwijs, Cultuur en Wetenschappen( \(OCW\))?', 'Onderwijs, Cultuur en Wetenschappen (OCW)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Volkshuisvesting, Ruimtelijke Ordening en Milieubeheer( \(VROM\))?', 'Volkshuisvesting, Ruimtelijke Ordening en Milieubeheer (VROM)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Financi.*n( \(FIN\))?', 'Financien (FIN)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Economische Zaken( \(EZ\))?', 'Economische Zaken (EZ)')
    kvrdf.ministerie = kvrdf.ministerie.str.replace('Landbouw, Natuurbeheer en Visserij( \(LNV\))?', 'Landbouw, Natuurbeheer en Visserij (LNV)')


# Filtering data
After normalizing, ten miniseries are chosen to work with. Therefore a selection of the dataset is made, containing only the ten most occurring ministeries:

    # Find top 10 ministeries
    ministeries = kvrdf.ministerie.value_counts().head(10).keys()

    # Create a new dataframe with only the top 10 ministeries
    kvrdf2 = kvrdf[kvrdf['ministerie'].isin(ministeries)]


The last step is to correct a few errors in the cell values of the index and the column "ministerie":

    # Fix the random spaces occuring in the dataset
    kvrdf2.index = [i.replace(" ", "") for i in kvrdf2.index]
    kvrdf2.ministerie = [i.strip() for i in kvrdf2.ministerie]
    ministeries = [m.strip() for m in ministeries]