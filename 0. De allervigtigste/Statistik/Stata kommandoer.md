#flashcards/5/Statistik 


## Deskriptiv statistik

| Værdi      | Kommando                                                                |
| ---------- | ----------------------------------------------------------------------- |
| Gennemsnit | mean "variabel"<br>summarize "variabel"<br>summarize "variabel", detail |
| Median     | summarize "variabel", detail                                            |
| Modus      |                                                                         |
| Frekvens   | tabulate "variabel"                                                     |
| Andel      | tabulate "variabel"                                                     |
## Normalfordeling og konfidensintervaller

| Værdi                        | Kommando                                                                               | **Yderligere kommentare**                                                                                                                                         |
| ---------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Standart deviation           | summarize "variabel"<br>summarize "variabel", detail                                   | Tilføj "quietly" hvis tabellen ikke skal frem                                                                                                                     |
| Referenceinterval            | centile "variabel"<br><br>display r(mean) - 1.96*r(sd) og display r(mean) + 1.96*r(sd) | tilføj ", centile(specfikke værdier)" for at vælge de specifikke værdier, de adskille saf ","<br><br>Man skal lave en summarize før  man hører en display r(mean) |
| Standart error               | mean "variabel"                                                                        |                                                                                                                                                                   |
| Konfidensinterval            | mean "variabel"                                                                        |                                                                                                                                                                   |
| Andel prøver under afvigelse | display normal(z)                                                                      | Tabelværdi<br>Finder arealet under en del af kurven                                                                                                               |
| [[Shapiro-Wilk-test]]        | swilk "variabel"                                                                       |                                                                                                                                                                   |
| sktest                       | sktest "variabel"                                                                      | Bruges til test af normalfordeling (prob>chi2 = p-værdi, ligesom ved shapiro wilk test)                                                                           |
| Levenes test                 | robvar "variabel 1", by("variabel 2")                                                  | Bruegs til at teste for varians                                                                                                                                   |

