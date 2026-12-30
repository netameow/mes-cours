> [!note]
> **Version simple – l'essentiel en 2 minutes**
> - On programme la méthode de [[3 – Méthode du pivot de Gauss]] en deux fonctions : **triangulariser**, puis **remonter**.
> - La matrice est une **liste de listes** `m` (une sous-liste par ligne), le second membre une liste `v` : le système s'écrit $MX=V$.
> - **Triangularisation** : pour chaque colonne $k$, on choisit un **pivot non nul** (échange de lignes si besoin), puis on annule les coefficients sous le pivot avec $L_i\leftarrow L_i-\frac{a_{ik}}{a_{kk}}L_k$, second membre compris.
> - **Remontée** : on parcourt les lignes **de bas en haut** ; chaque inconnue se déduit de celles déjà connues : $x_i=\dfrac{v_i-\sum_{j>i}t_{ij}x_j}{t_{ii}}$.
> - Si une colonne n'offre **aucun pivot non nul**, le système n'a pas de solution unique : on lève une erreur plutôt que de diviser par $0$.

> [!warning]
> **Pièges** : (1) **pivot nul** : ne jamais diviser par $a_{kk}=0$, on échange d'abord avec une ligne du dessous — et si toute la colonne est nulle sous la diagonale, pas de solution unique ; (2) **divisions flottantes** : utiliser `/` (jamais `//`, qui tronque) et convertir en `float` dès le départ, sinon les facteurs d'élimination sont faux ; (3) **copie de la matrice** : travailler sur une copie profonde, car `m.copy()` ne copie que la liste extérieure et les lignes restent partagées avec l'original.

---

## 1. Représenter un système en Python

Un système de $n$ équations à $n$ inconnues $MX=V$ se représente par :

- `m` : liste de $n$ listes de $n$ nombres, `m[i][j]` étant le coefficient de la $j$-ième inconnue dans la $i$-ième équation ;
- `v` : liste de $n$ nombres, le second membre.

Par exemple, le système inventé qui servira de fil rouge,
$\begin{cases}2y+z=3\\x-y+2z=-3\\2x+y-z=5\end{cases}$, s'écrit :

```python
m = [[0, 2, 1], [1, -1, 2], [2, 1, -1]]
v = [3, -3, 5]
```

Le premier coefficient est **nul** : comme à la main (voir [[3 – Méthode du pivot de Gauss]]), il faudra permuter les lignes, automatiquement.

## 2. L'algorithme en deux temps

```mermaid
flowchart TD
    A["Système MX = V"] --> B["Triangularisation<br/>pivot + élimination sous la diagonale"]
    B --> C{"Pivot non nul<br/>à chaque colonne ?"}
    C -- non --> D["Pas de solution unique<br/>erreur"]
    C -- oui --> E["Système triangulaire TX = W"]
    E --> F["Remontée<br/>de la dernière ligne à la première"]
    F --> G["Solution X"]
```

Triangularisation : de l'ordre de $n^3$ opérations ; remontée : $n^2$.

## 3. Triangularisation

### 3.1 Le principe

À l'étape $k$ (colonne $k$, en numérotant à partir de $0$ comme Python) :

1. **Choisir le pivot** : parmi les lignes $i\geq k$, prendre celle dont $|a_{ik}|$ est le plus grand (**pivot partiel**) et l'échanger avec la ligne $k$. Choisir le plus grand en valeur absolue, et pas seulement un coefficient non nul, limite les erreurs d'arrondi des flottants. Si ce maximum est (quasi) nul, le système n'a pas de solution unique.
2. **Éliminer** : pour chaque ligne $i>k$, calculer le facteur $f=\frac{a_{ik}}{a_{kk}}$ et faire $L_i\leftarrow L_i-fL_k$, **y compris sur le second membre**. Le coefficient $a_{ik}$ devient $0$.

Après les étapes $k=0,\dots,n-2$, la matrice est triangulaire supérieure.

### 3.2 Le code

