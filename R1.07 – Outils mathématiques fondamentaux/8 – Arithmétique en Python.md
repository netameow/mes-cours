> [!note]
> **Version simple – l'essentiel en 2 minutes**
> - On programme l'arithmétique théorique de R1.06 (division, PGCD, Bézout, $\mathbb{Z}/n\mathbb{Z}$) : **algorithmes, coût, vérification en Python**.
> - `a // b` = quotient, `a % b` = reste, `divmod(a, b)` = les deux. Le reste a le signe du diviseur.
> - Primalité par divisions successives : essayer $2 \le d \le \sqrt{n}$ suffit, complexité $O(\sqrt{n})$.
> - Mais la taille de l'entrée est le nombre de bits $p$ de $n$, et $\sqrt{n} \approx 2^{p/2}$ : **exponentiel en $p$**. D'où tests probabilistes et solidité de RSA.
> - Euclide : $(a,b) \leftarrow (b, a \bmod b)$ jusqu'au reste nul. Euclide **étendu** traîne les coefficients de Bézout, donc donne les **inverses modulaires**.
> - Dans $\mathbb{Z}/n\mathbb{Z}$, tout se calcule avec `% n` ; les tables montrent diviseurs de zéro ($n$ composé) et inversibles ($i$ premier avec $n$).

> [!warning]
> **Pièges** : (1) `range(2, n)` sans sortie anticipée fait $n-2$ tours et dit 0 et 1 premiers ; (2) oublier le `+1` de `range(2, isqrt(n) + 1)` rate les carrés parfaits ; (3) un compteur sans `return` mesure le pire cas, pas le temps sur les composés ; (4) modulo un composé, un coefficient non inversible peut rendre un système sans solution.

---

## 1. Division euclidienne : `//`, `%`, `divmod`

Pour $b>0$ : $a = bq + r$, $0 \le r < b$. Python donne $q$ et $r$ directement :

```python
a, b = 14, 4
print(a // b, a % b, divmod(a, b))          # 3 2 (3, 2)
print(f"{a} = {b} * {a // b} + {a % b}")    # 14 = 4 * 3 + 2
```

La f-string insère l'expression entre accolades dans le texte. Pour les négatifs, le quotient est arrondi vers le bas, le reste garde le signe du diviseur :

| $a$ | $b$ | `a // b` | `a % b` | Vérification |
| --- | --- | --- | --- | --- |
| 14 | 4 | 3 | 2 | $14 = 4\times 3 + 2$ |
| -14 | 4 | -4 | 2 | $-14 = 4\times(-4) + 2$ |
| 14 | -4 | -4 | -2 | $14 = (-4)\times(-4) - 2$ |

Pour $n>0$, `x % n` est donc **toujours** dans $\{0,\dots,n-1\}$ : représentant canonique dans $\mathbb{Z}/n\mathbb{Z}$ (section 6).

## 2. Primalité par divisions successives

### 2.1 Version naïve et compteur

$n$ est premier si aucun $i$ entre $2$ et $n-1$ ne le divise. Avec compteur, on voit le coût :

```python
def premier_naif(n):
    tours, resultat = 0, n >= 2
    for i in range(2, n):
        tours += 1
        if n % i == 0:
            resultat = False
    return resultat, tours

print(premier_naif(47), premier_naif(45))   # (True, 45) (False, 43)
```

Toujours $n-2$ tours, même si $45$ est démasqué dès $i=3$ ; et sans le garde-fou `n >= 2`, 0 et 1 seraient annoncés premiers (boucle vide).

### 2.2 S'arrêter à $\sqrt{n}$

Si $n = uv$ avec $2 \le u \le v$, alors $u^2 \le n$, donc $u \le \sqrt{n}$ : un composé a toujours un diviseur entre $2$ et $\sqrt{n}$. Avec sortie anticipée :

```python
from math import isqrt

def premier(n):
    if n < 2:
        return False
    for d in range(2, isqrt(n) + 1):
        if n % d == 0:
            return False
    return True

print([premier(n) for n in (0, 1, 2, 34, 37, 47)])
# [False, False, True, False, True, True]
```

