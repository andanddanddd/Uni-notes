#flashcards/5/Statistik [[Forelæsning - Kursusintro, Stata-intro, deskriptiv beskrivelse, visua-lisering]]

## Opgave 1 (3.3)

The ages, in years, of the faculty members of a university biology department are 32.2, 37.5, 41.7, 53.8, 50.2, 48.2, 46.3, 65.0, and 44.8.
#### (a) Calculate the mean age of these nine faculty members.
$$\frac{32.2+37.5+41.7+53.8+50.2+48.2+46.3+65.0+44.8}{9}=46.63$$

#### (b) Calculate the median of the ages.
32.2, 37.5, 41.7, 44.8, **46.3**, 48.2, 50.2, 53.8, 65.0
#### (c) If the person 65.0 years of age retires and is replaced on the faculty with a person 46.5 years old, what is the new mean age?
$$\frac{32.2+37.5+41.7+53.8+50.2+48.2+46.3+46.5+44.8}{9}=44.48$$
#### (d) What is the new median age?
32.2, 37.5, 41.7, 44.8, **46.3**, 46,5, 48.2, 50.2, 53.8

## Opgave 2 (3.5)
A fruit was collected from cach of eight lemon trees, with the intent of measuring the calcium concentration in the rind (grams of calcium per 100 grams of dry rind). The analytical method used could only detect a concentration of at least 0.80 g/100 g of dry weight. Six of the eight concentrations were measured to be 1.02, 0.98, 0.91, 0.84, 0.87, 1.04 g/100 g of dry weight, and two of the concentrations were known to be less than 0.80 g/100 g of dry weight. 
What is the median of this of eight data?

## Opgave 3 (4.2)
Consider the following data, which are a sample of amino acid concentrations (mg/100 ml) in arthropod hemolymph: 
	240.6, 238.2, 236.4, 244.8, 240.7, 241.3, 237.9.
#### (a) Determine the range of the data.
Laveste værdi = 236.4
Højeste værdi = 244.8
Spænd = 244.8-236.4=8.4
#### (b) Calculate the "sum of squares" of the data.
$$(240.6-240)^2+(238.2-240)^2+(236.4-240)^2+(244.8-240)^2+(240.7-240)^2+(241.3-240)^2+(237.9-240)^2=46.2$$
#### (c) Calculate the variance of the data.
![[Pasted image 20261130103338.png]]
Først findes middelværdien $$\frac{240.6+238.2+236.4+244.8+240.7+241.3+237.9}{7}=240$$
Herefter regnes variansen $$\frac{(240.6-240)^2+(238.2-240)^2+(236.4-240)^2+(244.8-240)^2+(240.7-240)^2+(241.3-240)^2+(237.9-240)^2}{7-1}=7.70$$

#### (d) Calculate the standard deviation of the data.
![[Pasted image 20261130103352.png]]
$$s=\sqrt{7.7}=2.77$$

## Opgave 4

Til denne opgave skal du bruge datasættet MeanMedian.dta fra Moodle.

#### a)       Brug Stata til at beregne middelværdi og median for stikprøven.
![[Pasted image 20261130104239.png]]
![[Pasted image 20261130104706.png]]
Gennemsnit = 58.7
Median = 54

#### b)      Det kan ses af svaret til spørgsmål a) at middelværdien og medianen ikke er ens for denne stikprøve. Brug nu Stata til at lave et boksplot af observationerne i stikprøven. Kan du herudfra forklare hvorfor mon median og middelværdi er forskellige?
Når median er lavere end gennemsnit vil prøven være højreforskudt (såfremt tallene stiger langs x-aksen)
Man kan også se på boksplottet at der er høje outliers der vil trække i gennemsnittet
![[Pasted image 20261130105119.png]]

#### c)       Givet fordeling af målinger i stikprøven, udvælg og udfør nu en passende rapportering af central tendens og spredning for stikprøvens observationer.

Højreforskudt

## Opgave 5
#### a)       Indfør data for opgave 6.5 i Stata.
10.25, 10.37, 10.66, 10.47, 10.56, 10.22, 10.44, 10.38, 10.63, 10.40, 10.39, 10.26, 10.32, 10.35, 10.54, 10.33, 10.48, 10.68

b)      Udregn vha Stata gennemsnit, standardafvigelse og spænd for data i opg 6.5. Rapporter resultatet i et rimeligt antal betydende cifre.
![[Pasted image 20261130110323.png]]

c)       Beregn nu en ny variabel, hvor du lægger 2 til hver observation i datasættet. Beregn så gennemsnit, standardafvigelse og spænd for denne nye variabel. Er resultatet som forventet?

![[Pasted image 20261130110634.png]]

## Opgave 6
Til denne opgave skal du bruge datasættet datasaurusTwo.csv fra Moodle. Datasættet indeholder to datasæt ’dino’ og ’away’.

a)       Importer datasaurusTwo.csv til Stata og gem i Statas ’.dta’ format.

b)      Beregn gennemsnit og standardafvigelse for x og y variable separat for de to datasæt ’dino’ og ’away’. Sammenlign de to sæt.
![[Pasted image 20261130111243.png]]

c)       For ’dino’ og ’away’ datasættene separat plot nu scatterplot for x mod y. Sammenlign de to sæt.
![[Pasted image 20261130111402.png]]
De er ikke overlappende overhovedet
d)      Hvad mon pointen ved denne opgave er?