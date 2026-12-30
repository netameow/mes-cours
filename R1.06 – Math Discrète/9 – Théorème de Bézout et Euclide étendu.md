> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Imagine un robot qui ne peut avancer que par pas de 5 ou de 3 cases, dans les deux sens. Quelles cases peut-il atteindre ? La case 8, oui ($5 + 3$) ; la case 2, oui ($5 - 3$) ; la case 1, oui aussi ($2 \times 3 - 5$). Et ensuite, **toutes** les cases. Le théorème de Bézout explique pourquoi : avec des pas de n et m, les cases atteignables sont exactement les **multiples du PGCD**.
>
> - **Identité de Bézout** : le PGCD de n et m s'écrit toujours comme une combinaison $un + vm$ avec u, v entiers **relatifs** (souvent un des deux est négatif). Exemple : $\mathrm{PGCD}(6174, 540) = 18 = 6174 \times 7 - 540 \times 80$.
> - **Euclide étendu** : on refait Euclide en gardant, à chaque étape, l'écriture du reste comme combinaison des deux nombres de départ. À la fin, le dernier reste non nul donne le PGCD **et** les coefficients u, v.
> - **Premiers entre eux** : PGCD = 1, ce qui équivaut à « il existe u, v avec $un + vm = 1$ ».
> - **Inverse modulaire** : a est inversible modulo n exactement quand $\mathrm{PGCD}(a, n) = 1$, et Euclide étendu **calcule** cet inverse.
>
> **Test rapide** : pas de 9 et de 6 : PGCD = 3, donc seules les cases multiples de 3 sont atteignables. La case 1 est impossible, la case 3 oui ($9 - 6$).

> [!warning]
> **Pièges à éviter**
> - Les coefficients de Bézout vivent dans $\mathbb{Z}$ : attendre deux nombres positifs est une erreur, l'un est presque toujours négatif.
> - Bézout ne dit pas que **toute** combinaison vaut le PGCD, seulement que le PGCD est la **plus petite combinaison strictement positive**.
> - Un inverse modulo n n'existe pas toujours : si $\mathrm{PGCD}(a, n) \ne 1$, inutile de chercher.
> - L'inverse modulaire n'est pas $1/a$ : c'est un entier b tel que $ab \equiv 1\ [n]$.

---

## 1. Le robot et les combinaisons linéaires

Un robot se déplace sur une ligne de cases numérotées, uniquement par pas de n ou de m cases, vers la droite ou vers la gauche. Partant de 0, les cases atteignables sont les combinaisons $un + vm$ où u et v comptent les pas dans chaque sens (négatifs pour la gauche).

- Pas de 5 et 3 : on atteint $8 = 5 + 3$, $2 = 5 - 3$, $1 = 2 \times 3 - 5$, et de 1 on atteint tout par pas de 1 déguisés.
- Pas de 9 et 6 : toute combinaison $9u + 6v$ est un multiple de 3. On atteint 3 ($9 - 6$), 12 ($2 \times 9 - 6$), mais jamais 1, 2, 4, 5…

Le point commun : dans le premier cas $\mathrm{PGCD}(5, 3) = 1$, dans le second $\mathrm{PGCD}(9, 6) = 3$. Les cases atteignables sont les multiples du PGCD, et le PGCD lui-même est atteignable.

## 2. Identité de Bézout

> [!note]
> **Théorème de Bézout.** Soient n et m deux entiers. Il existe des entiers relatifs u et v tels que $\mathrm{PGCD}(n, m) = un + vm$. De plus, le PGCD est la plus petite combinaison linéaire strictement positive de n et m :
> $$\mathrm{PGCD}(n, m) = \min\{\, un + vm > 0 \mid u, v \in \mathbb{Z} \,\}$$

Les entiers u et v sont les **coefficients de Bézout**. Ils ne sont pas uniques : si $(u, v)$ convient, $(u + km, v - kn)$ aussi pour tout k, car on ajoute $kmn - knm = 0$.

