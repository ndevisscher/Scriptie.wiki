- **21-04:** 

Dataset verantwoording verwerkt in latex via texmaker en collocatie dataframe begonnen te maken.

- **22-04:**

IDF berekent over alle gelematiseerde woorden. Verder de dataframe van alle voorkomende woorden gereduceerd naar woorden die minimaal 4 keer voorkomen.

- **23-04:** 

Collocatie matrix afgemaakt en al gereduceerd, begonnen met het maken van de networkx graphs

- **25-04:** 

Geprobeerd enkele dataframes van het ipython notebook om te zetten naar latex en al te refereren.

- **26-04:** 

Volledige Thesis template verwerkt in texmaker en begonnen met het aanpassen van de template voor mijn eigen scriptie

- **02-05:**

Begonnen met het gebruiken van louvain methode en community module om een netwerk te bouwen dat een duidelijk overzicht geeft van de verschillende clusters van co-occuring words binnen de troonredes. _4 uur_

- **03-05:**

Inleiding verwerkt in texmaker en referenties toegevoegd. Verder geprobeerd verdere referenties te vinden voor achtergrond van troonredes. _ongeveer 3 uur._

- **04-05:**

Het netwerk dat gecreeërd word via de louvain methode verder geprobeerd uit te werken en ook gekeken naar de manier hoe de dataset wordt gelimiteerd. Momenteel door minstens 200 co-occurences te hebben, maar wil ook kijken naar woorden die mogelijk veel samen voorkomen die niet veel co-occurences hebben overal. _5 uur_

_Ik ben er hier achter gekomen dat ik eerst nog de onderliggende categorieën moet induceren vanuit de co-occurence matrix om de louvain methode volledig toe te passen_

-**05-05:**

Verschillende artikelen gelezen die werden gerefereerd binnen het artikel over de state of the union waardoor ik een duidelijker beeld heb gekregen van de methodes die in het artikel zijn toegepast en hoe ik ze zelf kan toepassen. De belangrijkste van deze artikelen hier te vinden: <http://arxiv.org/pdf/0803.0476v2.pdf> en <https://www.researchgate.net/publication/220355278_Co-occurrence_Retrieval_A_Flexible_Framework_for_Lexical_Distributional_Similarity?enrichId=rgreq-4cfaa626-cb39-4374-a3a5-bae0f0122c59&enrichSource=Y292ZXJQYWdlOzIyMDM1NTI3ODtBUzoxMDY1Mjg5MjEwOTYxOTZAMTQwMjQwOTg4Mjg3MA%3D%3D&el=1_x_2>
 _4 uur_

-**06-05:**

Doorgegaan met het lezen van de artikelen en geprobeerd de methodes toe te passen. Vooral gekeken naar hoe ik de categorieën kan induceren en of dit over de gehele co-occurence matrix gedaan moet worden of enkel over de gereduceerde matrix. _6 uur_

-**09-05:**

Begonnen het gewogen netwerk te produceren vanuit zowel de volledige co-occurence set en de gereduceerde.  Hier bij het netwerk vanuit de volledige set gekeken naar de nodes die weggelaten kunnen worden omdat ze niet genoeg edges hebben. bijna het volledige netwerk kunnen bouwen waarbij alle nodes een volledig netwerk vormen. Dit moet hierna nog worden omgezet naar een graph via de louvain methode om een duidelijk beeld te vormen van de verschillende clusters. _5 uur_