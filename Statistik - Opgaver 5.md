#flashcards/5/Statistik 

## Opgave 1

I et længerevarende forskningsstudie vil forskerne teste om den gennemsnitlige alder i to undersøgte patientgrupper er ens. Nedenstående tabel viser alder ved indtrædelse i projektet for de ti patienter, 5 der er tilfældigt udvalgt til hver af de to grupper i studiet. Forklar hvordan du er nået frem til dine svar.

Testresultater:

| **Gruppe 0** | **Gruppe 1** |
| ------------ | ------------ |
| 44           | 56           |
| 50           | 59           |
| 62           | 67           |
| 72           | 75           |
| 77           | 80           |

#### a)       
Udvælg en hensigtsmæssig statistisk test, der kan teste om den gennemsnitlige alder i de to grupper er ens. Testens signifikansniveau, α, skal være 0.05. Forklar hvorfor den valgte statistiske test er den mest hensigtsmæssige.
	Uparret T-test da grupperne er små men uafhængige
	Det tyder på at begge grupper er normalfordelt
		![[Pasted image 20261211083301.png]]
		![[Pasted image 20261211083327.png]]
		![[Pasted image 20261211084520.png]]
		![[Pasted image 20261211084536.png]]
	Variansen er ens mellem de 2 grupper
		![[Pasted image 20261211084934.png]]
	
#### b)      
Hvad er H0 og HA for testen
	$$H0=\mu_0=\mu_1$$$$H1=\mu_0 \neq \mu_1$$


#### c)      
Udfør testen i Stata, angiv resultatet af testen og fortolk testens resultat.
	![[Pasted image 20261211083846.png]]
	P=4.3 og h0 kan derfor ikke afvises

## Opgave 2
10 women recorded their dietary intake (in kJ) over 10 pre-menstrual and 10 post-menstrual days. The purpose of the study was to investigate whether mean dietary intake over the 10 days differed between pre- and post-menstrual days.

Datasæt tilgængeligt på Moodle: prepost_menstr diet.dta

#### a)       
Udvælg en hensigtsmæssig statistisk test, der kan teste om den gennemsnitlige ernæringsindtag var forskellige mellem præ- og post-menstruelle registreringer. Forklar hvorfor den valgte statistiske test er den mest hensigtsmæssige.
	Parret t-test da vi har samme enheder 2 gange
	Forskellen sker normalfordelt ud
		![[Pasted image 20261211085852.png]]
		![[Pasted image 20261211085910.png]]
	

#### b)      Definer hypotesen for testen samt specificer et passende signifikansniveau.
	$$H0=\mu_{før-efter}=0$$$$H0=\mu_{før-efter} \neq 0$$
	$\alpha =0.05$
	

#### **_c)_**       Udfør testen i Stata, angiv resultatet af testen og fortolk testens resultat.
	![[Pasted image 20261211090110.png]]
	Meget lav p-værdi

#### **_d)_**      
Hvad er niveauet af evidens mod H0? Er P-værdien i sig selv tilstrækkelig til at vurdere studiets resultat?
	Man skal også kigge på konfidensintervallet for at se om resultatet e rrelevant men med så lav en p-værdi kan vi i det mindste se at der er en forskel

## Opgave 3
Som en del af et randomiseret kontrolleret studie (et RCT) vil forskerne gerne undersøge om den gennemsnitlige iltmætning er forskellig imellem studiets tre grupper af patienter. De tre grupper patienter er blevet randomiseret til at modtage en af to behandlinger med henblik på at øge deres lungestatus målt ved iltmætning i procent (grupper: Treatment1 eller Treatment2) eller en placebobehandling som kontrolgruppe (gruppe: Placebo). En gennemsnitlig forskel på 5 % forventes af have klinisk relevans. Derfor vil undersøgerne gerne have udført en one-way ANOVA og post-hoc test til at sammenligne gennemsnitlig iltmætning imellem grupperne. Undersøgerne ville anvende et signifikansniveau på α = 0.05.

#### a)       
Er one-way ANOVA efterfulgt af post-hoc korrekt at anvende? Udfør de nødvendige analyser til at støtte argumenter for dit svar.
	Variansen er ens mellem grupper
		![[Pasted image 20261211090825.png]]
	De er normalfordelte
		![[Pasted image 20261211091603.png]]
		![[Pasted image 20261211091618.png]]
		![[Pasted image 20261211091633.png]]

b)      Udfør testen og fortolk testens resultat, herunder om eventuelle forskelle er relevante.
	![[Pasted image 20261211092039.png]]
	![[Pasted image 20261211092018.png]]

## Opgave 4
![[Pasted image 20261211092128.png]]

Forfatterne konkluderede ud fra ovenstående tabel at ’Conventional semen analysis may be too insensitive an indicator of high fertility’

Angiv ud for hver påstand om den er sand eller falsk. Argumenter gerne:

1. Tabellen ville være mere informativ hvis de beregnede P-værdier blev rapporteret.
2. T-testen er vigtig for forfatternes konklusion.
3. Det er sandsynligt at antal sædceller følgeren normalfordeling.