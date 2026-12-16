#flashcards/5/Statistik [[regression_opgave1 (kursusgang 7).pdf]]

## Opgave 1
v.75 = vægt
v. 76 = højde
kon ) køn
v1 = selvvurderet helvbred

- #### Opstil en lineær regression for vægt som følge af helbredstilstand, med samtidig inddragelse af højde og køn.
	Lav regression udfra alle 4 variabler
	![[Pasted image 20261216090414.png]]
	$$\text{vægt}=\alpha+\beta_1x_1+\beta_2x_2 ...=-49.8+2.0\cdot (God(0/1))+3.7\cdot (Nogenlunde(0/1))+5.4\cdot (Dårlig (0/1))+1.9\cdot (Meget dårlig(0/1)-5.7\cdot (køn ((0/1))+0.71 \cdot højdre$$
- #### Bemærk at helbredstilstand er ordinal med 5 svarkategorier. Tjek muligheden for at håndtere dette i boxen. Fortolk resultatet.
	- Kvinder vejer i gennemsnit 5.7 kg mindre end mænd, dem der vejer mest er dem med dårligt selvvurderet helbred (5.4 kg mere end dem med selvvurdert meget god helbred), Hver gang man vokser 1cm bliver man 0.7 kg tungere
- #### Hvorfor inddrager vi højde og køn i modellen?
	- De agere konfoundere
- #### Havde de to variable betydning for forståelsen af hvad helbredstilstand betød for vægten (sammenlign en justeret og en ujusteret model).'
	- ![[Pasted image 20261216091157.png]]
	- Man kan se at køn og højde "udjævner" selvvurderet helbreds effekt på vægt
- #### Hvis nu sammenhængen var omvendt (at vægt medførte dårligt helbred) kunne vi måske en regressionsmodel. Det kan ikke være en lineær regression (hvorfor?).
	- Man kan ikke have normianl variabel på y-aksen ved lineær regression, i stedet laves logistisk regression hvilket kræver dikotomisering
	- Dikotomisering ses herunder
		- ![[Pasted image 20261216094107.png]]
	- DIkotomiseringen tjekkes
		- ![[Pasted image 20261216094132.png]]
		- ![[Pasted image 20261216094153.png]]
	- Herefter laves selve rehresionen
		- ![[Pasted image 20261216094449.png]]
		![[Pasted image 20261216094654.png]]
		- Eftersom odds ratio for vægt er under 1 kan man se at jo tungere man bliver jo værre er oddsne for at have et godt selvvurderet helbredd
		- DVs negativ sammenhæng (-3% pr vægtenhed, $(0,97-1)\cdot 100=-3\%$)