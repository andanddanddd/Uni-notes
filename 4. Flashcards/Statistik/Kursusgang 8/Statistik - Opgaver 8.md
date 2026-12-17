#flashcards/5/Statistik [[Dag8_oevelser_E26.pdf]]

## Opgave C
- #### C1 Indlæs eksamen_F24.dta, og se på variablene. Hvad er tid nul, hændelse og censurering her? En deltager har chd = 0 og pyar = 12: Hvad kan der være sket? Hvornår ville det være et problem for analysen? 
- #### C2 Deklarér data som overlevelsesdata. Hvor mange døde af hjertesygdom, og hvor mange personår er der i alt? 
- #### C3 Tegn Kaplan-Meier-kurver for de fire jobgrade-grupper, og beskriv, hvad de viser. Hvorfor ligger kurverne så højt? 
	- ![[Pasted image 20261217102722.png]]
	- ![[Pasted image 20261217102709.png]]
- #### C4 Aflæs den andel, der er i live uden CHD-død efter 25 år i jobgrade 1 og 4, og tjek med sts list, at(). Hvorfor kan median overlevelsestiden ikke estimeres her? 
	![[Pasted image 20261217094649.png]]
- #### C5 Opstil en relevant nulhypotese, og lav en formel test. Angiv df, og fortolk. Ved I nu, hvilke grupper der adskiller sig?
## Opgave D

- #### D1 Lav en Cox-regression med jobgrade som kategorisk variabel. Hvad er referencegruppen? Fortolk de tre HR med 95%-CI i én sætning hver. 
	- ![[Pasted image 20261217094405.png]]
	- HR stiger når man går jobgrader "ned", p-værdier er lave og konfidensintervallerne indeholder ikke 0 så de er alle statistisk signifikante
- #### D2 Beregn ud fra C4 risikoen for at dø af hjertesygdom inden 25 år, 1 − S(25), i jobgrade 1 og 4, og forholdet mellem dem. Sammenlign med HR for jobgrade 4. Hvorfor er tallene ikke ens – og hvornår ville de være tæt på hinanden? 
	$$H_{JB1}=1-S(25)=1-0.89=11\%$$
	$$H_{JB4}=1-S(25)=1-0.75=25\%$$  $$RR=\frac{0.25}{0.11}=2.3$$
	HR (2.8) og RR (2.3) er ikke ens eftersom RR tager højde for alt der er sket i 25 år mens HR kun tager risikoen lige nu (HR kan ses som nuværende hældning mens RR kan ses som integralet indtil nu)
- #### D3 Kan alder være en confounder for sammenhængen mellem jobgrade og CHD-død? Gå de tre kriterier igennem, og tjek dem i data: Er alder skævt fordelt mellem jobgrade-grupperne (tabstat)? Er alder en risikofaktor (stcox age)? Tegn en DAG. 
	- ![[Pasted image 20261217101152.png]]
	![[Pasted image 20261217101737.png]]
	![[Pasted image 20261217101851.png]]
		I begge tabeller ses at dem i gruppe 4 generalt er ældre, derudover ses på HR at alder i sig selv er en risikofaktor, derfor bør en justeret mådel bruges
	
- #### D4 Justér modellen fra D1 for alder. Hvad sker der med HR for jobgrade 3 og 4? Konkludér om confounding – med begrundelse. Fortolk også HR for alder pr. år og pr. 10 år. 
	![[Pasted image 20261217101942.png]]
		Man kan se at HR for jobgrade 3+4 falder væsenligt når der justeres for alder, konfidensintervallerne overlapper ikke med den gamle HR men overlapper med konfidensintervallerne for den gamle HR
	HR for alder er 1.1 år år dvs $1.1^{10}=2.6$ for 10 år
- #### D5 Er betingelsen om proportionale hazards rimelig? Brug KM-kurverne fra C3 og et log-log-plot (stphplot).
	![[Pasted image 20261217102759.png]]
		De krydser ikke hinanden

## Opgave E
En nyopdaget immun-markør på de hvide blodlegemer, Paxlimus, har muligvis betydning for overlevelsen hos folk, der er blevet hjertetransplanteret. I en gruppe af transplanterede har man registreret, om markøren er til stede eller ej, og registreret forløbet hos patienterne. Da sygdommen er sjælden, er det et samarbejde mellem mange lande, og en del patienter censureres fra undersøgelsen undervejs. Der er registreret oplysninger om 172 personer (reeks25_paxlimus.dta). 
#### E1 Redegør for, hvorfor det er relevant at analysere denne form for data med overlevelsesstatistik (frem for fx med logistisk regression). 
- Der er et tidsperspektiv i forhold til forløbet af patienterne, derudover kan man tage højde for censur i en overlevelsesanalyse hvilket man ikke kan ved logaritmisk regression
#### E2 Brug Stata til at fremstille en grafisk beskrivelse af overlevelsen i grupperne med og uden Paxlimus. Aflæs på figuren, hvad 1-års overlevelsen (365 dage) ca. er i de to grupper, og estimér den mediane overlevelse i de to grupper. 
For defineres dataen som overlevelsesdata
	![[Pasted image 20261217103651.png]]
Herefter tegnes en kaplan-Meier kurve med kommandoen "sts graph, by(paxlimus)"
	![[Pasted image 20261217103821.png]]
På kurven kan man se at ca 45% gruppen der har paxlimus-markøreren er i live efter 1 år med en median overlevelsestid på ca 300 dage, mens 65% af gruppen uden paxlimus-markøren er i live efter et år, i gruppen uden paxlimus-markøren kan median overlevelsestid ikke bestemmes da der stadig er mere end 50% i live efter forsøges slutning
#### E3 Foretag en formel test af, om der er forskel på overlevelsen i de to grupper, og fortolk resultatet. 
Her laves en log-rank test
	![[Pasted image 20261217104338.png]]
Man kan se på chi^2 testen at der er en forskel med p<0.05
	
#### E4 Lav en Cox-regression med Paxlimus (model 1) og med Paxlimus og alder (model 2). Navngiv regressionstypen, og fortolk, hvad forekomsten af Paxlimus betyder for dødeligheden. Kan alder antages at være en confounder for Paxlimus' betydning for overlevelsen? Statistik og studiedesign (medicin) · E26 · Dag 8 4 
Coxmodellen
![[Pasted image 20261217104943.png]]
![[Pasted image 20261217105026.png]]
På de 2 billeder over ses 2 cox-modellerm i begge ses at dem med paxlimus.markører har en vlsenlig højere HR end dem uden (begge statistsik signifikant p<0.05 og konfidensintervaller der ikek kydser 0). 
Man kan se at alder har en lille påvirkning på HZ for paxlimus men dette er ikke stort nok til at sige at alder er en konfounder, særligt når man ser på de 2 confidensintervaller (1.10-2.80 og 1.07-2.70) er der meget overlap
#### E5 Hvilke betingelser er der for at bruge denne form for regressionsmodel? Bedøm på baggrund af jeres tidligere svar i opgaven, om I tror, betingelserne er opfyldt.
Proportionelle hazards - På kaplan-meier plottet kan man se at de 2 linjer krydser, dermed er dette ikke opfyldt
Ikke-informativ censurering - Dette vides ikke noget om, i datasættete findes intet om censurering men der står i den indledesde tekst at der er censurering
Uafhængige patienter - Dette må antages