#### Binorminalfordelingen
| Værdi                    | Kommando                        | **Yderligere kommentare**                                                                                                                                  |
| ------------------------ | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sandsynlighed for "træk" | display binorminal(n,x,p)       | n er total antal "træk"<br>x er antallet af det specifikke træk man går efter<br>p er sansynligheden for at lave det specifikke træk hver gang man trækker |
| Wald-test                | ci proportinos "variabel", wald |                                                                                                                                                            |
|                          |                                 |                                                                                                                                                            |
## Signifikanstest
| Værdi                               | Kommando                                                 | **Yderligere kommentare**                                                        |
| ----------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------- |
| z-test udfra værdier                | ztesti $\bar{x_1}$ $n_1$ $SD_1$ $\bar{x_2}$ $n_2$ $SD_2$ | INGEN PARANTES ELLER KOMMA                                                       |
| z-test fra datasæt                  | ztest "variabel 1", by("variabel 2") sd1(SD1) sd2(SD2)   | Man kan skrive standartdeviatonerne direkte ind eller man kan definere dem først |
| z-test andele                       | prtest "variabel 1" by "variabel 2"                      |                                                                                  |
| one way t-test                      | ttesti n $\bar{x}$ SD $\mu_{forventet}$                  |                                                                                  |
| Parret t-test                       | ttest "variabel før" == "variabel efter"                 | kan gøre smed "=" i stedet for "=="                                              |
| Uparret t-test (ens varians)        | ttest "variabel 1", by("variabel 2")                     |                                                                                  |
| Uparret t-test (forskellig varians) | ttest "variabel 1", by("variabel 2") unequal             |                                                                                  |
| One way ANOVA                       | oneway "variabel 1" "variabel 2", bonferroni             |                                                                                  |
|                                     |                                                          |                                                                                  |
## Non parametriske test
| Test                     | Kommando                               | **Yderligere kommentare**                                                        |
| ------------------------ | -------------------------------------- | -------------------------------------------------------------------------------- |
| Wilcoxon signed rank sum | signrank "variabel" = 0                | Hvis den bruges som parret t-test skal de 2 variabelr trækkes fra hinanden først |
| Mann-Whitney             | ranksom "variabel 1", by("variabel 2") |                                                                                  |
| Kruskal-Wallis test      | kwallis "variabel 1", by("variabel 2") |                                                                                  |
| Kendall tau test         | ktau "Variabel 1" "Variabel 2"         |                                                                                  |
| Sperman rho test         | sperman "Variabel 1" "Variabel 2"      |                                                                                  |
## Regression
| Test/værdi                                | Kommando                            | **Yderligere kommentare**                                                                                                            |
| ----------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Lineær regression                         | regress "variabel Y" "variabel X"   | Der kan tilføjes flere variabelr til "x" bare ved et mellemrum                                                                       |
| Logistisk regression                      | logistic "Varibel Y "Variabel X"    | Der kan tilføjes flere variabelr til "x" bare ved et mellemrum<br>Tilføj, coef for at få hældningskoefficient i stedet for oddsratio |
| Regn som norminale/ordniale variabler     | i."variabel"<br>                    |                                                                                                                                      |
| Overblik ved normianle/ordinale variabler | , base                              | Til sidst                                                                                                                            |
| Lige linje på plot                        | lfit "variabel 1" "variabel 2"      |                                                                                                                                      |
| r^2 værdi                                 | correlate "variabel 1" "variabel 2" |                                                                                                                                      |
## Overlevelsesanalyse
| Test/værdi                       | Kommando                                       | **Yderligere kommentare** |
| -------------------------------- | ---------------------------------------------- | ------------------------- |
| Definer data som overlevesesdata | stset "tidsvariabel", failure ("dødsvariabel") |                           |
| Kaplan-Meier-kurve               | sts graph, by("variabel)                       |                           |
|                                  | sts test jobgrade                              |                           |
|                                  | stcox "variabel"                               | base til sidst er godt    |
![[Pasted image 20261217105712.png]]
## Krydstabulering
| Test/værdi                                         | Kommando                    | **Yderligere kommentare**                                                                                              |
| -------------------------------------------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Diverse "general" info om variblen og variabeltype | describe "variabel"         | Kan tilføjes flere variabler bagefter                                                                                  |
| $\chi^2$                                           | , chi                       | (efter tabulate)<br>"expected" kan tilføjes for at få forventet værdier                                                |
| rækkeprocenter                                     | , row                       | (efter tabulate)                                                                                                       |
| Risiko ratio (udfra datasæt)<br>Risiko diference   | cs "variabel 1" "variabel2" |                                                                                                                        |
| RIsiko ratio (udfra tabel)                         | csi (a b c d)               | a,b,,d er værdierne i de 4 felter i tabellen (efter læseretning som udgangspunkt)                                      |
| odds ratio (udfra datasæt)                         | cc "variabel 1" "variabel2" |                                                                                                                        |
| odds ratio (udfra tabel)                           | cci (a b c d)               | a,b,,d er værdierne i de 4 felter i tabellen (efter læseretning som udgangspunkt)<br>Tilføj , woolf (ved ikke hvorfor) |
|                                                    |                             |                                                                                                                        |
![[Pasted image 20261217161625.png]]
## Plots

| Plot        | Kommando                              | Ydderligere kommentare                                                                  |
| ----------- | ------------------------------------- | --------------------------------------------------------------------------------------- |
| Histogram   | histogram "variabel"                  | Tilføj "normal" for at tilføje en normalkurve                                           |
| Boxplot     | graph box "variabel"                  |                                                                                         |
| Scatterplot | graph matrix "variabel 1" "variabel 2 |                                                                                         |
| Normalplot  | qnorm "variabel"                      | Bøjningsretning bedømmer skævhed, opadbøjning = højreskæv<br>Nedadbøjning = venstreskæv |
## Indsæt data

## Tilfældige kommandoer

| Funktion                          | Kommando                                                 | Ydderligere kommentage                                                           |
| --------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Ændring af data                   | replace "variabel" = "variabel" regneopperation          | Regneopperation eks +2                                                           |
| Ny variabel udfra andre variabler | gen "ny variabel" = gamle variabler og regneopperationer | Eks "gen delta = placebo – pronethaol"                                           |
| Definer værdi                     | local "navn" = værdi                                     | Værdi kan eks være r(mean) eller lignedne taget fra en tabel                     |
| Tabel udfra 2 variabler           | "tabeltype" "variabel 1 " if "variabel 2" == værdi<br>   | tabeltypen er fx summarize eller mean<br>værdien vil oftest være enten 0 eller 1 |
| Tabel udfra 2 variabler           | Bysort "variabel 1", sort: "tabeltype" "variabel 2"      |                                                                                  |
| Slet variabel                     | drop "variabel"                                          | Kan tilføjes flere variabler bagefter                                            |
