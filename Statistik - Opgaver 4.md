#flashcards/5/Statistik [[Statistik - Opgaver kursusgang 4.pdf]]

## Opgave 1 multiple choise
#### 9.1 
In a case–control study, patients with a given disease drank coffee more frequently than did controls, and the difference was highly significant. We can conclude that:

==🔴(a) drinking coffee causes the disease;==
==🟢(b) there is evidence of a real relationship between the disease and coffee drinking in the sampled population==
==🔴(c) the disease is not related to coffee drinking;==
==🔴(d) eliminating coffee would prevent the disease;==
==🔴(e) coffee and the disease always go together==

#### 9.2 
When comparing the means of two large samples using the Normal test:

==🔴(a) the null hypothesis is that the sample means are equal;==
==🔴(b) the null hypothesis is that the means are not significantly different;==
==🔴(c) standard error of the difference is the sum of the standard errors of the means;==
==🔴(d) the standard errors of the means must be equal;==
==🟢(e) the test statistic is the ratio of the difference to its standard error.==

#### 9.3 
In a comparison of two methods of measuring PEFR, six of 17 subjects had higher readings on the Wright peak flow meter, 10 had higher readings on the mini peak flow meter and one had the same on both. If the difference between the instruments is tested using a sign test:

==🟢(a) the test statistic may be the number with the higher reading on the Wright meter;==
==🟢(b) the null hypothesis is that there is no tendency for one instrument to read higher than the other;==
==🔴(c) a one tailed test of significance should be used;==
==🟢(d) the test statistic should follow the Binomial distribution (n = 16 and p = 0.5) if the null hypothesis were true;==
	Jeg vil tro man kunne vælge at bruge absolutte værdier for de to så det følger normalfordelingen, men hvis man følger spørgsmål b er dette sandt
==🟢(e) the instruments should have been presented in random order.==

#### 9.4 
In a small randomized double blind trial of a new treatment in acute myocardial infarction, the mortality in the treated group was half that in the control group, but the difference was not significant. We can conclude that:

==🔴(a) the treatment is useless;==
	Det ved vi ikke, den var jo lille
==🔴(b) there is no point in continuing to develop the treatment;==
==🔴(c) the reduction in mortality is so great that we should introduce the treatment immediately;==
==🔴(d) we should keep adding cases to the trial until the Normal test for comparison of two proportions is significant;==
==🟢(e) we should carry out a new trial of much greater size.==
	Det skal være en ny trial, vi må ikke fortsætte med den uværende da vi så ville "søge for specifikt vores svar" (det har et navn "xbias")

#### 9.5 
In a large sample comparison between two groups, increasing the sample size will:

==🟢(a) improve the approximation of the test statistic to the Normal distribution;==
==🔴(b) decrease the chance of an error of the first kind;==
	Sansynligheden for type I fejler sat på forhånd (p-værdi cut-off)
==🟢(c) decrease the chance of an error of the second kind;==
==🟢(d) increase the power against a given alternative;==
==🔴(e) make the null hypothesis less likely to be true.==
	Nul-hypotesen er intereseret i populationen ikke i sample

#### 9.6 
In a study of breast feeding and intelligence (Lucas et al. 1992), 300 children who were very small at birth were given their mother’s breast milk or infant formula, at the choice of the mother. At the age of 8 years the IQ of these children was measured. The mean IQ in the formula group was 92.8, compared with a mean of 103.0 in the breast milk group. The difference was significant, P < 0.001:

==🔴(a) there is good evidence that formula feeding of very small babies reduces IQ at age 8;==
	Confounding
==🟢(b) there is good evidence that choosing to express breast milk is related to higher IQ in the child at age 8;==
==🔴(c) type of milk has no effect on subsequent IQ;==
==🔴(d) the probability that type of milk affects subsequent IQ is less than 0.1%;==
==🟢(e) if type of milk were unrelated to subsequent IQ, the probability of getting a difference in mean IQ as big as that observed is less than 0.001==

## Opgave 2 z-test

