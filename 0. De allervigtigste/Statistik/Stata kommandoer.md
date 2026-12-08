#flashcards/5/Statistik 


## Deskriptiv statistik

| Værdi               | Kommando                                                                |
| ------------------- | ----------------------------------------------------------------------- |
| Gennemsnit          | mean "variabel"<br>summarize "variabel"<br>summarize "variabel", detail |
| Median              | summarize "variabel", detail                                            |
| Modus               |                                                                         |
## Normalfordeling og konfidensintervaller

| Værdi                        | Kommando                                             | **Yderligere kommentare** |
| ---------------------------- | ---------------------------------------------------- | ------------------------- |
| Standart deviation           | summarize "variabel"<br>summarize "variabel", detail |                           |
| Referenceinterval            |                                                      |                           |
| Standart error               | mean "variabel"                                      |                           |
| Konfidensinterval            | mean "variabel"                                      |                           |
| Andel prøver under afvigelse | display normal(z)                                    | Tabelværdi                |
| Shapiro-Wilk-test            | tabulate "variabel"                                  |                           |
## Plots

| Plot        | Kommando                              | Ydderligere kommentare                        |
| ----------- | ------------------------------------- | --------------------------------------------- |
| Histogram   | histogram "variabel"                  | Tilføj "normal" for at tilføje en normalkurve |
| Boxplot     | graph box "variabel"                  |                                               |
| Scatterplot | graph matrix "variabel 1" "variabel 2 |                                               |
|             | qnorm "variabel"                      |                                               |
## Indsæt data

## Tilfældige kommandoer

| Funktion        | Kommando                                        | Ydderligere kommentage |
| --------------- | ----------------------------------------------- | ---------------------- |
| Ændring af data | replace "variabel" = "variabel" regneopperation | Regneopperation eks +2 |
|                 |                                                 |                        |