**Conséquence immédiate** : toute combinaison $un + vm$ est un multiple du PGCD (chaque terme l'est), et réciproquement tout multiple du PGCD est une combinaison. L'ensemble des combinaisons est donc exactement l'ensemble des multiples du PGCD — les cases du robot.

## 3. Algorithme d'Euclide étendu

L'idée : refaire Euclide, mais à chaque division, écrire le reste comme combinaison des deux nombres de départ. Chaque reste est une différence de combinaisons déjà connues, donc reste une combinaison.

Exemple complet avec 6174 et 540, dont on sait que le PGCD vaut 18 :

| Division | Reste comme combinaison de 6174 et 540 |
| --- | --- |
| $6174 = 540 \times 11 + 234$ | $234 = 6174 - 540 \times 11$ |
| $540 = 234 \times 2 + 72$ | $72 = 540 - 2 \times 234 = -2 \times 6174 + 23 \times 540$ |
| $234 = 72 \times 3 + 18$ | $18 = 234 - 3 \times 72 = 7 \times 6174 - 80 \times 540$ |
| $72 = 18 \times 4 + 0$ | stop : PGCD = 18 |

On lit l'identité de Bézout sur la dernière ligne utile : $18 = 7 \times 6174 - 80 \times 540$. Vérification : $7 \times 6174 = 43\,218$ et $80 \times 540 = 43\,200$, différence 18. 

**Version programmable.** On suit trois suites en parallèle : les restes $r_k$, et les coefficients $u_k$, $v_k$ tels que $r_k = u_k n + v_k m$. À chaque étape, $r_k = r_{k-2} - q_k r_{k-1}$ où $q_k$ est le quotient, et les coefficients suivent la même récurrence : $u_k = u_{k-2} - q_k u_{k-1}$, $v_k = v_{k-2} - q_k v_{k-1}$. Initialisation : $r_0 = n = 1 \times n + 0 \times m$ et $r_1 = m = 0 \times n + 1 \times m$.

```python
def euclide_etendu(n, m):
    # retourne (pgcd, u, v) avec u*n + v*m = pgcd
    r0, r1 = n, m
    u0, u1 = 1, 0
    v0, v1 = 0, 1
    while r1 != 0:
        q = r0 // r1
        r0, r1 = r1, r0 - q * r1
        u0, u1 = u1, u0 - q * u1
        v0, v1 = v1, v0 - q * v1
    return r0, u0, v0

euclide_etendu(6174, 540)  # (18, 7, -80)
euclide_etendu(26, 15)     # (1, -4, 7) : -4*26 + 7*15 = 1
```

## 4. Nombres premiers entre eux et théorème de Gauss

> [!note]
> **Définition.** Deux entiers n et m sont **premiers entre eux** si leurs seuls diviseurs communs sont 1 et −1.

Remarques : 1 est premier avec tout entier ; 0 n'est premier qu'avec 1 et −1.

Les trois propositions suivantes sont **équivalentes** :

- n et m sont premiers entre eux ;
- $\mathrm{PGCD}(n, m) = 1$ ;
- il existe u, v entiers relatifs tels que $un + vm = 1$ (Bézout).

> [!note]
> **Théorème de Gauss.** Si n et m sont premiers entre eux, alors pour tout entier x : $n \mid mx \implies n \mid x$.

En mots : si n divise un produit mx sans rien partager avec m, alors n divise forcément l'autre facteur. C'est l'outil qui justifie les simplifications de fractions et les « on divise les deux côtés » en arithmétique modulaire — quand c'est permis, c'est-à-dire quand le facteur simplifié est premier avec le module.

## 5. Inverse modulaire

> [!note]
> **Définition.** Soient a et n deux entiers, $n \ge 2$. On dit que a est **inversible modulo n** s'il existe un entier b tel que $ab \equiv 1\ [n]$. Ce b est un **inverse de a modulo n**, noté $a^{-1}\ [n]$.

> [!note]
> **Propriété caractéristique.** a est inversible modulo n si et seulement si $\mathrm{PGCD}(a, n) = 1$.

**Pourquoi.** Si $\mathrm{PGCD}(a, n) = 1$, Bézout donne $au + nv = 1$, donc $au \equiv 1\ [n]$ : u est un inverse. Réciproquement, si $ab \equiv 1\ [n]$, tout diviseur commun de a et n divise $ab - kn = 1$ pour un certain k, donc vaut 1.

**Calcul.** On lance Euclide étendu sur a et n pour obtenir $au + nv = 1$ ; alors $a^{-1} \equiv u\ [n]$. Si u est négatif, on ajoute n pour retomber entre 0 et n − 1.

| Inverse cherché | Bézout | Inverse |
| --- | --- | --- |
| 15 modulo 26 | $7 \times 15 - 4 \times 26 = 1$ | 7 |
| 17 modulo 43 | $-5 \times 17 + 2 \times 43 = 1$ | $-5 + 43 = 38$ |
| 17 modulo 60 | $-7 \times 17 + 2 \times 60 = 1$ | $-7 + 60 = 53$ |
| 29 modulo 100 | $-31 \times 29 + 9 \times 100 = 1$ | $-31 + 100 = 69$ |

En Python, `pow(a, -1, n)` calcule directement l'inverse modulaire quand il existe, et lève une erreur sinon.

**Résoudre $ax \equiv b\ [n]$.** Si a est inversible, on multiplie les deux côtés par $a^{-1}$ : $x \equiv a^{-1} b\ [n]$, solution unique modulo n. Si a n'est pas inversible, il peut n'y avoir aucune solution : $6x \equiv 5\ [9]$ est impossible, car 6x est toujours multiple de 3 et 5 ne l'est pas.

## 6. Exercices corrigés

### 6.1 Bézout en pratique

**a.** $\mathrm{PGCD}(241, 42) = 1$ et $1 = 19 \times 241 - 109 \times 42$ : 241 et 42 sont premiers entre eux.

**b.** $\mathrm{PGCD}(126, 462) = 42$ et $42 = 4 \times 126 - 1 \times 462$.

**c.** $\mathrm{PGCD}(165, 72) = 3$ et $3 = 7 \times 165 - 16 \times 72$.

**d.** $\mathrm{PGCD}(643, 435) = 1$ et $1 = -23 \times 643 + 34 \times 435$.

### 6.2 Vrai ou faux et QCM : Bézout et inverses

> [!tip]
> **À toi de jouer** : 9 questions vrai/faux et QCM (robot et cases atteignables, coefficients négatifs, inverse de 15 modulo 26, équation sans solution), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=pVbLbttGFP2VC4KAHIQ2RNmiLQFBkbpFEMAFmrbZNPJiRI7sacmhzZkhhBoGsmy37Q-0m6JqP6G76E_8JT13SMp6rrqwxcd9nnPuHT4EdTCOo8AG4-Cb-KSf0NPH3-jz5eKn0lmSlpSuZWUkFWXmcqEqSWOqK6GodDQTbs427y6_CqJAIcTbTGqr7HJBmeyiRPSlS3OFB8uFlTpzEd1VslAIS7BGRNmE2UhVkj5B0CwYf3jwoacxbn_EhZ3h4p6T5STnyliJZD6UD4nwNVmZG7p3ksIkPj9z9JKGZ_2aXlF8EXJYEYxt5WQUSMSJL0gaS7mkr99cfsGVsxNXBKeIfzs8MmV91M6U3WzpfigdJ9aS0rKYKi2UKTXlSi8XLWIqVRQiz6sm9GRiVYGaz-mYc6zuL_q-ugpNN2wE149R2_5gu_0rOKSlnM0QHM2bNcjJcdU1oYy1Au9Ko6yamRaAmchNi8BboOVtM6ENhZNJIeztdPrw_WPIgfKe0x7jzDOFpk3pauQkdHgjEBMt_s_2Ttv2irRt772mqpyWlkQtdCrpTlT4812OWHxME6XCIO6RLzvvCjRSmxcn9M7JnJ81NnfS2WOVk7BWKp2Blc-QqORSvgNisFjZ4vl7rcBzwS3y48LlVt01CYgr3XrfpmCyTXDt0cVMMbKeJP_WJ77RYsoOHmzv-SwYAD9ipSZ1GFFW6nQ3NYvuaBRR8gJQn57QlfDBKfakqAIMG4UEEeXtm1NApZidEbhI2OswBWfbCtNMftEUu2dkjeL3Rrq8QcL0gG87kX4KRS1TCjU3Vfjh2529yx5X3snWO_jJgjFA2KH1YO3Dbfkw-81Y97q9AgDjYbddBsmzAM5xEfN6iTkM1orutW1AcC2f_abeEBGe5Y0q-0P8f5Y8wr5Eny2Bm9aTibx3qqZ4MqEPg-T6MBPJNhMJiawA2JjDrS05SHbH2cskifCOdTKgp19-h0TGlDTD-7wQINiIQBo2F8-Hn6_l38xvWuqbytGSHTcy7a2XAdyo91usO42GC5VRMfdLxBelIyq4JpAr8hIlrKxgdGRvl4uyWv5VeK7eCGcwx_sVgw28xxo96o1mPv3DwvXj_ulfKMjgzEqt5Oa9uIqWKGCQqVoB1vnBJi-2JXbVWy7uHdYfln0IbDt-h8zv6DokgZXrKsxP7tjo6eOfneLm4OQPMAMzPGruhu3da5fyUdJ5tfobNN1vU9itB7-YOlD5iBoyDrnHioFoORzxWbRaEycNKVDKyC8UdmlhYJ_hQShGe_jGkYNcEOjambR-JK2OCgCuBa-_9cEUq1M_IsDpCcyxuQTatLICrR7KcoovCFWtz0Gzj_osMU1PP_9K8Y5kXq-C8BF9K_RN0yAvyVyYtU8OwMPnjJzLgkHd3B3nndnZKdipLE8HEg79J0J4PMTk4w1wbL4xNpC7fvwP)