```python
def triangulariser(m, v):
    n = len(m)
    a = [list(map(float, ligne)) for ligne in m]  # copie profonde, en flottants
    b = list(map(float, v))
    for k in range(n):
        # pivot partiel : plus grand |a[i][k]| pour i >= k
        p = max(range(k, n), key=lambda i: abs(a[i][k]))
        if abs(a[p][k]) < 1e-12:
            raise ValueError("pas de pivot non nul : système sans solution unique")
        if p != k:
            a[k], a[p] = a[p], a[k]
            b[k], b[p] = b[p], b[k]
        for i in range(k + 1, n):
            facteur = a[i][k] / a[k][k]
            for j in range(k, n):
                a[i][j] -= facteur * a[k][j]
            b[i] -= facteur * b[k]
    return a, b
```

Points à retenir :

- La copie `[list(...) for ligne in m]` crée de **nouvelles sous-listes** : l'original `m` n'est pas modifié, on pourra vérifier la solution dans le système de départ.
- La boucle intérieure commence à `j = k` : les colonnes avant $k$ sont déjà nulles sous la diagonale, inutile de les recalculer.
- Test `< 1e-12` plutôt que `== 0` : un pivot « presque nul » issu des arrondis doit aussi être rejeté.

### 3.3 Sur l'exemple

Étape $k=0$ : dans la colonne $0$, les coefficients sont $0,1,2$ ; le pivot partiel choisit la ligne $3$ ($2$) et l'échange avec la ligne $1$. On élimine ensuite $x$ de la ligne $2$ (facteur $\frac12$) ; la ligne $3$ a déjà un $0$.

$$
\begin{pmatrix}2&1&-1\\0&-\frac32&\frac52\\0&2&1\end{pmatrix}
\begin{pmatrix}x\\y\\z\end{pmatrix}=\begin{pmatrix}5\\-\frac{11}{2}\\3\end{pmatrix}
$$

Étape $k=1$ : dans la colonne $1$, entre $-\frac32$ et $2$, le pivot partiel choisit $2$ : échange des lignes $2$ et $3$, puis $L_3\leftarrow L_3+\frac34L_2$ (facteur $-\frac34$) :

$$
\begin{pmatrix}2&1&-1\\0&2&1\\0&0&3{,}25\end{pmatrix}
\begin{pmatrix}x\\y\\z\end{pmatrix}=\begin{pmatrix}5\\3\\-3{,}25\end{pmatrix}
$$

Système triangulaire, équivalent au départ.

## 4. Remontée

### 4.1 Le principe

Dans un système triangulaire $TX=W$, la dernière équation ne contient que $x_{n-1}$ : $x_{n-1}=w_{n-1}/t_{n-1,n-1}$. Puis, en remontant, chaque équation $i$ ne contient qu'une inconnue encore inconnue, $x_i$, les suivantes $x_{i+1},\dots,x_{n-1}$ étant déjà calculées :

$$
x_i=\frac{w_i-\sum_{j=i+1}^{n-1}t_{ij}x_j}{t_{ii}}
$$

### 4.2 Le code

```python
def remontee(t, v):
    n = len(t)
    x = [0.0] * n
    for i in range(n - 1, -1, -1):  # de la dernière ligne à la première
        reste = v[i] - sum(t[i][j] * x[j] for j in range(i + 1, n))
        x[i] = reste / t[i][i]
    return x
```

`range(n - 1, -1, -1)` parcourt $n-1,\dots,0$ (borne $-1$ exclue).

### 4.3 Sur l'exemple

$$
z=\frac{-3{,}25}{3{,}25}=-1,\qquad
y=\frac{3-1\times(-1)}{2}=2,\qquad
x=\frac{5-1\times2-(-1)\times(-1)}{2}=1
$$

Solution : $(x,y,z)=(1,2,-1)$.

## 5. Assembler et vérifier

```python
def resoudre(m, v):
    t, w = triangulariser(m, v)
    return remontee(t, w)

m = [[0, 2, 1], [1, -1, 2], [2, 1, -1]]
v = [3, -3, 5]
t, w = triangulariser(m, v)
print(t)            # [[2.0, 1.0, -1.0], [0.0, 2.0, 1.0], [0.0, 0.0, 3.25]]
print(w)            # [5.0, 3.0, -3.25]
x = remontee(t, w)
print(x)            # [1.0, 2.0, -1.0]
print(m)            # inchangée : [[0, 2, 1], [1, -1, 2], [2, 1, -1]]

# Vérification par substitution dans le système de départ
for i in range(3):
    print(sum(m[i][j] * x[j] for j in range(3)), v[i])
# 3.0 3
# -3.0 -3
# 5.0 5
```

