# Tema 8

Codul e în `Tema8.ipynb`, graficele în `plots/`.

## Ex 1

- b) $p_{mean} \approx 0.125$, HDI 95% = [0.104, 0.147]. Rezultatele dau la fel ca prin conjugarea Beta–Binomială.
- c) Mediile a posteriori sunt puţin mai mari decât $k_i/n_i$, pentru că Beta(2, 2) trage spre 0.5 (media e $(k + 2)/(n + 4)$). Cel mai mult se vede la ziua 4, unde $n$ e mic. P(ziua 4 e minimul) ≈ 0.75.
- d) $p_w \approx 0.128 > p_{mean}$. $p_{mean}$ pune aceeaşi pondere pe fiecare zi, iar $p_w$ e rata globală pe vizitator. Zilele cu mulţi vizitatori (5, 3) au rate mai mari, iar ziua 4 (cea mai slabă) are cei mai puţini, deci $p_w$ iese mai mare.
- e) P(≥ 20 achiziţii din 150) ≈ 0.655 (exact 0.658, Beta-Binomial). Împrăştierea e mai mare decât la o binomială simplă, pentru că nu îl ştim exact pe $p_7$.

## Ex 2

- Priori: $\lambda_j \sim \text{Gamma}(2, 2/\bar{y})$, adică media a priori e media datelor (≈ 12.7), destul de lată şi pozitivă. Oricum avem multe date pe fiecare regim, deci priorul nu prea contează.
- b) Schimbările: **07:05, 08:12, 16:01, 18:52**. Ratele: 12.2, 17.9, 13.0, 14.8, 10.2 maşini/min (modul ≈ media). $\tau_3$ e cel mai nesigur, pentru că saltul de la 16:00 e mic.
- c) P(toate schimbările au sensul anticipat) ≈ 1.
- d) $\lambda(t)$ e în trepte, iar banda HDI se lărgeşte doar în jurul schimbărilor.
- e) ~96% din puncte sunt în banda predictivă 95%, iar var/medie ≈ 1 pe fiecare regim, deci nu e supradispersie. Modelul merge bine, singura problemă e că presupune salturi bruşte.