### 6.3 Qui est inversible ?

**a. Modulo 21, parmi 4, 9, 10, 14, 20** : il faut être premier avec 21 $= 3 \times 7$. 4 oui, 9 non (multiple de 3), 10 oui, 14 non (multiple de 7), 20 oui. Inversibles : 4, 10, 20.

**b. Modulo 26** : a est inversible si et seulement si a est premier avec $26 = 2 \times 13$, donc impair et non multiple de 13. Entre 1 et 25 : 1, 3, 5, 7, 9, 11, 15, 17, 19, 21, 23, 25 — soit 12 valeurs.

### 6.4 Équations modulaires

- $5x \equiv 3\ [11]$ : l'inverse de 5 modulo 11 est 9 ($5 \times 9 = 45 \equiv 1$), donc $x \equiv 27 \equiv 5\ [11]$.
- $7x \equiv 5\ [18]$ : l'inverse de 7 modulo 18 est 13 ($7 \times 13 = 91 = 5 \times 18 + 1$), donc $x \equiv 65 \equiv 11\ [18]$.
- $9x \equiv 12\ [17]$ : l'inverse de 9 modulo 17 est 2 ($9 \times 2 = 18 \equiv 1$), donc $x \equiv 24 \equiv 7\ [17]$.
- $6x \equiv 5\ [9]$ : aucune solution, 6x est multiple de 3, 5 ne l'est pas.
