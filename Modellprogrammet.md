Hela modellen finns samlad i en projektfil i roten av installationen. Filen Korttidsprognos.Rproj är gjort i R-studio. Alla R-skript är dokumenterade i koden för att göra det lätt att följa.

Modellen är organiserad i mappar enligt följande struktur:
* Konfiguration
* * styrfil.xlsx

* Modellfiler

* * 1_KoefficientSkattning.R

* * 2_Prognoskörning

* * * Delfiler

* * * E_PowerpointHjälpfiler

* * * * fskapa_dia.R

* * * * fskapa_flodesdiagram.R

* * * * ftrafikljus_texter.R

* * * * ftrafikljusdia2.R

* * * * mall_utbildningsprognos.potx

* * * * theme_skane_mod-R

* * * A_utbudsprognos.R

* * * B_efterfrågeanalys.R

* * * C_poangbedömning.R

* * * D_Rapporttabell.R

* * * E_skapa_powerpoint.R

* * * * Hjälpfiler

* * * * * inlasningStyrvariabler.R

* Resultatfiler

* SQL

* * A.KP_Match_20.sql

* * B.KP_Stativ.sql

* * C.KP_utbTillhorighet.sql

* * D.KP_indataFlode.sql

* * E.KP_syssPerUtbGrp.sql

* tmpFiler

Mapparna Resultatfiler och tmpFiler är tomma och fylls med resultat när prognosen körs. Filer i mappen tmpFiler raderas efter köring. I Resultatfiler finns powerpointpresentationerna och två resultatfiler. En som sammanfattar resultaten, prognosresultat.xlsx, och en stor fil där hela flödet uppdelat på ålder och prognos år finns, prognosresultat_år_ålder.xlsx. Den senare är stor och det kan vara svårt att ladda ner den från Mona. Därför är den separerad från prognosresultat.xlsx.

I mappen Konfiguration finns styrfil.xlsx, vilken beskrivs i användarmanualen.

Mappen Modellfiler innehåller hela prognosprogrammet. I mappen finns två undermappar, Delfiler och Hjälpfiler samt två filer 1_KoefficientSkattning.R och 2_Prognoskörning.R. Den första används för att skatta koefficienter för utbudsprognosen och den andra används för att köra prognosen.

I undermappen Hjälpfiler finns inlasningStyrvariabler.R som läser in filen styrfil.xlsx till prognosmodellen. Den läses in i varje underfil så att beräkningarna sker utifrån samma villkor.

I undermappen Delfiler finns filerna som innehåller koden till prognosmodellen. De är uppdelade efter funktion för att underlätta underhåll av koden. De körs genom anrop från 2_Prognoskörning, men kan även köras individuellt för vid utveckling eller för att förstå vad koden gör.
Undermappen Delfiler har en undermapp, E_PowerpointHjälpfiler. Dessa filer är till för att underlätta produktionen av diagramen i prognosresultatet. Två filer är viktiga att känna till;

1.	mall_utbildningsprognos.potx
2.	theme_skane_mod.R

_mall_utbildningsprognos.potx_ är en powerpointfil som innehåller platshållare för diagram och texter som genereras av E_skapa_powerpoint och utseendet för den slutliga ppt-bilden. Platshållarna ska inte ändras, däremot kan utseendet anpassas till organisationen som gör prognosen.

_theme_skane_mod.R_ innehåller de färger som ska användas när diagrammen görs av koden.

Mappen SQL innehåller de sql-skript som sätter upp data i Monas sql-server för prognosanvändningen. Skripten körs innan prognosarbetet börjas och körs i bokstavsordning.

SQL-skriptet A.KP_Match_20.sql gör en vy med en tidserie från 2015 som innehåller personnummer och individens matchning. Vyn heter Pxxxx.KP_Match_20 där Pxxxx är projektnummert. Eftersom denna variabel inte finns i stativ utan är en separat beställning är det viktigt att kontrollera skriptet mot de filer som innehåller Match_20 variabeln i aktuell Monamiljö.

Skriptet B.KP_Stativ.sql skapar en tidserie vy från Stativdatabasen med de kolumner som behövs för prognosmodellen. Dessa ska vara rätt standardiserade så det ska räcka med att ändra projektnummer till rätt projekt. Vyn heter Pxxxx.KP_stativ

C.KP_utbTillhorighet.sql skapar en tabell med individens utbildning. Det skripet gör är att separera dela upp gruppen sjuksköterskor till en allmän och en specialiserad utbildning. Detta skript kan även användas i utveckling om andra grupper ska användas. Tabellen heter Pxxxx.KP_utbTillhorighet.

Skriptet D.KP_IndataFlöde skapar en tabell, Pxxxx.KP_IndataFlode, som visar individens förändrade status i bostadskommun, utbildning och ålder mellan två år. Filen är basen för prognosen av utbildningsflöden.

E_KP_syssPerUtbGrp skapar en tabell, Pxxxx.KP_syssPerUtbGrp, med förvärvsgraden för respektive utbildning, ålder och kommun. Detta är fortfarande experimentellt och ännu inte implementerat i prognosmodellen. Skriptet måste dock köras för det finns vissa anrop till tabellen i prognoskoden.
