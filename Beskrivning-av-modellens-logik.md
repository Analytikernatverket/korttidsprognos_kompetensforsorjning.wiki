# Allmänna antaganden
Modellen kört till största del i SCB:s Monamiljö. Undantaget är befolkningsprognosen som hämtas från andra system och laddas upp till Mona.
Modellen gör prognos på den sysselsatta befolkningen efter bostadsort.
# Utbudet
Utbudsprognosen beskriver flöden ut och in i en utbildning. Det är sex flöden som studeras, tre inflöden och tre utflöden. Dessa flöden hänger ihop på så sätt att ett inflöde motsvaras av ett utflöde. Det ger tre typer av flöden;
* Åldersflöden där individer tillkommer en utbildning eller lämnar en på grund av ålder.
* Utbildningsflöden där individer tillkommer en utbildning eller lämnar en på grund av att individen utbildar sig.
* Flyttflöden där individer flyttar till eller från den geografiska prognosregionen.

Figur 1 illustrerar dessa flöden med ett exempel från Västmanlands län

**Figur 1 Exempel på utbildningsflöden för sjuksköterskeutbildade i Västmanland mellan 2011 och 2012**

![flöde](https://github.com/Analytikernatverket/korttidsprognos_kompetensforsorjning/assets/35082590/b49f7c70-17ba-4266-b273-1a277348fd15)
	 
## Åldersflöde
Inflödet till en utbildning efter ålder benämns åldersinträde och är individer som tillkommer populationen när de uppnått populationens lägsta ålder. Detta brukar vara 20 år i de flesta prognoser.

Utflödet från en utbildning efter ålder benämns åldersutträde. Detta är individer som lämnar populationen när de blir äldre än populationens högsta ålder. Detta motsvarar i princip personer som går i pension. Traditionellt har prognoser använt 64 år men då pensionsåldern har höjts kan även andra åldrar vara av intresse. Eftersom modellen använder tidigare års beteende så kommer de högre pensionsåldrarna inte slå igenom fullständigt. Andelen 65 åringar som går i pension i modellen antals vara det samma som de senaste åren.

Åldersinflödet skattas efter en befolkningsprognos. Det kan vara SCB:s regionala eller en annan prognos. Det totala antalet i inträdesåldern multipliceras med andelen som har en viss utbildning och läggs till utbildningen. Beräkningen sker enligt formeln:

_[(Åldersinflöde till utbildning〗_t= Historisk andel nytillkommna med utbildningen*〖Antal nytillkomna enligt prognos〗t_

Åldersutträdet beräknas genom att de som är över populationens högsta ålder tass bort från populationen. Modellen beräknar inga döda. Detta för att antalet döda i populationen är lågt och därmed antas inte påverkar resultatet.

Populationens åldersspann definieras i modellens styrfil.
## Utbildningsflöden
Individer som tillkommer en utbildning benämns examinerade och är de som under perioden tagit en examen som lett till utbildningen. Individer som lämnar en utbildning benämns vidareutbildade och de har tagit examen i en ny utbildning.

Ett krav för att klassificeras som examinerad eller vidareutbildad är att personenen har varit folkbokförd i samma delregion både året föret och året för examen.

Modellen har en förenklas beräkning av antalet vidareutbildade och examinerade. Antalet vidareutbildade beräknas utifrån antalet som lämnat utbildningen på grund av ny examen delat med antalet som har utbildningen året innan. Beräkningen sker för varje ålder enligt formeln:

_〖Antal vidareutbildade〗_t=Historisk andel som vidareutbildar sig*〖Antal med utbildningen〗_(t-1)_

Antalet examina beräknas på motsvarande sätt:

_〖Antal examinerade〗_t=Historisk andel som examinerats *〖Antal med utbildningen〗_(t-1)_

Fördelen med denna metod är att det inte behövs skattas en flödes¬matris med varje vidareutbildning från en utbildning till alla andra tänkbara. Nackdelen är att felkällan blir lite större, men med tanke på den korta prognoshorisonten bör detta inte ställa till något större problem.
## Flyttflöde
Flyttflödet består av de som flyttar in eller ut ur en delregion mellan två år. De som är folkbokförda i delregionen under aktuellt år men inte året innan benämns inflyttade. De som var folkbokförda året innan aktuellt år men inte under det aktuella året benämns utflyttade.

Flyttflödet skattas på samma sätt som utbildningsflödet med antalet in- och utflyttade i förhållande till antalet med utbildningen året innan. Formlerna är:

_〖Antal inflyttade〗_t=Historisk andel som inflyttat*〖Antal med utbildningen〗_(t-1)_

Antalet examina beräknas på motsvarande sätt:

_〖Antal utflyttade〗_t=Historisk andel som utflyttat *〖Antal med utbildningen〗_(t-1)_

## Utbudsprognosens beräkning
Modellen skattas på samma sätt som en befolkningsprognos. Först skattas sannolikheter för att en individ deltar i utbildningsflödet och i vilken riktning. Dessa sannolikheter är grunden för själva prognosen.

Prognosen startar vid ett basår (år 0), det senaste året som det finns data för, och beräknar flödena till nästa år utifrån de tidigare skattade sannolikheterna. När det nya året (år 1) är färdig skattat så blir det ett nytt basår för skattningarna av nästa år (år 2). Modellen fortsätter sedan beräkna år efter år till hela prognosperioden är beräknad. 

För varje år läggs de utgående och ingående flödena tillsamman och skapar antalet individer med respektive utbildning. Beräkningarna sker för varje ålder för sig och för varje nytt prognosår blir individerna ett år äldre. Modellen påminner i mycket modellen för en befolkningsprognos.

Modellen kan användas på i princip vilken geografisk indelning som helst. Grundmodellen bygger på kommuner som aggregeras upp i större delregioner. Prognosen görs på aggregaten av kommuner.

Utbudet i procent under prognosperioden jämförs med områdets förändrade utbud på så sätt att områdets utbudsförändring subtraheras från utbildningens. Detta för att utbudet är alltid relativt till hela arbetsmarknaden och en ökning mindre än arbetsmarknaden innebär en utbudsminskning och att det är lättare att få jobb.

Minskar utbudet med mer än ett tröskelvärde, som sätts i styrfil.xlsx, anses det vara lättare att få jobb. Ökar utbudet mer än tröskelvärdet anses det svårare att få jobb. Tröskelvärdet är symmetriskt och minskningen är därför -1*tröskelvärdet i styrfil.xlsx. En förändring mellan tröskelvärdena anses indikera en oförändrad arbetsmarknad.
# Efterfrågan
Efterfrågan på kompetens beskrivs utifrån utvecklingen av två variabler, förändring av utbildningens matchade förvärvsgrad och förändringen av utbildningens lön i relation till medianen i delregionen.
## Matchad förvärvsgrad
Den matchade förvärvsgraden mätts som andelen individer där matchningen mellan utbildning och yrke är fullständig i förhållande till samtliga individer med utbildningen i populationen.

Data för matchad förvärvsgrad finns från 2016 vilket gör det svårt att skatta en trend. I stället används förändringen i procentenheter de senaste åren. Antal år bestäms i styrfil.xlsx. Denna förändring antals visa på utvecklingen under prognosperioden.

Ökar den beräknade matchade förvärvsgraden över ett tröskelvärde, som ställs in i styrfil.xlsx, anses det vara lättare att få jobb under prognosperioden. Minskar förvärvsgraden under ett tröskelvärde anses det svårare att få jobb. Tröskelvärdet är symmetriskt och minskningen är därför -1*tröskelvärdet i styrfil.xlsx. En förändring mellan tröskelvärdena anses indikera en oförändrad arbetsmarknad.

## Relativlöneförändring
Den relativa lönen är medianinkomsten för utbildningen i förhållande till medianinkomsten i det geografiska området. Den beräknas som kvoten mellan utbildningens medianinkomst och det geografiska områdets medianinkomst. En kvot på ett innebär samma medianinkomst som områdets. En kvot högre än ett innebär att relativinkomsten är högre än området och lägre än ett innebär att realinkomsten är lägre än ett.

Förändringen i relativlönen mäts i förändringen i procentenheter de senaste åren, antal år bestäms i styrfil.xlsx. I styrfil.xlsx bestäms även tröskelvärden i procentenheter. Ökar relativlönen över tröskelvärdet bedöms det som lättare att få jobb och minskar den under tröskelvärdet bedöms det som svårare att få jobb. Tröskelvärdet är symmetriskt och minskningen är därför -1*tröskelvärdet i styrfil.xlsx. En förändring mellan tröskelvärdena anses indikera en oförändrad arbetsmarknad.
# Sammanvägning av prognoserna
Ingen av prognosvariablerna bedöms i numerära tal, vilket innebär att det inte går att beräkna totalt utbud jämfört med total efterfrågan. I ställer använder modellen ett poängsystem där positiva värden indikerar starkare arbetsmarknad, eller att det är lättare att hitta ett jobb, och negativa värden en svagare arbetsmarknad, eller att det svårare att hitta ett jobb.

Både utbudsprognosen och efterfrågeprognosen har ett värde mellan minus två och plus två. Dessa läggs sedan samman till en sammantagen bedömning av arbetsmarknaden för utbildningen. Det ger en skala mellan minus fyra och plus fyra. Poängen överförs sedan till en skala som indikerar om det är lättare eller svårare att få jobb, enligt nedan.

* Poäng < -1 innebär att det är svårare att få jobb.
* Poäng mellan -1 och 1 innebär oförändrad arbetsmarknad.
* Poäng > 1 innebär att det är lättare att få jobb.

För utbudet sätts poängen så att utbildningen får 2 poäng om det är lättare att få jobb och minus två om det är svårare att få jobb. Är arbetsmarknaden oförändrad sätt noll poäng. Observera att ett minskat utbud innebär en positiv poäng.

Efterfrågans två variabler får var för sig poäng mellan minus ett och plus ett. Plus ett innebär att det är lättare att få jobb och minus ett att det är svårare att få jobb. Poängtalen läggs samman för ett sammanlagd poäng för efterfrågan. Poäng större än noll innebär att det är lättare att få jobb och mindre än noll att det är svårare att få jobb.