`isqrt(n)` $=\lfloor\sqrt{n}\rfloor$, exact en entiers (contrairement à `n ** 0.5`). Le `+1` inclut $\lfloor\sqrt{n}\rfloor$ (pour $n=49$, essayer $d=7$). Avec compteur, 47 passe de 45 tours à **5** :

```python
def premier_compte(n):
    if n < 2:
        return False, 0
    tours = 0
    for d in range(2, isqrt(n) + 1):
        tours += 1
        if n % d == 0:
            return False, tours
    return True, tours

print(premier_compte(47))      # (True, 5)
print(premier_compte(45))      # (False, 2) : démasqué à d = 3
print(premier_compte(999983))  # (True, 998)
```

```mermaid
flowchart TD
    A["n < 2 ?"] -->|oui| B["pas premier"]
    A -->|non| C["d : 2 .. isqrt(n)"]
    C --> D{"n % d == 0 ?"}
    D -->|oui| B
    D -->|non| C
    C -->|boucle épuisée| E["premier"]
```

## 3. Complexité : en $n$, puis en nombre de bits

### 3.1 Grand O, compteur, chronomètre, courbe

La **complexité** compte les opérations selon la taille de l'entrée, au **pire cas**, à constante près ($O$). Pour `premier`, pire cas = $n$ premier : $\lfloor\sqrt{n}\rfloor - 1$ tours, donc $O(\sqrt{n})$.

Pour l'illustrer : **chronométrer** (sensible à la machine ; moyenner avec `timeit`) ou **compter** les itérations (reproductible). Un compteur **sans sortie anticipée** trace le pire cas régulier ; avec `return` anticipé, les composés à petit facteur chutent près de zéro (dents de scie).

`plt.plot(x, y)` relie les points $(x_i,y_i)$ de deux listes de même longueur :

```python
import matplotlib.pyplot as plt
from math import isqrt

def tours_pire_cas(n):
    return max(isqrt(n) - 1, 0)

abscisses = [1000 * i for i in range(1, 51)]   # 1000 .. 50000
plt.plot(abscisses, [tours_pire_cas(n) for n in abscisses])
plt.xlabel("n"); plt.ylabel("itérations (pire cas)"); plt.show()
```

Courbe en racine : $n\times100$ ⇒ travail $\times10$. Rassurant, mais trompeur.

### 3.2 La vraie taille : le nombre de bits

$n > 0$ s'écrit sur $p$ bits, $2^{p-1} \le n < 2^p$, soit $p = \lfloor\log_2 n\rfloor + 1$ ; Python : `n.bit_length()`.

```python
print([(n, n.bit_length()) for n in (1, 2, 3, 4, 47, 1000)])
# [(1, 1), (2, 2), (3, 2), (4, 3), (47, 6), (1000, 10)]
```

Or $n \approx 2^p$ donc $\sqrt{n} \approx 2^{p/2}$ : **exponentiel en $p$**, $O(2^{p/2})$. Dix bits de plus ⇒ travail $\times 32$. Retracer le compteur avec `bit_length()` en abscisse transforme la « racine » en exponentielle.

| $n$ premier | Bits $p$ | Itérations |
| --- | --- | --- |
| 47 | 6 | 5 |
| 10 007 | 14 | 99 |
| 999 983 | 20 | 998 |
| $\approx 2^{2048}$ (taille RSA) | 2048 | $\approx 2^{1024}$ : inenvisageable |

> [!tip]
> **Réflexe** : pour un algorithme sur des entiers, la taille de l'entrée est le **nombre de bits**, pas la valeur. $O(\sqrt{n})$ a l'air doux ; $O(2^{p/2})$ dit la vérité.

### 3.3 Tests probabilistes et RSA (facultatif)

Il existe des tests de primalité **polynomiaux en $p$** (déterministe AKS, peu utilisé ; probabilistes très rapides). **Test de Fermat** : si $n$ premier et $a$ non multiple de $n$, $a^{n-1} \equiv 1\ [n]$. Si une base $a$ au hasard donne $a^{n-1} \not\equiv 1\ [n]$, $n$ est **certainement** composé ($a$ témoin) ; sinon *probablement* premier. `pow(a, n-1, n)` évite de former $a^{n-1}$ :

