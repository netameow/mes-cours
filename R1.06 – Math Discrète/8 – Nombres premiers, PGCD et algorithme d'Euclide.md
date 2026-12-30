> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Les nombres premiers sont les **briques de base** des entiers : tout entier se décompose en produit de premiers, comme une molécule en atomes. Le PGCD, c'est la **plus grande brique commune** à deux nombres. Et l'algorithme d'Euclide le trouve **sans décomposer** : on remplace le grand nombre par le reste de la division, encore et encore, jusqu'à tomber sur 0.
>
> - **Nombre premier** : exactement deux diviseurs, 1 et lui-même. **1 n'est pas premier** (un seul diviseur).
> - **Décomposition** : $360 = 2^3 \times 3^2 \times 5$. L'exposant de p dans la décomposition de n s'appelle la **valuation p-adique** $v_p(n)$ : ici $v_2(360) = 3$, $v_7(360) = 0$.
> - **PGCD par décomposition** : on garde chaque premier avec le **plus petit** des deux exposants.
> - **PGCD par Euclide** : $\mathrm{PGCD}(a, b) = \mathrm{PGCD}(b, r)$ où r est le reste de a divisé par b. On recommence jusqu'à un reste nul : le PGCD est le **dernier reste non nul**.
> - **Règle d'or** : multiplier est facile, décomposer est dur. Euclide contourne le problème : il calcule un PGCD de très grands nombres **sans jamais factoriser**.
>
> **Test rapide** : $9900 = 594 \times 16 + 396$, $594 = 396 \times 1 + 198$, $396 = 198 \times 2 + 0$. Dernier reste non nul : 198, donc $\mathrm{PGCD}(9900, 594) = 198$.

> [!warning]
> **Pièges à éviter**
> - **1 n'est pas premier**, et 0 non plus : un premier a exactement deux diviseurs positifs.
> - Dans Euclide, le PGCD est le **dernier reste non nul**, pas le dernier quotient.
> - PGCD par décomposition : on prend le **minimum** des exposants, pas le maximum (le maximum donne le PPCM).
> - « Premiers entre eux » ne veut pas dire « premiers » : 8 et 15 sont premiers entre eux sans être premiers.

---

## 1. Nombres premiers

> [!note]
> **Définition.** Un entier p est **premier** s'il admet exactement deux diviseurs positifs : 1 et p lui-même.

Les premiers commencent par 2, 3, 5, 7, 11, 13, 17, 19, 23, 29… Le seul premier pair est 2. Et 1 est exclu : il n'a qu'un diviseur, ce qui rendrait les décompositions ambiguës ($6 = 2 \times 3 = 1 \times 2 \times 3 = 1 \times 1 \times 2 \times 3 \dots$).

**Pourquoi c'est central en informatique.** Multiplier deux grands entiers est rapide pour un ordinateur. L'opération inverse — retrouver la décomposition en facteurs premiers d'un grand entier — devient en pratique impossible quand le nombre est assez grand. C'est cette **asymétrie** qui protège RSA : la clé publique contient le produit de deux grands premiers, la clé privée exige de les retrouver.

> [!note]
> **Théorème (Euclide).** Il existe une infinité de nombres premiers.

**Preuve par l'absurde.** Supposons qu'il n'y en ait qu'un nombre fini, $p_1, \dots, p_n$. Formons $N = p_1 \times p_2 \times \cdots \times p_n + 1$. Aucun des $p_i$ ne divise N : la division de N par $p_i$ laisse toujours le reste 1. Pourtant N, différent de 0 et 1, a forcément un facteur premier — qui n'est dans la liste de personne. Contradiction : la liste ne peut pas être complète.

## 2. Décomposition en facteurs premiers et valuations

> [!note]
> **Théorème.** Tout entier différent de 0 et 1 se décompose en produit de nombres premiers, de façon unique à l'ordre près : $n = p_1^{k_1} \times p_2^{k_2} \times \cdots \times p_m^{k_m}$.

Exemples : $360 = 2^3 \times 3^2 \times 5$, $882 = 2 \times 3^2 \times 7^2$, $1500 = 2^2 \times 3 \times 5^3$.

> [!note]
> **Définition.** La **valuation p-adique** de n, notée $v_p(n)$, est l'exposant de p dans la décomposition de n. Si p n'apparaît pas, $v_p(n) = 0$.

Pour 882 : $v_2(882) = 1$, $v_3(882) = 2$, $v_5(882) = 0$, $v_7(882) = 2$, et $v_p(882) = 0$ pour tout autre premier p. On peut alors écrire n comme un produit sur **tous** les premiers, presque tous les exposants étant nuls :

$$n = \prod_{p \text{ premier}} p^{v_p(n)}$$

Le symbole $\prod$ est l'équivalent du $\sum$ pour les produits. En pratique, seuls les facteurs avec $v_p(n) \ge 1$ comptent.

