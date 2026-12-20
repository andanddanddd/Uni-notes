#flashcards/5/Statistik [[opgaver statistik 10.pdf]]

## Opgave 1

Vi deltager i en projektgruppe, der ønsker at undersøge om der er forskel i mængden af et bestemt protein i urinen hos mænd og kvinder. 

Projektlederen har vurderet at en relevant forskel som vi ikke vil overse er 0,25 mikrogram/l. Fra litteraturen ved vi at fordelingen er tilnærmelsesvis normalfordelt. Proteinet har forskellig spredning (σ) i de to køn, i den ene gruppe 0,67 og i den anden 0,45. Vi vælger konventionelt alfa på 0,05 og beta på 0,10 

Computeren er i stykker og der bliver rykket for et svar, så beregningen udføres i hånden.

$$n_{pr gruppe}=\frac{(u+v)^2 \cdot(SD_1^2+SD_2^2)}{(\bar{x_1}-\bar{x_2})^2}=\frac{(1.28+1.96)^2 \cdot(0.67^2+0.45^2)}{0.25^2}=110$$
Dvs der skal være 110 personer pr gruppe for at opnå den ønsede styrke

## Opgave 2
Nu virker computeren igen.
Gentag analysen af opgave 1 fra Stata [oprindelige opgave i G*Power].
![[Pasted image 20261218123425.png]]
Projektlederen mener det vil tage alt for lang tid at få samlet dem sammen og der er nok større forskel på mænd og kvinder, hvor stor en forskel kan han forvente at identificere hvis gruppen i alt kan undersøge 100 personer, ligeligt fordelt?
$$n_{pr gruppe}=\frac{(u+v)^2 \cdot(SD_1^2+SD_2^2)}{(\bar{x_1}-\bar{x_2})^2}=50=\frac{(1.28+1.96)^2 \cdot (0.67^2+0.45^2)}{(\bar{x_1}-\bar{x_2})^2}$$
	Nej

![[Pasted image 20261218123919.png]]
Projektet går i gang og det lykkes kun at måle hos 40 mænd og 50 kvinder, til gengæld var SD noget højere end forventet, nemlig 0,75 i begge grupper. Hos mændene er gennemsnittet 1,45 mikrogram/l, hos kvinderne 1,85 mikrogram/l. Hvad var styrken i undersøgelsen (1‐beta) – og hvad betyder det?
![[Pasted image 20261218124203.png]]

Styrken var 70% (dvs) ![[Pasted image 20261218124454.png]]
Herefter kan laves t-test (eftersom varians nu er det samme)

## Opgave 3
Vi vil undersøge forekomsten af kløe efter udsættelse for vaskepulver. Vi tror på baggrund af litteraturen at forekomsten (prævalensen) er 10% i den almindelige befolkning og vil nu undersøge om forekomsten hos en gruppe, der er udsat for et bestemt vaskepulver er øget. 

Prævalens er en proportion (andel, procentandel), den findes i Stata under >proportions>two independent samples (brug Chi‐squared eller likelihood‐ratio test). [tidligere G*Power under ”Exact”]. 

Hvor store grupper skal vi have hvis vi vil undersøge om forekomsten er 50% forøget i gruppen der bruger vaskepulver? 
![[Pasted image 20261218125228.png]]

Vi har svært ved at finde så mange der bruger det bestemte vaskepulver. Hvad sker der hvis vi vil undersøge færre med vaskepulver og til gengæld ser flere fra den almindelige befolkning? 

Vi kan f.eks. sætte andelen til 5:1, hvad betyder det for størrelsen af undersøgelsen?
![[Pasted image 20261218125414.png]]
![[Pasted image 20261218125513.png]]