```python
print(pow(2, 340, 341))   # 1 : 341 passe le test en base 2...
print(11 * 31)            # 341 : ...alors qu'il est composé
```

341 est un **pseudo-premier de Fermat** en base 2 ; les nombres de Carmichael (561, …) passent pour toute base première avec eux. Miller-Rabin (`sympy.isprime`, certain sous $2^{64}$) rend l'erreur négligeable.

Pour la **factorisation**, aucun algorithme polynomial en $p$ n'est connu (meilleurs : supra-polynomiaux). Cette asymétrie protège **RSA**, module semi-premier (produit de deux premiers) de 2048 bits ou plus.

## 4. PGCD : Euclide en boucle `while`

Si $a = bq + r$, alors $\mathrm{PGCD}(a,b) = \mathrm{PGCD}(b,r)$. On remplace le couple par (diviseur, reste) jusqu'au reste nul ; le PGCD est le dernier reste non nul : $120 = 42\times2 + 36$, $42 = 36\times1 + 6$, $36 = 6\times6 + 0$, donc $\mathrm{PGCD}(120,42)=6$.

```python
def pgcd(a, b):
    a, b = abs(a), abs(b)
    while b != 0:
        a, b = b, a % b
    return a

print(pgcd(120, 42), pgcd(42, 120))   # 6 6
```

`a, b = b, a % b` évalue la droite **avant** d'affecter : pas de temporaire. Étapes en $O(p)$ (reste au moins divisé par 2 toutes les deux étapes) : rapide même sur des milliers de bits.

## 5. Euclide étendu : traîner Bézout

Chaque reste est combinaison linéaire des $a,b$ de départ : on fait évoluer les coefficients $(u,v)$, $r = ua+vb$. Départ : $(1,0)$ et $(0,1)$. Si $r_2 = r_0 - qr_1$, alors $u_2 = u_0-qu_1$, $v_2 = v_0-qv_1$. Trace $(120,42)$ :

| $r$ | $q$ | $u$ | $v$ | Contrôle $120u+42v$ |
| --- | --- | --- | --- | --- |
| 120 | – | 1 | 0 | 120 |
| 42 | – | 0 | 1 | 42 |
| 36 | 2 | 1 | -2 | 36 |
| 6 | 1 | -1 | 3 | 6 |
| 0 | 6 | 7 | -20 | 0 |

Dernier reste non nul : $6 = 120\times(-1) + 42\times 3$.

```python
def euclide_etendu(a, b):
    # (pgcd, u, v) avec pgcd = u*a + v*b ; suppose a, b >= 0
    r0, r1, u0, u1, v0, v1 = a, b, 1, 0, 0, 1
    while r1 != 0:
        q = r0 // r1
        r0, r1 = r1, r0 - q * r1
        u0, u1 = u1, u0 - q * u1
        v0, v1 = v1, v0 - q * v1
    return r0, u0, v0

print(euclide_etendu(120, 42))   # (6, -1, 3)
print(euclide_etendu(53, 120))   # (1, -43, 19)
```

> [!warning]
> **Invariant** : $r_0 = u_0a + v_0b$ et $r_1 = u_1a + v_1b$ à chaque tour. Les trois mises à jour utilisent **le même $q$**, calculé avant de modifier les restes.

## 6. Opérations dans $\mathbb{Z}/n\mathbb{Z}$

### 6.1 Tables

Table d'addition : $(i+j)\bmod n$ en ligne $i$, colonne $j$ ; multiplication : $(ij)\bmod n$. En listes de listes :

```python
def table(n, operation):
    return [[operation(i, j) % n for j in range(n)] for i in range(n)]

print(table(7, lambda i, j: i + j)[5][6])   # 4 : 5 + 6 = 11 = 7 + 4
print(table(6, lambda i, j: i * j)[2][3])   # 0 : 2 x 3 = 6 = 0 dans Z/6Z
```

Affichage en grille : `np.array(...)` ou `DataFrame` pandas ; contenu inchangé.

