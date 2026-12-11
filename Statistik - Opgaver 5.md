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


c)       Udfør testen i Stata, angiv resultatet af testen og fortolk testens resultat.
	![[Pasted image 20261211083846.png]]
	P=4.3 og h0 kan derfor ikke afvises

## Opgave 2
10 women recorded their dietary intake (in kJ) over 10 pre-menstrual and 10 post-menstrual days. The purpose of the study was to investigate whether mean dietary intake over the 10 days differed between pre- and post-menstrual days.

Datasæt tilgængeligt på Moodle: prepost_menstr diet.dta

a)       Udvælg en hensigtsmæssig statistisk test, der kan teste om den gennemsnitlige ernæringsindtag var forskellige mellem præ- og post-menstruelle registreringer. Forklar hvorfor den valgte statistiske test er den mest hensigtsmæssige.
	Parret t-test da vi har samme enheder 2 gange

b)      Definer hypotesen for testen samt specificer et passende signifikansniveau.
	$$H0=\mu_{før-efter}=0$$$$H1=\mu_0 \neq \mu_1$$
	$\alpha =0.05$
	

**_c)_**       Udfør testen i Stata, angiv resultatet af testen og fortolk testens resultat.

**_d)_**      Hvad er niveauet af evidens mod H0? Er P-værdien i sig selv tilstrækkelig til at vurdere studiets resultat?