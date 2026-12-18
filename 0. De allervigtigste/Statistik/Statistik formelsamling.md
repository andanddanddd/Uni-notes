#flashcards/5/Statistik 


| **Værdi**                                     | **Formel**                            | **Forkortelser**                                                                           | **Yderligere kommentare**         |
| --------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------ | --------------------------------- |
| Sum om squares                                | $$SSQ=\Sigma(x_i-\bar{x})^2$$         | SSQ = sum of squares<br>$x_i$ = Hver målte prøve<br>$\bar{x}$ = Gennemsnit                 | Stiger med antal prøver           |
| Varians                                       | $$s^2=\frac{SSQ}{n-1}$$               | $s^2$ = varians<br>SSQ = sum of squares<br>n = Antal prøver                                |                                   |
| Standartafvigelse                             | $$SD=\sqrt{s^2}$$                     | SD = standartafvigelse<br>$s^2$ = varians                                                  |                                   |
| Standart error<br>(Normal)                    | $$SE=\frac{SD}{\sqrt{n}}$$            | SE = Standarterror<br>SD = Standartafvigelse<br>n = antal prøver                           |                                   |
| 95% konfidensinterval                         | $$CI(95)=\bar{x} \pm 1.96 \cdot SE$$  | CI(95) = 95% konfidensinterval<br>SE = Standart error<br>$\bar{x}$ = middelværdi           |                                   |
| Afvigelse fra middelværdi                     | $$z=\frac{x-\bar{x}}{SD}$$            | z = antal standardafvigelser fra middel<br>$\bar{x}$=middelværdi<br>SD = Standartafvigelse |                                   |


## Binorminalfordelingen og regning med andele

| **Værdi**                                     | **Formel**                                                                   | **Forkortelser**                                                                     | **Yderligere kommentare**         |
| --------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------- |
| Standart error <br>(binorminalfordeling)      | $$SE=\sqrt{\frac{p \cdot (1-p)}{n}}$$                                        | SE = standart error<br>p = sansynligheden for det ønskede udflad<br>n = antal prøver | Resultat kommer ud i %/decimaltal |
| 95% konfidensinterval<br>(Binorminafordeling) | $$95\%CI=p \pm 1.96 \cdot SE$$                                               | CI = konfidensinterval<br>p = andelen vi laver CI over<br>SE = standart error        | Tænk det som andele               |
| Fælles andel                                  | $$p=\frac{r_1+r_2}{n_1+n_2}$$                                                | p = fælles andel<br>r = antal af udfald<br>n = antal prøver                          |                                   |
| Standart error forskel                        | $$SE_{diff}=\sqrt{p(1-p) \cdot \left( \frac{1}{n_1}+\frac{1}{n_2} \right)}$$ | $SE_{diff}$ = standarterror for forskellen<br>p = fælles andel<br>n = antal prøver   |                                   |
| z test andele                                 | $$z = \frac{(p_1-p_2)}{SE_{diff}}$$                                          | z = z-score<br>p = andel<br>$SE_{diff}$ = standarterror for forskellen               |                                   |


$$p(r)=\frac{n!}{x!(n-r)}\cdot \pi^r \cdot (1-\pi)^{n-r}$$


## Signifikanstest
| **Værdi**                              | **Formel**                                                          | **Forkortelser**                                                                                                                                                                                         | **Yderligere kommentare**     |
| -------------------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| Standart error forskel                 | $$SE_{diff}=\sqrt{{SE_1^2+SE_2^2}}$$                                | $SE_{diff}$ = standarterror for forskellen<br>SE = Standart error                                                                                                                                        | Bruges til Z-test             |
| 95% konfidensinterval for forskellen   | $$95\%CI=(\bar{x_E}-\bar{x_K})\pm 1.96 \cdot SE_{diff}$$            | 95%CI = 95% konfidensinterval<br>$\bar{x}$ = gennemsnittet for hver af de 2 grupper<br>$SE_{diff}$ = Standarterror for forskellen<br>                                                                    |                               |
| z-score                                | $$z=\frac{(\bar{x_E}-\bar{x_K})}{SE_{diff}}$$                       | z = x-score<br>$\bar{x}$ = gennemsnittet for hver af de 2 grupper<br>$SE_{diff}$ = Standarterror for forskellen                                                                                          |                               |
| t-score general                        | $$t=\frac{forskel}{SE}$$                                            | t = t-score<br>SE = stadanrt error                                                                                                                                                                       |                               |
| T-score one sample                     | $$t =\frac{ \bar{x}-\mu_{forventet}}{SE}$$                          | $\bar{x}$= Gennemsnit for gruppen<br>SE = standarterror indenfor gruppen                                                                                                                                 |                               |
| T-score parret t-test                  | $$t=\frac{d}{SE_{diff}}$$                                           | d = samlede forskel mellem hvert par<br>$SE_{diff}$ = Standarterror for forskellen                                                                                                                       |                               |
| Forskel Parret t-test<br>              | $$d_i=d_{i-1}-d_{i-2}$$                                             |                                                                                                                                                                                                          | Forskel indenfor hver par     |
| T - score u-parret t-test              | $$t = \frac{\bar{x_1}-\bar{x_2}}{sp(\frac{1}{n_1}+\frac{1}{n_2})}$$ | $s_p$ = pooled standartafvigelse<br>$\bar{x}$= Gennemsnit for hver gruppe                                                                                                                                |                               |
| Pooled varians                         | $$s_p^2= \frac{(n_1-1)SD_1^2+(n_2-1)SD_2^2} {n_1+n_2-2} $$          | $s_p^2$ = pooled varians<br>n = antal prøver <br>SD = standartafvigelse                                                                                                                                  |                               |
| F-test (ANOVA)                         | $$F=\frac{SSQ_B(n-k)}{SSQ_W(k-1)}$$                                 | F = værdi til p-værdi<br>SSQ = sum of squares<br>B = Between (i forhold til samlede gennemsnit)<br>W = Within (I forhold ti lgennemsnit indenfor gruppe)<br>k = Antal grupper<br>n = antal observationer |                               |
| kendal tau test                        | $$\tau=\frac{S}{\frac{1}{2}n(n-1)}$$                                | $\tau$=værdi der skal konverteres til p-værdi<br>S = P-Q (værdi fra data)<br>n = antal prøver                                                                                                            | [[Kendel tau og sperman rho]] |
| Sperman rho                            | $$r=1-\frac{6 \Sigma d^2}{n^3-n}$$                                  | r = værdi der skal konverteres til p-værdi<br>d = værdi fra data<br>n = antalprøver                                                                                                                      | [[Kendel tau og sperman rho]] |
| Stikprøvestørrelse i two-sample t-test | $$\frac{(u+v)^2 \cdot(SD_1^2+SD_2^2)}{(\bar{x_1}-\bar{x_2})^2}$$    | u = $\beta$ = normalfordelinegns grænse (1-sidet)<br>v = $\alpha$ = normalfordelingens grænse (2-sidet)<br>SD = Stadartafvigelse<br>$\bar{x}$ = gennemsnit i hver gruppe                                 |                               |

| **Værdi**            | **Formel**                                                     | **Forkortelser**                                                                                  | **Yderligere kommentare** |
| -------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------- |
| Logistsik sammenhæng | $$Log \left( \frac{p}{1-p} \right)=Log(odds)=\alpha +\beta x$$ | p = sansynlighed for et udfald<br>$\alpha$ = skæring med y-akse<br>$\beta$ = hældningskoefficient |                           |
## Regression

![[Pasted image 20261210094208.png]]

