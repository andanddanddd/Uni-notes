#flashcards/5/Statistik [[regression_opgave1 (kursusgang 7).pdf]]

## Opgave 1
v.75 = vægt
v. 76 = højde
kon ) køn
v1 = selvvurderet helvbred

- #### Opstil en lineær regression for vægt som følge af helbredstilstand, med samtidig inddragelse af højde og køn.
	Lav regression udfra alle 4 variabler
	![[Pasted image 20261216090414.png]]
- #### Bemærk at helbredstilstand er ordinal med 5 svarkategorier. Tjek muligheden for at håndtere dette i boxen. Fortolk resultatet.
	- Kvinder vejer i gennemsnit 5.7 kg mindre end mænd, dem der vejer mest er dem med dårligt selvvurderet helbred (5.4 kg mere end dem med selvvurdert meget god helbred), Hver gang man vokser 1cm bliver man 0.7 kg tungere
- #### Hvorfor inddrager vi højde og køn i modellen?
	- De agere konfoundere
- #### Havde de to variable betydning for forståelsen af hvad helbredstilstand betød for vægten (sammenlign en justeret og en ujusteret model).'
	- ![[Pasted image 20261216091157.png]]
	- Man kan se at køn og højde "udjævner" selvvurderet helbreds effekt på vægt
