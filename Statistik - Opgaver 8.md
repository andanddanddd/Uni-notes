#flashcards/5/Statistik [[Dag8_oevelser_E26.pdf]]

## Opgave C
- #### C1 Indlæs eksamen_F24.dta, og se på variablene. Hvad er tid nul, hændelse og censurering her? En deltager har chd = 0 og pyar = 12: Hvad kan der være sket? Hvornår ville det være et problem for analysen? 
- #### C2 Deklarér data som overlevelsesdata. Hvor mange døde af hjertesygdom, og hvor mange personår er der i alt? 
- #### C3 Tegn Kaplan-Meier-kurver for de fire jobgrade-grupper, og beskriv, hvad de viser. Hvorfor ligger kurverne så højt? 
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
	HR for alder er 1.1 år år dvs $1.1^{10}$
#### D5 Er betingelsen om proportionale hazards rimelig? Brug KM-kurverne fra C3 og et log-log-plot (stphplot).