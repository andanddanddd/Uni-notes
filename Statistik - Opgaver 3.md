#flashcards/5/Statistik [[Forelæsning - Normalfordeling og konfidensintervaller]] [[Statistik - OPgaver kursusgang 3.pdf]]

## Del A begreber

- **A1**  Hvis man firedobler stikprøvestørrelsen, bliver 95%-konfidensintervallet for middelværdien cirka halvt så bredt.
	- Sandt
	- SD ændres ikke men SE gør, og jo lavere SE jo lavere CI
	- $SE=\frac{SD}{\sqrt{n}}$ Hvis n ganges med 4 får vi $$SE=\frac{SD}{\sqrt{n*4}}=>\frac{SD}{\sqrt{n}*\sqrt{4}}=>0.5 * SD=\frac{SE}{\sqrt{n}}$$
- **A2**  Hvis man firedobler stikprøvestørrelsen, bliver standardafvigelsen cirka halvt så stor.
	- Falsk
	- SD er afhængig af dataen (spredningen) ikke datastørrelsen
- **A3**  I en stor stikprøve ligger ca. 95 % af observationerne inden for x̄ ± 1,96·SE.
	- Falsk
	- 95% af observationerne ligger indenfor  x̄ ± 1,96·SD
	- SD ikke SE
- **A4**  Et 95%-CI for gennemsnitlig fødselsvægt på 2840–3049 g betyder, at 95 % af de nyfødte vejer mellem 2840 og 3049 g.
	- Falsk
	- 95% ligger indenfor 95% referenceinterval
- **A5**  Med n = 200 kan vi beregne et 95%-CI for middelværdien med z' = 1,96, selvom data er lidt skæve.
	- Sandt
	- Stikprøven er stor nok til at 95% af dataen vil være normalfordelt, dvs der er en lang hale som alligevel
- **A6**  Tallet 1,96 i et 95%-CI afhænger af, hvor mange personer der er i stikprøven.
	- Falsk
- **A7**  Shapiro-Wilk giver p = 0,30. Det beviser, at data er normalfordelte.
	- Falsk
	- Det tyer på at de er normalfordelte men vi ved det ik, særligt hvis n er lav
- **A8**  Når man sammenligner to grupper, skal alle observationerne samlet være normalfordelte. Ved to målinger på samme person (før/efter) skal begge målinger være normalfordelte.
	- Falsk
	- Grupperne skal være normalfordelte hver for sig
## Del B Normalfordeling
**B1**  Vurdér, om fødselsvægt (bwt) kan antages at være normalfordelt. Brug histogram med normalfordelingskurve, normalfordelingsplot og Shapiro-Wilk, og skriv en samlet konklusion på 2–3 linjer.
	På begge plots ligner det at dataen er nomalfordelt, derudover har shapiro-wilk-testen en p-værdi på over 0.05 hvilket igentyder på at de er noamlfordelt
	![[Pasted image 20261208104536.png]]
	![[Pasted image 20261208104720.png]]
	![[Pasted image 20261208105100.png]]



**B2**  Antag, at fødselsvægten er normalfordelt med gennemsnit og SD fra summarize. Beregn i hånden z for 2500 g. Hvor stor en andel af de nyfødte forventer modellen vejer under 2500 g? Og hvor stor en andel mellem 2500 og 4000 g? (Find Φ(z) med display normal(z).)
	![[Pasted image 20261209101212.png]]
	$$z=\frac{2500-2944}{727}=-0.61$$
	![[Pasted image 20261209101441.png]]
	Det betyder at vi forventer af 27% af nyfødte vejer under 2500g

**B3**  Sammenlign med den observerede andel (tabulate low). Hvor godt passer modellen her, hvor det er halen af fordelingen, der tæller?
	![[Pasted image 20261209101526.png]]
	1 tilsvarer lav fødeslsvæg, dvs vi underestmierede det hvilket tyder på at dataen ikke var helt normalfordelt

**B4**  Beregn et 95%-referenceinterval for fødselsvægt – først i hånden, derefter i Stata med de gemte resultater r(mean) og r(sd) efter summarize (så slipper I for at taste tal af). Sammenlign med 2,5- og 97,5-percentilen (centile). Hvad beskriver et referenceinterval – og hvad gør det ikke?
	$$RI=2944 \pm 1.96 \cdot 729= [1515;4372]$$
	![[Pasted image 20261209101924.png]]

**B5**  En dansk jordemoder vil bruge referenceintervallet fra B4 til at vurdere, om et nyfødt barn er usædvanligt lille. Hvad vil I sige til hende? (Tip: se på andelen med lav fødselsvægt og læs databoksen.)
## Del C Konfidensintervaller
## Del D konfidensintervaller
## Del E Skæve data og polypper
## Del F eksempel på eksamensopgave