**Nombre de diviseurs.** Un diviseur de $n = p_1^{k_1} \cdots p_m^{k_m}$ se construit en choisissant, pour chaque premier, un exposant entre 0 et $k_i$ : il y a donc $(k_1 + 1)(k_2 + 1) \cdots (k_m + 1)$ diviseurs positifs. Exemple : $120 = 2^3 \times 3 \times 5$ a $(3+1)(1+1)(1+1) = 16$ diviseurs positifs.

## 3. PGCD

> [!note]
> **Définition.** Le **PGCD** de deux entiers a et b est le plus grand entier qui divise à la fois a et b. On le note $\mathrm{PGCD}(a, b)$.

Exemples : $\mathrm{PGCD}(12, 20) = 4$, $\mathrm{PGCD}(72, 60) = 12$, $\mathrm{PGCD}(54, 45) = 9$. Deux entiers sont **premiers entre eux** quand leur PGCD vaut 1.

### Par la décomposition

Le PGCD garde chaque premier avec le **minimum** des deux valuations :

$$\mathrm{PGCD}(n, m) = \prod_{p \text{ premier}} p^{\min(v_p(n),\, v_p(m))}$$

Exemple avec 540 et 6174 : $540 = 2^2 \times 3^3 \times 5$ et $6174 = 2 \times 3^2 \times 7^3$. Pour 2 : $\min(2, 1) = 1$ ; pour 3 : $\min(3, 2) = 2$ ; 5 et 7 n'apparaissent que d'un côté, minimum 0. Donc $\mathrm{PGCD}(540, 6174) = 2 \times 3^2 = 18$.

> [!warning]
> Cette méthode exige de décomposer les deux nombres. Pour de très grands entiers, c'est précisément ce qu'on ne sait pas faire en pratique. D'où Euclide.

## 4. Algorithme d'Euclide

> [!note]
> **Propriété clé.** Si $a = bq + r$ est la division euclidienne de a par b, alors $\mathrm{PGCD}(a, b) = \mathrm{PGCD}(b, r)$.

**Pourquoi.** Tout diviseur commun d de a et b divise la combinaison $r = a - bq$, donc d divise b et r. Réciproquement, tout diviseur commun de b et r divise $a = bq + r$. Les deux couples ont exactement les mêmes diviseurs communs, donc le même plus grand.

En appliquant la propriété en boucle, les nombres **diminuent strictement** à chaque étape : on finit forcément sur un reste nul.

| Étape | Division | Couple suivant |
| --- | --- | --- |
| 1 | $6174 = 540 \times 11 + 234$ | $\mathrm{PGCD}(540, 234)$ |
| 2 | $540 = 234 \times 2 + 72$ | $\mathrm{PGCD}(234, 72)$ |
| 3 | $234 = 72 \times 3 + 18$ | $\mathrm{PGCD}(72, 18)$ |
| 4 | $72 = 18 \times 4 + 0$ | reste nul : stop |

Le dernier reste non nul est 18 : $\mathrm{PGCD}(6174, 540) = 18$, comme par décomposition, mais sans factoriser.

```mermaid
flowchart TD
    A["Couple (a, b), a ≥ b"] --> B{"b = 0 ?"}
    B -->|"Oui"| C["PGCD = a"]
    B -->|"Non"| D["r = reste de a divisé par b"]
    D --> E["Nouveau couple (b, r)"]
    E --> B
```

### En Python

```python
def euclide(a, b):
    while b != 0:
        a, b = b, a % b
    return a

euclide(6174, 540)  # 18
euclide(9900, 594)  # 198
```

Trois lignes, et ça marche pour des entiers de centaines de chiffres. Python fournit aussi `math.gcd`, qui fait exactement cela.

### Complexité : le fossé

En comptant en fonction du nombre de bits b des entiers : Euclide coûte au plus de l'ordre de $O(b^3)$, donc **polynomial**, considéré comme efficace. Les meilleurs algorithmes de décomposition connus (famille GNFS) sont **supra-polynomiaux** : ils croissent plus vite que tout polynôme, sans être tout à fait exponentiels. En pratique, décomposer un entier de quelques centaines de bits est hors de portée, alors qu'Euclide y répond instantanément. Toute la cryptographie RSA repose sur ce fossé.

## 5. Exercices corrigés

### 5.1 Décompositions

**a.** $972 = 2^2 \times 3^5$ ; $1500 = 2^2 \times 3 \times 5^3$.

**b.** $6! = 720 = 2^4 \times 3^2 \times 5$, donc $(6!)^2 = 2^8 \times 3^4 \times 5^2$ : élever au carré double chaque valuation. De même $9! = 2^7 \times 3^4 \times 5 \times 7$, donc $(9!)^3 = 2^{21} \times 3^{12} \times 5^3 \times 7^3$.

**c.** Nombre de diviseurs positifs de 360 $= 2^3 \times 3^2 \times 5$ : $(3+1)(2+1)(1+1) = 24$.