I deres studie af VO2max (opg 2, 3. kursusgang), vil forskerne gerne supplere deres analyse med en signifikanstest, ved ![](data:image/png;base64,R0lGODlhOAAUAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAAAAwA3AAsAhQAAAAAAAAAAOgAAZgA6ZgA6kABmtjoAADoAOjoAZjpmkDqQ22YAAGY6AGZmAGZmZma222a2/5A6AJBmZpDb/7ZmALZmOrZmkLbb/7b//9uQOtuQZtuQkNu2Ztv/29v///+2Zv/bkP/btv//tv//2wECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwa9QIBwSCwaj8gk8vJROpObQ6DQLEanVU1gi316iSABhSQxFMPjslBD/bqJFTMADZfT2VViqDH1qN9CIwwLQiEHEUOChACGiHhFhhAAFg8JGURkXJpiRIKIAJ6JDJ+hHVwEFABkdgGfgKCjgbGypLNCJBUDGSEIqQCPr7CLjaLDh5C9IZbCRpmaW5xDq0IgutJ/1Zd6yb0iEw4RHBjBv2LTxBrmamSSuG0WAQof6ZLkk1vyjMf38U0kFlL6AQgCADs=). Studiet sammenligner VO2max i tilfældigt udvalgte patienter med primært emphysem med målingen i patienter med primært kronisk bronkitis, begge grupper under deres første indlæggelse ved exacerbation. I 35 emphysem patienter fås ![](data:image/png;base64,R0lGODlhcAAcAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAAAAgBwABgAhgAAAAAAAAAAOgAAZgA6ZgA6kABmkABmtjoAADoAOjoAZjo6ADo6Ojo6Zjo6kDpmkDpmtjqQtjqQ22YAAGYAOmYAZmY6AGY6OmY6ZmY6kGZmkGZmtmaQ22a222a2/5A6AJA6OpA6ZpBmOpBmZpBmkJDb25Db/7ZmALZmOrZmZrZmkLaQOraQZraQtra2Zra2/7bbtrb/27b//9uQOtuQZtu2Ztu2ttvbkNvbttv/ttv///+2Zv+2kP/bkP/btv//tv//2wECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwf/gACCg4SFhoeIiYqLjAAnAiaNkpOUlZaUPxk6l5ydnpQ9Fgc0CAU1CAMyADsQn66vsAA2NwkdPxMRORWqMx6xv8CUMwcAPQ46xjpAIJHBAc/Qz8HTJ74zEgDXNjkZMC/T4IU+F80APiLPAhyIMwWbhj+7y5EzArYT7ovDALeQ4ZSkUgkC8uHAphoBfBXqUeodMIIKd+T714hGhx0C+U1QeAsbISAhXEwEJvHdvkYM3f0QFQyjKgAEDRzMOKhXSWoeHflCSExQqAAPWJgAQgIHhRIhXi4iGA2aP0MuBwFBF2BAOUGsVo2M1UPByx8U6OXcYQ8AjYwECVz9FVUQCpnZ/57yw6BKYo4Ng5rq3Qut0MliCmKg6CD1g8ebgv6uirbVUluGHCfknKG3J6x5NZ/R7JGg2YmcPS6MxNxj3ccPe+USeoxAIcGcqxu7QuxIAudyUSEL8qGBVgkVqpLtUOiJbDOC+WhA0j2INqzPg255eF3Dl3EfI8I6IiCDoICI6dZW2sEAWoNIPkA8U1us9SCGASy/6qqUfrYArWCihlBDNiHoKShF0YDZyIfIDjmdYGAhYEXSQ34EfoIZIg0uZZggNahmyAnRwBYhOM4hwsMC64n34SehjFLKKancQowPopzi34k0DjJLLbfksks22NxoiyY1BnnIPskkAwAKzeyTlSKQTA5SDY88blOBNzo50kELDjVJYzzdMRPXPSppt4KGnQQCADs=) med ![](data:image/png;base64,R0lGODlhZwAcAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAAAAgBnABgAhQAAAAAAAAAAOgAAZgA6ZgA6kABmtjoAADoAOjoAZjo6ADo6Ojo6Zjo6kDpmkDpmtjqQtjqQ22YAAGYAOmYAZmY6AGY6OmY6kGaQ22a222a2/5A6AJA6OpBmOpBmZpDb/7ZmALZmOrZmZrZmkLaQOraQZraQtra2/7bbtrbb/7b/27b//9uQOtuQZtu2Ztu2ttvbkNv/ttv///+2Zv+2kP/bkP/btv//tv//2wECAwECAwECAwECAwECAwECAwECAwb/QIBwSCwaj8ikcjkECT7MqHRKrUZvF5l1y+0uaxVD61BwHQYrwOzhbbu7Lxgic5NAYpQ0S/Pu+6MsBgA1DTKEMjgcUH+MUSNaVSB8LBEAlC8xFygnjZ1ELAGhAQWQRDYWi0Y3eYlQLAJ0EqRLgUJ1T55SLLNIY2ieOBt8QjO8ubTGRS0ZM7+dxaW1UTgdoQLDb7ulR81pnSCVTXwuAYJCYAEOJa6kOCGpSMGi87hE5KEE8EPdnTUJ3gBuTHAVTg0sAC1+NUuRCwcIZ0T4EZlHsWLFItLOJVARIsOQYOGgCTHzANKMecm21ECgTw1EP60+hYK4chE4IiCFxKyBAecGxov1jtQ0IvGPyCYRhhL7VeMAnxmVcg4qNANblWAeHZJqim1GUD83h9TRANLF0yc2PAxEeCBUSWLWWkpx1zadFq5qFohiIJeLP4CD/lkKwAaAvAcuUhK5KQLwsT8ZlUBtYu6IQCg1Cj+mEhPJZSZSXXwtAmJewc19ji6hoQBfX9RRwIghYwZNHUE2wphRDBt2nDl17uSxVOk3nSy9k38SdOgQgHdCaq1RTh2AJOLEMVHYZJ0PiAwmtlU/tmpFzFexSH0mMdpLEAA7). I 32 kronisk bronkitis patienter fås fås ![](data:image/png;base64,R0lGODlhcQAcAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAAAAgBxABgAhQAAAAAAAAAAOgAAZgA6ZgA6kABmtjoAADoAOjoAZjo6ADo6Ojo6Zjo6kDpmkDpmtjqQtjqQ22YAAGYAOmYAZmY6AGY6OmY6kGZmkGaQ22a222a2/5A6AJA6OpA6ZpBmZpBmkJDb25Db/7ZmALZmOrZmkLaQOraQZraQtra2/7bbtrbb/7b/27b//9uQOtuQZtu2Ztu2kNu2ttvbkNvbttv/ttv///+2Zv+2kP/bkP/btv/b2///tv//2wECAwECAwb/QIBwSCwaj8ikcskEjASipnRKrVqrvIvtyu16q7mK4XUowA6DFuD2+LrfcKFshtDwJJAaRe3axP+AVS4GADkNNoY2PR1RgQABkJGQjoEjfi4RAJgyNRcqKZShRToWjQA7JJAEpkKoBwGrRjx7i1EuAnYSBVtLgwB3UKJUZGlCPRwZAMe7Q8eZy7x/x35rzMJNLxo3xUYu1t3cfzfWvk05ZTY8Yo7bakQ9MAwrSd7RcSOZQpYAMAGEQmECODghogcIGhNCeHC35JikSMGOtCPiApIDe0TuUPuTI4E7HhNs5VuDC8ALbsdiUZo4ShdGZR00EHlIs2akbv8KJWBBQqYx/w75xkUrJ+RGgDQjAny7wrLIjYjNSIyUxmhIxaMMcyBohG9IDgvfaml6YM8hTahOwxFpKkTqym/4tJqaeI6aDgx0QpRQY4jGB1Zdnja6I/MYobpr2rQF/KWrEI3OYPgRrONDSCcEWhwTQM1ogKlcbiyIxCBKjAoWt9S9I0ntl45ZPWoKoNjhAxhLjcTdeq231ZxJbowcAVzW5UEvfVcRmwQk4yLOhMBAq9ufk8/KhQllgkOBqufZu4QZU+ZMmjuEdIg5kzu8eyJz6tzJs0dTpvh2tLzfj7PQoUQAkNCIL2zwZ+AQ+2BiHycUfOKEHyNogEJyB/Y2i2ZV3ZLLLs4BYAUCdV4EAQA7) med ![](data:image/png;base64,R0lGODlhaAAcAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAAAAgBnABgAhQAAAAAAAAAAOgAAZgA6ZgA6kABmtjoAADoAOjoAZjo6ADo6kDpmkDpmtjqQtjqQ22YAAGYAOmYAZmY6AGY6ZmY6kGZmtma222a2/5A6AJA6OpA6ZpBmOpBmZpDb/7ZmALZmOraQOraQZraQtra2Zra2/7bbtrbb/7b/27b//9uQOtuQZtu2Ztu2ttvbkNvbttv/ttv///+2Zv+2kP/bkP/btv//tv//2wECAwECAwECAwECAwECAwECAwECAwECAwb/QIBwSCwaj8ikckn8CDzMqHRKrUZtlZh1y+0uaRPD6lBgHQYpgKzhbbu7LRfiYoM4YJK0CvPu+6MqBgA0CzGEMTcaUH+MjUMffCoPAJItMBUmJY6bRSoFWkVjAZ9HNnmJUCoCdBCkSoEAdU+cVDRkoEMyTzcZgo28fGqutEw3GyTDQh++uot/Mq6wUTccAQECwX570LixEJODB9l+H+AAkAAsAb6DEwEMIqmfNyDOSbzW+dazRGvC3XWCBWREI0GaWBFSmdN1AcAKNGoGnGhkg0IaaDAsDBnoLZu+jyBBdmJXEAWIhkJ4geMmxEwDUDICoPkwqpsUFSDZ1QFna5wb11RDcMo8OAjBonJEVKZUROll0gwh+RlhOYQXM4h+qJ57QMNoLog91UxSOmjBiw72urAMq8qDVUZIhQRUyYJPsxodEjo8YM2pGmvmvNhaFy4YCGsMbLYpSJQxpQBsAOBrwCJZkXJd0xLTxi6JDHPLktjQG0jx5iVAkYzWXIQsC6lGaAqiGfi0G61JZiiwRoC1bSlgxJAxg6aOoBphzFj+bTvOnDp38lCa5JxOFubYhcA6dAhAPe2C/GXHjk7SdEsSMp3j8+HCCNPjHZlKAVQVq0+rAYSA7SUIADs=). Den kliniske relevante forskel er 5 mL/kg/min. _BEMÆRK: I har beregnet konfidensinterval i hånden for denne opgave i opgave 2, 3. kursusgang om normalfordeling og konfidensintervaller._

#### a)        
Under antagelse af at der er tale om tilstrækkeligt store stikprøver, hvad kunne være en passende signifikanstest at udføre for den gennemsnitlige forskel mellem de to stikprøver?
	z-test

#### b)      
Definer H0, og HA for testen.
	Der er ikke forskel i populationensgennemsnittet af VO2max ved patienter med primært emphysem og kronisk bronkitis
	$$H_0=\mu_E = \mu_K $$$$H_1=\mu_E \neq \mu_K $$

#### c)       
Udfør testen i hånden.
	Først findes standart error for begge grupper
$$SE_E=\frac{SD_E}{\sqrt{n_E}}=\frac{5.1\frac{mL}{min \cdot kg}}{\sqrt{35}}=0.86 \frac{mL}{min \cdot kg}$$
$$SE_K=\frac{SD_K}{\sqrt{n_K}}=\frac{4.0\frac{mL}{min \cdot kg}}{\sqrt{32}}=0.71\frac{mL}{min \cdot kg}$$
	Herefter findes standartfejl for forskellen
$$SE_{diff}=\sqrt{SE_E^2+SE_K^2}=\sqrt{0.86\frac{mL}{min \cdot kg}^2+0.71\frac{mL}{min \cdot kg}^2}=1.12\frac{mL}{min \cdot kg}$$
	Herefter findes konfidensinterval
$$95\%CI=(\bar{x_E}-\bar{x_K})\pm 1.96 \cdot SE_{diff}=(18.4-13.2)\pm 1.96 \cdot 1.12=[3.00;7.40]$$
	Til sidst regnes z-værdien
$$z=\frac{(\bar{x_E}-\bar{x_K})}{SE_{diff}}=\frac{18.4-13.2}{1.12}=4.64$$

#### d)     
I opgave 2, 3. kursusgang fik du et 95% CI for gennemsnitlige forskel for ![](data:image/png;base64,R0lGODlhNgAUAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAIABAA0AA0AhQAAAAAAAAAAOgAAZgA6ZgA6kABmtjoAADo6kDpmtjqQ22YAAGY6AGaQ22a2/5A6AJC2ZpC225DbtpDb/7ZmALZmOrZmZraQOrbbkLb//9uQOtuQZtu2ZtvbkNv///+2Zv/bkP/btv//tv//2wECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwawQNEiQCwGFICkcslsKoXGItJJrVqv2Kx2qxUxAgmAJuDgWr1gMdlqkSwGkIBgYq623/E5lhIg0LEjD1FEekx8flpjU0khQ0QFHnVJiksfRAogBwFJIxdEBktCoCBhdZ2fS4GQGgQRagJuBR0NSZkKH7R1Y7ALsrlCChUJkQAUehUBkEmWRGV1xnTIygDMa3sDGRt/klQaAxgH01WBowjE3EyqHtBXHEaL6EvuqwEGHkEAOw==) på ![](data:image/png;base64,R0lGODlhdwAcAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAAAAgB3ABgAhQAAAAAAAAAAOgAAZgA6OgA6ZgA6kABmtjoAADoAOjoAZjo6Zjo6kDpmkDpmtjqQtjqQ22YAAGYAOmYAZmY6AGZmOmaQkGaQ22a222a2/5A6AJA6OpA6ZpBmOpC225Db25Db/7ZmALZmOraQOraQkLbbkLbbtrbb/7b//9uQOtuQZtu2Ztu2kNvbkNvbttv/29v///+2Zv/bkP/btv//tv//2wECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwb/QIBwSCwaj8ikcsksxgIBSHNKrVqv2GFNY4Blv+DwlUY5yBCFEmJwAtAiUrF8TgfUSCPB5wmJCUAAfoB1hIVXIV0pAygpXQCKKIaSk0lvEFsHmCQvGgcAKw6SMx0IUA5eRyulAhdhW1Cwf0kpUUdnGWeXIQIZqrAZSimebwGLTVtsr3FOAZ4htUVnnkyvsAGOtqXLhFvAgc1TW3HP20KvwE/Y5s/eSzQTkXYa7UU1HBXQhTHYtOVNqqeMvJF1xpgQYlCMyaAApUC8I41QGRGRgZykEMvYEZsGYGEAARYkDHoSoICHbAQRyBpSMN4ZAydiIOBYxBKSGAxgWCwkQ0G8/zeLtvASIpNNSyIzIgSgJ+RMypVEwclb2hGBOiKQbCUARC7GMmtgw4YtIoylVRcdCrSZCkyaEVo0D0ZIaVDITqCRnsSVu1cIrbD+wNTYMOgRrLpH+7mB41cqkXPf1Akd9NLLTrJQk1yms08iOXZD9LJd7BDyrSFwAYAegldFhjddWFiVaFbd6SLP+obByHouCL0tWumtMULlIBYMAxA4WZWeilUYJn584EWmKdqhqZplSlL7nJ4PK5MJ0MBLjQ4lTUS4Sqk9mLJMYixYq9i9/UqMkdAQSU2DMdmZ3SfgFJ014REU8w04CRlmoKEGG3gxuJBDClYYDh568CHIIwa8gDPhHgFaKOIRiMAASUTi2NVFiSO2eIQlmGjSAgLAwKjBAyRg5+KIt+RSwy64qITBLZPVEQQAOw==)**.**  . På baggrund af signifikanstestens resultat og 95% CI hvad kan så konkluderes?
	Der er en statistisk signifikant forskel mellem de 2 grupper men konfidensintervallet går under den klinisk relevant grænse dermed er der ikke klinisk relevans

#### e)      
Udfør beregningen i Stata. Sammenlign med signifikanstest samt 95% CI beregnet i hånden. Hvordan vil du rapportere p-værdien?
	![[Pasted image 20261210101426.png]]
	p< 0.0001

## Opgave 3
Til denne opgave skal vi bruge datasættet laryngoscope.csv (eksempel gennemgået i forelæsningen) som du kan finde på moodle.

#### a)     
Under antagelse af at stikprøver er tilstrækkeligt store, anvend nu Stata til at udføre signifikanstest ved ![](data:image/png;base64,R0lGODlhOAAUAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAAAAwA3AAsAhQAAAAAAAAAAOgAAZgA6ZgA6kABmtjoAADoAOjoAZjpmkDqQ22YAAGY6AGZmAGZmZma222a2/5A6AJBmZpDb/7ZmALZmOrZmkLbb/7b//9uQOtuQZtuQkNu2Ztv/29v///+2Zv/bkP/btv//tv//2wECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwa9QIBwSCwaj8gk8vJROpObQ6DQLEanVU1gi316iSABhSQxFMPjslBD/bqJFTMADZfT2VViqDH1qN9CIwwLQiEHEUOChACGiHhFhhAAFg8JGURkXJpiRIKIAJ6JDJ+hHVwEFABkdgGfgKCjgbGypLNCJBUDGSEIqQCPr7CLjaLDh5C9IZbCRpmaW5xDq0IgutJ/1Zd6yb0iEw4RHBjBv2LTxBrmamSSuG0WAQof6ZLkk1vyjMf38U0kFlL6AQgCADs=), samt beregne 95% CI for den gennemsnitlige forskel i samlet tid til intubering i sekunder (total_intubation_time) mellem de to grupper, som var studiets primære outcome parameter. Husk at Randomization=0 for Macintosh gruppen og 1 for Pentax gruppen.
![[Pasted image 20261210103201.png]]
#### b)      
Intuberingstid skal gerne være så kort som muligt. Antag at 5 s forskel eller mere er klinisk relevant. Hvad kan vi udlede af resultaterne med det for øje?
	Ved konfidensintervallet for "diff" ses at der er minimum 7 sekunder i forskel

## Opgave 4
Vi fortsætter med laryngoscope datasættet. I studiet registrerede de også om det var muligt at anskue glottis (view = 1) eller ej (view=0) i hver patient.

a)     Under antagelse af at stikprøver er tilstrækkeligt store, anvend nu Stata til at udføre signifikanstest ved ![](data:image/png;base64,R0lGODlhOAAUAHcAMSH+GlNvZnR3YXJlOiBNaWNyb3NvZnQgT2ZmaWNlACH5BAEAAAAALAAAAwA3AAsAhQAAAAAAAAAAOgAAZgA6ZgA6kABmtjoAADoAOjoAZjpmkDqQ22YAAGY6AGZmAGZmZma222a2/5A6AJBmZpDb/7ZmALZmOrZmkLbb/7b//9uQOtuQZtuQkNu2Ztv/29v///+2Zv/bkP/btv//tv//2wECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwECAwa9QIBwSCwaj8gk8vJROpObQ6DQLEanVU1gi316iSABhSQxFMPjslBD/bqJFTMADZfT2VViqDH1qN9CIwwLQiEHEUOChACGiHhFhhAAFg8JGURkXJpiRIKIAJ6JDJ+hHVwEFABkdgGfgKCjgbGypLNCJBUDGSEIqQCPr7CLjaLDh5C9IZbCRpmaW5xDq0IgutJ/1Zd6yb0iEw4RHBjBv2LTxBrmamSSuG0WAQof6ZLkk1vyjMf38U0kFlL6AQgCADs=) samt beregne 95% CI for forskellen i andele mellem de to apparater hvor det var muligt at anskue glottis.
![[Pasted image 20261210104553.png]]

b)      En forskel i andele på 10% ville ses som klinisk relevant. Hvad kan konkluderes ud fra resultatet?
	Kig på det samlede konfidensintervak
	