### 6.2 Ce que révèlent les tables ($n = 6, 7, 9, 11$)

| Observation | Addition | Multiplication |
| --- | --- | --- |
| Zéros | un par ligne/colonne : l'opposé de $i$ est $n-i$ | hors ligne/colonne 0 : présents si $n$ composé ($2\times3\equiv0\ [6]$, $3\times3\equiv0\ [9]$), absents si $n$ premier |
| Uns | – | un dans la ligne $i$ ssi $i$ premier avec $n$ : 2 lignes ($n=6$), 6 ($n=7$), 6 ($n=9$), 10 ($n=11$) |

Modulo un composé, **diviseurs de zéro** donc : « produit nul ⇒ facteur nul » tombe. Un $1$ en ligne $i$ = **inverse** de $i$, existant ssi $\mathrm{PGCD}(i,n)=1$.

### 6.3 Inverse modulaire

Si $\mathrm{PGCD}(x,n)=1$, Bézout donne $ux + vn = 1$, donc $x^{-1} \equiv u\ [n]$. Exemple : $-43\times53 + 19\times120 = 1$, donc $53^{-1} \equiv -43 \equiv 77\ [120]$ (contrôle : $53\times77 = 4081 = 34\times120 + 1$).

```python
def inverse_mod(x, n):
    g, u, _ = euclide_etendu(x % n, n)
    return u % n if g == 1 else None

print(inverse_mod(53, 120), inverse_mod(42, 120))   # 77 None
print(pow(53, -1, 120))   # 77 : Python le fait aussi (erreur si inexistant)
```

### 6.4 Systèmes : coefficient non inversible