La substitution donne bien, ligne par ligne, $3$, $-3$ et $5$, c'est-à-dire exactement `v`. Contrôle indépendant avec NumPy :

```python
import numpy as np
print(np.linalg.solve(np.array(m, float), np.array(v, float)))
# [ 1.  2. -1.]
```

> [!tip]
> **Réflexe** : toujours vérifier une solution calculée par substitution dans le système **d'origine** (d'où l'intérêt de ne pas écraser `m`). Avec des flottants, comparer à une tolérance près (`abs(ecart) < 1e-9`) plutôt qu'avec `==`.

## 6. Exercices corrigés

**Exercice 1 – Remontée à quatre inconnues.** Résoudre à la main, puis avec `remontee` :

$$
\begin{cases}x+y+z-t=5\\2y+z+t=-4\\3z-t=6\\-2t=6\end{cases}
$$

*Correction* : $t=-3$, puis $z=\frac{6+t}{3}=1$, $y=\frac{-4-z-t}{2}=-1$, $x=5-y-z+t=2$. En Python, `remontee([[1,1,1,-1],[0,2,1,1],[0,0,3,-1],[0,0,0,-2]], [5,-4,6,6])` renvoie `[2.0, -1.0, 1.0, -3.0]`.

**Exercice 2 – Système complet.** Résoudre $\begin{cases}2x+y-z=3\\x+3y+2z=9\\x-y+z=0\end{cases}$ avec `resoudre`, et donner le système triangulaire intermédiaire.

*Correction* : la triangularisation donne $t=[[2.0,1.0,-1.0],[0.0,2.5,2.5],[0.0,0.0,3.0]]$, $w=[3.0,7.5,3.0]$, puis la remontée $z=1$, $y=\frac{7{,}5-2{,}5}{2{,}5}=2$, $x=\frac{3-2+1}{2}=1$. Solution $(1,2,1)$, vérifiable par substitution : $2+2-1=3$, $1+6+2=9$, $1-2+1=0$ ✅

**Exercice 3 – Cas sans solution unique.** Que fait `triangulariser([[1, 2], [2, 4]], [3, 7])`, et pourquoi ?

*Correction* : après $L_2\leftarrow L_2-2L_1$, la colonne $1$ ne contient plus que des zéros sous la diagonale : aucun pivot non nul à l'étape $k=1$, la fonction lève `ValueError`. En effet les deux équations sont incompatibles ($x+2y$ vaudrait à la fois $3$ et $3{,}5$) : pas de solution, donc a fortiori pas de solution unique (voir les trois issues dans [[3 – Méthode du pivot de Gauss]]).

**Exercice 4 – Le piège de la copie.** Que vaut `a` après `a = [[1, 2], [3, 4]]; c = a.copy(); c[0][0] = 99` ?

*Correction* : `a` vaut `[[99, 2], [3, 4]]` : `copy()` ne duplique que la liste extérieure, les sous-listes sont partagées. C'est pour cela que `triangulariser` reconstruit chaque ligne.

