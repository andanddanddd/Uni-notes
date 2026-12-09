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
	Vi førsøgte at regne referenceinterval men missede lidt eftersom det ikke var helt normaltfordelt, centile giver det sted hvor der faktisk er 95% der ligger

**B5**  En dansk jordemoder vil bruge referenceintervallet fra B4 til at vurdere, om et nyfødt barn er usædvanligt lille. Hvad vil I sige til hende? (Tip: se på andelen med lav fødselsvægt og læs databoksen.)
	Stikprøven er ikke representativ
## Del C Konfidensintervaller
## Del D konfidensintervaller
### D1 · I hånden (eksamensformat)

Et nyt blodtrykssænkende middel afprøves. For hver patient måles ændringen i systolisk blodtryk (efter − før) efter 8 uger. Et fald på mindst 5 mmHg regnes for klinisk relevant. I studiet deltager 120 patienter: gennemsnitlig ændring = −8,4 mmHg, SD = 11,0 mmHg.

**D1a**  Beregn SE og 95%-CI for den gennemsnitlige ændring. Formlen skal fremgå. Hvilken variabel skal være (tilnærmelsesvis) normalfordelt, hvis n var lille?
	$$SE=\frac{SD}{\sqrt{n}}=\frac{11.0mmhg}{\sqrt{120}}=1mmhg$$
	$$95\% CL=-8.4mmHg \pm 1.96 \cdot 1mmHg=[-10.4mmHg;-6.4mmHg]$$
	Ændringen skal være normalfordelt, hvorfor??
**D1b**  Viser studiet en klinisk relevant effekt? Brug begge grænser i intervallet.
	Det er klinisk relevant, selv hvis ved den laveste ende af vores konfidensinterval vil det være klinisk relevans

**D1c**  Et pilotstudie med 15 patienter fandt præcis samme gennemsnit og SD. Beregn 95%-CI med t' = 2,14 (df = 14). Hvad kan man nu konkludere om klinisk relevans – og om, hvorvidt der overhovedet er et fald?
	$$CI=\bar{x} \pm t' \cdot \frac{SD}{\sqrt{n}} =-8.4 \pm 2.14 \cdot \frac{11}{\sqrt{15}}=[-14.5;-2.3]$$
	Der er et fald da den ikke krydser 0 men det er ikke klinisk relevant da dele af kondufensintervallet er under 5
**D1d**  Hvorfor skal man bruge t' og ikke z' ved n = 15? Hvor meget for smalt ville intervallet blive med z' = 1,96?
	z' ville give et for smalt interval

**D1e**  Hvor mange patienter skal man have med, hvis intervallets halve bredde (1,96·SE) højst må være 2 mmHg? Tjek jeres svar med cii means.
	$$2>1.96 \cdot \frac{11}{\sqrt{x}},x>117$$

### D2 · Fødselsvægt i Stata

**D2a**  Kør ci means bwt. Beregn samme interval i hånden ud fra summarize med z' = 1,96. Hvorfor er Statas interval en anelse bredere?
	![[Pasted image 20261209104835.png]]
	![[Pasted image 20261209105225.png]]
	$$CI=2944 \pm 1.96 \cdot SE=2944 \pm 1.96 \cdot 53=[2840;3048]$$
	Stata bruger t i stedet for z, hvilket ikke burde gøre en forskel når der er så meget data

**D2b**  Skriv én sætning, der fortolker intervallet, som I ville skrive den til eksamen.
	Konfidensintervvalet er smalt så vi ved ret præcist hvad gennesnittet er

**D2c**  Kør bysort smoke: ci means bwt. De to intervaller overlapper. Betyder det, at der ikke er forskel på fødselsvægten hos rygere og ikke-rygere?
	![[Pasted image 20261209105619.png]]
	Det kræver en seperat test for at finde ud af om der er forskel

**D2d**  Beregn i hånden 95%-CI for forskellen (ikke-rygere − rygere) med SE'erne fra D2c. Hvad konkluderer I? (Test og kommandoen ztesti kommer på dag 4.)

**D2e**  En forskel i fødselsvægt på mindst 200 g regnes for klinisk relevant. Er der evidens for en klinisk relevant forskel mellem børn af rygere og ikke-rygere? Sammenlign med jeres konklusion i D2d.

### D3 · Binomialfordelingen og andele

**D3a**  Antag, at 31 % af børnene har lav fødselsvægt. Hvad er sandsynligheden for, at præcis 3 af 10 nyfødte har lav fødselsvægt? Og for, at mindst én har? Skriv formlen, og tjek med binomial p(n, k, p).
	Præcist 3 børn
		$$P(k)=\frac{n}{k}\cdot p^k \cdot (1-p)^{n-k}$$ Hvor n er antal data, k er det antal vi gerne vil finde ud af hvad sansynligheden er for (i dette tilfælde 3) og p er sansynligheden for udfaldet hver for sig i dette tilfælde 31%
		$$P(3)=\binom {10}{3} \cdot 0.31^3 \cdot (1-0.31)^{10-3}=26\%$$
		![[Pasted image 20261209111316.png]] 
	Mindst 1 barn
		Her findes sandsynligheden for at 0 børn trækkes og trækker det fra 1
		$$1-P(0)=\binom{10}{0}\cdot 0.31^0 \cdot (1-0.31)^{10}=97.7\%$$
		![[Pasted image 20261209111647.png]]

**D3b**  Beregn i hånden 95%-CI for andelen med lav fødselsvægt (low). Tjek først, at np og n(1−p) begge er > 5. Sammenlign med ci proportions low, wald og med det eksakte interval (ci proportions low).
	![[Pasted image 20261209112336.png]]
	![[Pasted image 20261209113046.png]]
	
**D3c**  ★ En lille afdeling har 3 børn med lav fødselsvægt ud af 20. Beregn Wald-intervallet i hånden. Hvad går galt? Sammenlign med cii proportions 20 3.

**D3d**  ★ Beregn 95%-CI for forskellen i andelen med lav fødselsvægt mellem rygere og ikke-rygere ud fra tabulate smoke low, row. Fortolk.
## Del E Skæve data og polypper
## Del F eksempel på eksamensopgave