$\begin{cases}55a+b\equiv16\\3a+b\equiv14\end{cases}$ dans $\mathbb{Z}/120\mathbb{Z}$ donne par soustraction $52a \equiv 2\ [120]$. Or $52a$ est divisible par 4, pas 2 : **aucune solution**. En général $(i-i')a \equiv j-j'\ [n]$ exige que $\mathrm{PGCD}(i-i',n)$ divise $j-j'$, et l'unicité exige $i-i'$ inversible. « Diviser des deux côtés » ne survit pas modulo un composé.

> [!tip]
> **À toi de jouer** : 9 questions vrai/faux, QCM et complétion (signes de `//`/`%`, compteur, bits, Euclide, inverse de 53 modulo 120, diviseurs de zéro, pseudo-premier), correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=hVbbbttGEP2VKcHCMkLZokRLiVujaJO2KJAiSftWy4FX5CrelNylyV3ViSCg_9Af6GP13j_Qn_RLemZ5kWInyIPlvc6emTlzhutgFZzHUWCD8-CX-GQ0o__-_Iu-rZS9KXZbq26dJKnp5Tt7YzSd06oSioyjpXB3Eb16-jNJS6kpypxPGx1EgYKpZ2qlakxJujRXmZJay4jKShUiV3a3jZo78q6ZfO9P4SVLSq9kVcuaCpO5XKgKwx7ACcxnwfnlOhAetcRTLTRRVUZnylIu6dYZiyctsSleWIga2MNhnNAFJTSfW1XA7mCYHNMjGocRiZVMyWnCc1aSNe6tcbgLI5WkEQObkEoVA2D_RIzB7xgUKQYGkILhhE8Nx5gPEx76kV_cr2H7KgpucfEVArsSOaO8Zlynp5Rc8xE_-9JP-rh_AwMVP-JTFFxtIh8BWznZBOFXRaGGb24VNq6EDl7C8xX7lhu4ErrX42bNrXBSYyMzen9yPq9vK7vWmxChQiSWIrXSVT5Rpt5tSezDgu1SWgS7O7T7m2xlHOLdR4id5gjZJQbs8UtcJcvxrahmvCFhAlLIQmGpFBVlLW1qql2ayrpWK1lHpHLMl0u8lx1hUbzD8Rz588fxPJzLOr9bH7P7TjGuj4Rw3MQvnM8LYW-qYq34wmaQzI4RpGlIKWCFU4TugibTxmgyo68peRLSV5QLWhiQF9QFLiVpHNEkoiSis4imCOSZTzIg9nGZPGBOcobRFH_8P-kI8tQUC5AYLnONVIKrq0bAmeL9q9dLg6ihaKgS-o0c4HnvgMf_iOLj609xZynyuiUPmDOfi7KszB2NX5c9MfrgHW6vy9Oxp0iKVFiSd6XRILGSOfMVkDRwo2ZQzQtlkTyAZdFAUQmVc2Yk5UdcV7ut7IOS3CeLJ3RI9dFum0KMkH-koQxbm-CfyN8Yr1Jen8IXgx7tccsrk78DFiU8MNz9BAMuL4MvgysEnUPxghUAwiRSSeFARLSANWZmOFigkBCIBXTJr7519a07AvF71dAuZ0qwi5VmSoeigYKllz8-fdZ7y3lmb5cISOsvsg0J_QdW9snNjjpdPKfrP24UCxl9cUGjc2JkYKTHtF7Hmw0trj_u3qhx7LmkQnaJySqj8NIBNBYerqjUSNRZyuKJGjQQp1S6O77z3W773jh7QkCKmHf3VsJZEB3XNXQqBvXHpD0zSmhuI-ZqgdNezg3F41EfBqb8h5XAJgc4wmZ8_bXC_ADaHhANY6_OXDpj79JHH8U2fvkkTnnHWt3pNB5u4szzo7b_8As4uTfgTU-64uwSg6Yndea4YDQYw-f2zSXmEoSRbmXiFeWEWPpL6eyQ-6OGYzrNHSB8olJbier8bZ8aJpPe8NmEa_1JP2cYFxR3hZz3TrEP7U3P4-bgbMZSBhioyX8RNXRKWOyMzWbcM0ePY1bAfe_kq3jUV5XP5uxhR0w4K_ET_Mx496ecqXGnuFbAjoNOiBJlLh4GHwgyAcFrlXmxWP-2OcWjB9Pw833Rt4OD6GMmb51aoaXP53Q5vfJKJhtGZB-0FGB4D901UFRugJ5QWL2PKaRCqBps2m1rT82WMlCFVgm7BtpH6vF9sXv2wNHp4QtR09X2bozQ7HxP568zrQglp7ABWng_oEO-3XxG9ScJpzSO96bjRq76jt-JPLd7BCUzw65ZIzg_yAoQmcD4ukLjOyFoDLf3g01mOWET3wZFydfYUQ631PuGyPx4oP1oNJNkxJ2nyRejpEtAvuo_aBj_wQfEA4-vNv8D)

## 7. Exercices corrigés

**7.1 Compteurs.** Tours de la version naïve pour $n=45$, $n=47$ ? Version $\sqrt{n}$ avec sortie anticipée ? — Naïve : $n-2$, soit 43 et 45. Version $\sqrt{n}$ : 45 démasqué à $d=3$ ⇒ **2 tours** ; 47 premier, jusqu'à $\lfloor\sqrt{47}\rfloor=6$ ⇒ **5 tours**.

**7.2 Bézout puis inverse.** $\mathrm{PGCD}(120,53)$, coefficients, inverse de 53 dans $\mathbb{Z}/120\mathbb{Z}$ ? — $120=53\times2+14$, $53=14\times3+11$, $14=11+3$, $11=3\times3+2$, $3=2+1$, $2=1\times2$ : PGCD $=1$ ; `euclide_etendu(53, 120)` donne $-43\times53+19\times120=1$, donc $53^{-1}\equiv77\ [120]$.

**7.3 Table de $\mathbb{Z}/9\mathbb{Z}$.** Inversibles ? Diviseur de zéro ? — Inversibles : $1,2,4,5,7,8$ (premiers avec 9, lignes contenant un 1). Diviseur de zéro : $3\times3\equiv0\ [9]$.

**7.4 Bits.** 1 s pour un premier de 40 bits ; estimer 60, puis 2048 bits. — En $2^{p/2}$ : 40→60 bits, $\times2^{10}=1024$, soit ≈17 min ; 2048 bits, $\times2^{1004}$ : impossible.