> [!tip]
> **Quiz** : [Tester ses connaissances](https://netameow.github.io/mes-cours/test?data=hVbrbts2FH6VA8OAU0DxtUkXF8EwtMAwIEXTXX6pRs1IVMpaIhVS8pIZBvoOe4H9KpK9ht-kT7LvkLLsXNoBuUgUeS7f-c53uOosO9NR1Kk6086vo_7wBX39_Dedq6WpKJX0s6idI6np_Kb6aDRNaWmFIlNTJuprkhW9e_WmE3UUjv9uldCXdS6scqJSRkdUeju6znnn5i75iA2S7ebqUksXkZWF0dXmTkaUmFJJFz66Ck84kqqlcrDkKMtNVQmN9T7cpZ1pvOqIzjQTuZNRR8L9W73noScujE0pF8ETLUgsZUI1HsNCWsOTc6Z2JG5gF58QgcwylSiJV41kOe5UwDnMJCY3mg316VVPuoqcrHNZ8FanqDJ1Bcu7bbwDx3NJ3gW-pEpcGi2wclX3VE66d0OCSuEzdiavGTFEoa5qySkyopcjPCzwUGV4uMLDb4pgIcDaFR9Wi8W6S0tRVzSM-Iu7cdXmtpAwLygzNtnc-Rgf-GEHFhiGkndm68ijCR4wkmc4buqlFPU9SLwbdqoWazqkjLb-XxLyaTKm0tSWuhmd8mfsHDS7-nQuLMlrWZSIszFzetzlMjeZnI67lDJ8cNbNTifdFodxg0OR4MFw4M0RGjRuuviwjc2vsc-9tffvK1WAVNsvs4DnOUcrNAKXiLoxRZt_KO8JBcBAk_tge5QzkVQSB9Pe5i5XhdKe7oEr3bMPCt5ymVXCWvMn8TujdfZhEUr19fOXp-HfI_Mc3XBz8GxOnqplzqwAcTzHfHsASbSNVQhDoitzpMZMO2x6x6GrUHRbiUs0FxoNuCY0F_NQxXkcn5xENJ5FFE8iej6bzfv0S85NXaEnE3RcZWsF02go79Y3ja8t95DvVSqtyYxOd3SdPKTrT6Xd3Dr4BR3ieHTP40tKmCT9kCne4uEMP1g7OZkD5m2ibdBosk8IAOYempp_g89x3NGH3EMaFRh1Zii6B9eySBz4xYgO_S-gBlwJ7IPGvKQPxxG08EtEQ8ZXEAQFmfMneZ3kNRSrlLZgkeopjQWA1crNsIXkeQNJpvK8AeWVQQtsboNgXJg6AaNAtVYKA8xNNMr62ga99OIIKZFWq80tHDJRISI4Gt6nNEfTkyKlKSS5Wo3W6zbJ6fxpoIYBmNet4ZDGlLo3qMfxYIK_Y27h1lO74RqfDo4YyrbHxs8GY6yOVtH6aNfDR496OB71j1DH_nCGlXi8_4LompemUd-BhFbqpQHv5gEqKQ_iGEUaMRGwfYL6UgwjxzNU88f_77HBYO5ly6tzGDQYdVUL5QsaDGjcsG9CkMMc_cZFmPSP-gSZ3AqBk5iKYKg1-qre3LGm5fe1gbvHmhQ9xRtZjjFw_Cz9C21sWpSOH7bQaz-A0HIiT3ge8eR9Sn0igpdS-v4Fv0QCQZsjQfAI__Hg2FCYj8wpsps7V-eVqL4_DP7w7R6mmjcR9NCh_ipDMfZGqgy5gKbN0AQXMYqq7b2A9WQKaQIAok744HYeRWGVl5TOlFbog4gKoRx9Ev7f_u7tlKQ3KMd1KE8ul0iLd0lrGR1WLV9VLDMGu5Z88YiIrN1-K04JnVKx-bdAfzd3nkvmA7Y-HK9Pz27eKHaLnl-ScPnwNcOgaUeP1MDJs69FaHdzwqXCY_TkpUT7G0iqXGm0umBymAJBhcp48INI-6pFJHJj3TenDkRSxCU3Gj8s8NDI5FlPZBniDgQuwBXFo7u9ZLEupVyARpxwSwwF5NmRNGlwMEvkJTjMCsw04LxF7bbTJvO0wEcP-s66A1qMOA8jVEQWFzi1LeEP31VV9EV702ylc8FNWXJbc5IABTlDpBp9XK3G6_U3xBHZbK-YteJZ0DMleB5gQT5w6YOFW9AnVL1RkT69rS8gGo9TCRcdFoGWU1ewHipb5rgzsjW1xIVRV834ZnSBmQNP9y9yHpGTh7pxhppDIvjMPSH67v0k4pucL4sow6UDkYumNHtZQwofFeYecrP1fw)
