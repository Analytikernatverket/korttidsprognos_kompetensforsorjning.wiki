# Krav
Modellen körs i SCB:s Monamiljö. Den använder följande tabeller och variabler.
Matchningsdata med 2020 års matchning. Data finns från 2015. Tabellnamnen kan variera och det finns även andra varianter som kan vara levererade. Variabeln ska heta Match_20.

Från Stativ hämtas variablerna;
* PXXXX_LopNr_PersonNr
* Alder
* Kon
* Lan
* Kommun
* AstKommun
* SyssStat
* Sun2000Grp
* sun2020Inr
* sun2000Inr
* ExamAr
* ArbetsInk
* ForvErs
# Installation
Prognosmodellen finns på analytikernätverkets github och kan laddas ner därifrån.

Modellen laddas upp på Mona. Se till att bevara mappstrukturen. Är det problem med att ladda upp så kontakta Monasupporten på [mona@scb.se](mailto:mona@scb.se) så hjälper de er. Bäst är om de kan ladda upp zip-filen så att mappstrukturen bevaras.

_Viktigt_: När filerna är uppladdade så se till att projektnummert i SQL-koden är rätt. Det finns SQL-koder i sql-filerna i mappen SQL.

Det finns också sql-kod i följande R-skript.
I mappen \Modellfiler:
* 1_KoefficientSkattning.R

I mappen \Modellfiler\Delfiler som har sql-kod är; 
* A_utbudsprognos.R,
* B_efterfrågeanalys.R

I Mappen \Modellfiler\Hjälpfiler;
* inlasningStyrvariabler

För att få rätt layout på PowerPointen måste PowerPoint-filen \Korttidsprognos\Modellfiler\Delfiler\E:PowerpointHjälpfiler\mall_utskriftsprognos.potx ändras så att den motsvarar din regions grafiska profil. Gör en backup av orginalfilen så det går att komma tillbaka om det blir fel. Tänk på att textrutorna inte får ändras, då hittar inte skripten var de ska lägga bilderna.

_Tänk på att_ personnummer ibland används i koden och de är också märkta med projektnummer.
# Förberedelser inför körning av prognosen.
Innan modellen körs måste den konfigureras. Det görs i excelfilen styrfil.xlsx som finns i mappen \Modellfiler\Hjälpfiler\. Filen innehåller nedanstående flikar.
## Fliken omrade
Innehåller en tabell med Sveriges samtliga kommuner. De kommuner som inte ska vara med i prognosen får värdet ”Övriga Sverige” i kolumnen ”Regiondel_namn”. För de kommuner som ska vara med skrivs deras regiondel in i kolumnen. Ska kommunen ha en egen prognos så skrivs kommunnamnet in, ska kommunen vara med i en delregion av länet, eller länsöverskridande, så skrivs namnet på länsdelen in, t.ex. ”Norra länet”. Ska prognosen om fatta hela länet skrivs länsnamnet in. Prognosen är flexibel och styrs av de gruppnamn som finns i filen utan begränsning av antalet.
## styrVariabler
Förklarande text finns i fliken. Dessa variabler styr beräkning och resultatpresentation.
## aldersGrupp
Här skriv åldersgrupperna för skattning av koefficienter in. De flesta delregioner är så små att skattningarna måste göras för åldersgrupper. Prognosen görs på enskilda åldrar men använder skattningarna för respektive åldersgrupp.
## Utbildningskoder
Består av två kolumner. sunRuapGrp är sun2000Grp koden och sunRuapGrpNamn är gruppen i klartext. En rad som inte motsvaras av sun2000Grp är 75S, Specialistsjuksköterskeutbildningen. Denna delar upp från Sjuksköterskeutbildning i hårdkod i skriptet. Önskvärt är att hitta en alternativ metod för att identifiera utbildningarna. I denna version används endast sun2000Grp för den finns som tidserie över hela perioden.

Denna flik bör inte ändras.d
## Utbildningsgrupper och UtbildningsgrupperNycklar
Denna tabell kopplar sun2000Grp till en utbildningsgrupp. Nycklarna till koderna finns i fliken UtbildningsgrupperNycklar.
## Befolkningsprognos
Denna flik innehåller antalet 20-åringar i prognoskommunerna enligt befolkningsprognosen. Det kan vara från SCB:s prognos eller en egen. Se bara till att kommunnamnet stämmer med det som finns i omraden.
## Diagramtexter
Texterna som förklarar prognosutvecklingen i powerpointen. Bör inte ändras.
# Förberedande körning.
Först måste SQL-filerna i mappen \SQL köras i den ordning de är numrerade. De ser till att rätt data finns för modellen och att senast tillgängliga data används. Här kan det bli lite fel eftersom Mona-miljön inte ör standardiseras mellan Regionerna. Tänk på att rätt projektnummer måste användas.
Själva prognosarbetet börjaa med att skriptet \Modellfiler\1_KoefficientSkattning.R körs och skapar filen \Konfiguration\koefficienter.xlxs. Vill man påverka hur modellen göra beräkningar är det i denna fil som ändringar görs. De variabler som kan ändras är under fliken Koefficienter: kUtflyttade, kVidareutbildade, kExaminerade, KInflyttade. Dessa koefficienter motsvarar andelar av populationen.
Under fliken Aldersintrade kan mAldersIntrade ändras. Den visar andelen av tjugoåringar som har en viss utbildning. Variabeln används för att beräkna åldersinträde.
Fliken syssGrad används inte.
# Prognoskörningen
Själva prognosarbetet börjar med att skriptet \Modellfiler\1_KoefficientSkattning.R körs och skapar filen \Konfiguration\koefficienter.xlxs. Vill man påverka hur modellen gör beräkningarna är det i denna fil som ändringar görs. De variabler som kan ändras är under fliken Koefficienter: kUtflyttade, kVidareutbildade, kExaminerade, KInflyttade. Dessa koefficienter motsvarar andelar av populationen.
Under fliken Aldersintrade kan mAldersIntrade ändras. Den visar andelen av tjugoåringar som har en viss utbildning. Variabeln används för att beräkna åldersinträde.

Fliken syssGrad används inte.

Prognosen körs sedan med skriptet \Modellfiler\2_Prognoskörning och tar cirka 11 minuter för Skåne län.
Resultatfilerna finns under \Resultatfiler och består av excel-filer med prognosdata och en powerpoint för varje regiondel där utbildningsprognoserna presenteras för varje regiondel.