### 5.2 Vrai ou faux et QCM : premiers, PGCD, Euclide

> [!tip]
> **À toi de jouer** : 9 questions vrai/faux et QCM (1 premier ou non, valuations, nombre de diviseurs, étapes d'Euclide, complexité), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=hVbbbuM2EP2VgSDANlYJLNlObC-CokiKokC73Qv6VCcBLdEbtrqFIo0sggB97HP7E00f9if8J_sle4a62I4T7ItMi-TMmXPOjH3vrb15GHjGm3vvw-PhCX356196U2RLLSsqtcyU1FVAb388vyBp6AcbpyqRNKe1FooKSyth73jn3fkvXuApxLnYPMZFVhaVMqrISeY4Extp9W7AtUit4P2d4CL9WGhlbjJJSa_JdIygiTf__d6FLkN8_RMLs8LiFouQZGXI5pQ7zG0Gvia8-UqklQw86Q7mPUG3toezlbQpJWqtsNABpVYdZZv_M3lMv-VtBMYtSN4x9EzmhhKJQueEhGbnBvJowKvJ8y4fggZo9BSoP51GdEYRLRZGZSB3dLVdn15FfkBJkcfkr69HfZwd8GGfk-HNpH0z9JvKjLZNYT-LLZl8tuznA9wDK2lP3kEG4cBTSYnIK0oFJfsCvaYJuPlEoiyFFpvPhkoBVVo0de6zOvOztY6aWrO4qfUcWijwF0ZDYPajq9G26m418UkcmSMFJaB3I0ZF_RrXqhrQdwhXcMKQ2QxP8IjGeEy9S8cBfMsE_JpTfFMo3HpScXwjbm1nCWjn90evwkE_bB8AF568XBfn2tPwgyJf4NLyll6RBv60AGJ_sciEudHZPRv5oS-CJUd-8nYZ6MGheOc9J5QAyKLUavNoNo8Up3gAf9p7riNQhyksCmwoI2iZwdTYgV8NLZsd0gAh6Mvf_wBvwDsauiskAins6BfrnjzV8x1YXAvk5FL6p9EwoPF0Rx-nihNpPMVjhmCuzqgucjxtIeEqxUKTz4szBOncEMIOc0plMwxAivMfTny719gYezo5mNE4BEzXNSFC4ytzMI6oKmCPdhKhzQ3GBnr7QBt3A0C6gWAob53KLcKxXncTEXCx6_MlFLZt7QmsMgrR3aVVFaHdElnFMk_oD1thGglLmLRGUvhieacH5RWsukhjmwIWpHecAYPRm_8q-qhFnrjC6lF72PHPjeS61NRWpEXJBXHrPO_Aw-Ha2Lin8jVCsUVbWlzUIv2E8axEypmhcTOrsb1U5nmEuFbZUouj7WWM5zpPzOAUeAOL7z98j_hVpZbYf4lBNuWeoS94ErYQS6bTWWY2G8Lak9l4EGAaOjJ9fgdF8XLr1RPWdHYCUUFSioLq6tG9opTArdaYQHLbHz7fPuMr2xgIEc6mPo60KXa3I7bN0O3ya1h4tu2VqN6re2zYDUEIWaYC5ABQXNgSHzsVwbGa-lgFnGhQN1s3QxK5xsCuh0oCXiVEwQRxztzd48Mv0jx7atSfIPid4hgwqfOW8-Y3f6vfamnX-yOvwugtr9HRi0VSsGfK69wnZtxhw0TET9veXxb_DWjDlY62xSLmq913RGARMMYt_su4PxFNV3Qtn6jVavMIo7nfky4JkKjDn43Lh68)

### 5.3 Problèmes de PGCD

**a. Il n'existe pas d'entiers m, n avec $m + n = 101$ et $\mathrm{PGCD}(m, n) = 3$.** En effet, 3 diviserait m et n, donc leur somme 101. Or 101 n'est pas divisible par 3 (somme des chiffres 2). Impossible.

**b. Entiers positifs a < b avec $\mathrm{PGCD}(a, b) = 4$ et $ab = 192$.** Écrivons $a = 4a'$, $b = 4b'$ avec a' et b' premiers entre eux. Alors $16 a'b' = 192$, donc $a'b' = 12$ avec $\mathrm{PGCD}(a', b') = 1$ et $a' < b'$ : les couples sont $(1, 12)$ et $(3, 4)$. D'où $(a, b) = (4, 48)$ et $(12, 16)$.

**c. Entiers positifs a < b avec $\mathrm{PGCD}(a, b) = 9$ et $a + b = 72$.** Avec $a = 9a'$, $b = 9b'$ premiers entre eux : $a' + b' = 8$, $a' < b'$, $\mathrm{PGCD}(a', b') = 1$ donne $(1, 7)$ et $(3, 5)$. D'où $(a, b) = (9, 63)$ et $(27, 45)$.
