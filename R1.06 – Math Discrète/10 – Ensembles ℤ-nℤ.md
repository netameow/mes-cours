> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Travailler modulo n, c'est **ranger tous les entiers dans n boîtes** selon leur reste dans la division par n. L'ensemble de ces boîtes s'appelle $\mathbb{Z}/n\mathbb{Z}$. La boîte des entiers de reste r se note $\bar{r}$. Deux entiers dans la même boîte sont congrus modulo n, et on peut additionner et multiplier les boîtes entre elles.
>
> - **Partition** : $\mathbb{Z}/3\mathbb{Z} = \{\bar{0}, \bar{1}, \bar{2}\}$, avec $\bar{0} = \{\dots, -6, -3, 0, 3, 6, \dots\}$, $\bar{1} = \{\dots, -5, -2, 1, 4, 7, \dots\}$, $\bar{2} = \{\dots, -4, -1, 2, 5, 8, \dots\}$. Chaque entier est dans **exactement une** boîte.
> - **Opérations** : on calcule avec les représentants puis on réduit : $\bar{1} + \bar{2} = \bar{0}$ car $1 + 2 \equiv 0\ [3]$, et $\bar{2} \times \bar{2} = \bar{1}$ car $4 \equiv 1\ [3]$.
> - **Inversibles** : $\bar{p}$ a un inverse dans $\mathbb{Z}/n\mathbb{Z}$ si et seulement si $\mathrm{PGCD}(p, n) = 1$. Tous les éléments non nuls sont inversibles **uniquement quand n est premier**.
> - **Indicatrice d'Euler** $\varphi(n)$ : le nombre d'éléments inversibles de $\mathbb{Z}/n\mathbb{Z}$. Exemple : $\varphi(48) = 16$.
>
> **Test rapide** : dans $\mathbb{Z}/41\mathbb{Z}$, l'inverse de $\bar{6}$ est $\bar{7}$, car $6 \times 7 = 42 \equiv 1\ [41]$. Pas besoin d'Euclide quand on repère le produit.

> [!warning]
> **Pièges à éviter**
> - $\bar{a}$ est un **ensemble** d'entiers, pas un entier : $\bar{1} = \bar{4}$ dans $\mathbb{Z}/3\mathbb{Z}$, car 1 et 4 sont congrus modulo 3.
> - $\bar{0}$ n'est jamais inversible (pour $n \ge 2$) : $0 \times x = 0 \ne 1$.
> - Dans $\mathbb{Z}/n\mathbb{Z}$ avec n composé, certains éléments non nuls n'ont pas d'inverse, et un produit de deux éléments non nuls peut donner $\bar{0}$ : dans $\mathbb{Z}/6\mathbb{Z}$, $\bar{2} \times \bar{3} = \bar{0}$.
> - Compter les inversibles, ce n'est pas n − 1 en général : c'est $\varphi(n)$, qui vaut n − 1 seulement si n est premier.

---

## 1. Une partition de $\mathbb{Z}$

Tout entier relatif a un reste dans la division par n, entre 0 et n − 1. La congruence modulo n découpe donc $\mathbb{Z}$ en **n classes** :

> [!note]
> **Définition.** Pour $r \in \{0, \dots, n-1\}$, la **classe de r modulo n** est $\bar{r} = \{\, x \in \mathbb{Z} \mid x \equiv r\ [n] \,\} = \{\, r + kn \mid k \in \mathbb{Z} \,\}$. L'ensemble des classes est $\mathbb{Z}/n\mathbb{Z} = \{\bar{0}, \bar{1}, \dots, \overline{n-1}\}$.

Ces classes forment une **partition** de $\mathbb{Z}$ : elles sont deux à deux disjointes et leur réunion est $\mathbb{Z}$ tout entier. On les appelle aussi **classes d'équivalence** pour la congruence — la notion générale de relation d'équivalence reviendra dans la ressource Graphes du semestre 2.

Exemple modulo 3 : $\bar{0} = \{3k \mid k \in \mathbb{Z}\}$, $\bar{1} = \{3k + 1 \mid k \in \mathbb{Z}\}$, $\bar{2} = \{3k + 2 \mid k \in \mathbb{Z}\}$. L'entier −8 est dans $\bar{1}$ car $-8 = 3 \times (-3) + 1$.

```mermaid
flowchart LR
    Z["Tous les entiers ℤ"] -->|"reste 0"| C0["0̅ = {…, −3, 0, 3, 6, …}"]
    Z -->|"reste 1"| C1["1̅ = {…, −2, 1, 4, 7, …}"]
    Z -->|"reste 2"| C2["2̅ = {…, −1, 2, 5, 8, …}"]
```

Deux représentants donnent la même classe si et seulement s'ils sont congrus : $\bar{a} = \bar{b} \iff a \equiv b\ [n]$. Ainsi $\bar{7} = \bar{1}$ dans $\mathbb{Z}/3\mathbb{Z}$.

## 2. Opérations dans $\mathbb{Z}/n\mathbb{Z}$

Peut-on additionner des classes ? Prenons $a \in \bar{1}$ et $b \in \bar{2}$ dans $\mathbb{Z}/3\mathbb{Z}$ : $a = 1 + 3k$, $b = 2 + 3k'$, donc $a + b = 3 + 3(k + k') \in \bar{0}$, quels que soient les représentants choisis. Le résultat ne dépend que des classes : l'addition est bien définie par $\bar{a} + \bar{b} = \overline{a + b}$, et de même $\bar{a} \times \bar{b} = \overline{ab}$. C'est exactement la compatibilité des congruences avec + et ×, reformulée.

Par abus commode, on note souvent les éléments $0, 1, \dots, n-1$ sans la barre, en gardant en tête que les calculs se font modulo n.

**Tables dans $\mathbb{Z}/3\mathbb{Z}$**

| + | 0 | 1 | 2 |
| --- | --- | --- | --- |
| **0** | 0 | 1 | 2 |
| **1** | 1 | 2 | 0 |
| **2** | 2 | 0 | 1 |

| × | 0 | 1 | 2 |
| --- | --- | --- | --- |
| **0** | 0 | 0 | 0 |
| **1** | 0 | 1 | 2 |
| **2** | 0 | 2 | 1 |

La table de multiplication montre que 2 est son propre inverse modulo 3, puisque $2 \times 2 = 1$.

## 3. Éléments inversibles

> [!note]
> **Définition.** Un élément $\bar{p}$ de $\mathbb{Z}/n\mathbb{Z}$ est **inversible** s'il existe $\bar{q}$ tel que $\bar{p} \times \bar{q} = \bar{1}$, c'est-à-dire $pq \equiv 1\ [n]$. On note alors $\bar{q} = \bar{p}^{-1}$.

C'est la notion d'inverse modulaire de la note précédente, dite dans le langage des classes. Les propositions suivantes sont **équivalentes** :

- $\bar{p}$ est inversible dans $\mathbb{Z}/n\mathbb{Z}$ ;
- p et n sont premiers entre eux ;
- $\mathrm{PGCD}(n, p) = 1$ ;
- il existe u, v entiers relatifs tels que $nu + pv = 1$ (Bézout), et alors $\bar{p}^{-1} = \bar{v}$.

Le calcul de l'inverse se fait donc par Euclide étendu, comme dans la note 9.

**Exemple dans $\mathbb{Z}/48\mathbb{Z}$.** L'inverse de $\bar{13}$ : Euclide étendu donne $-11 \times 13 + 3 \times 48 = 1$, donc $\bar{13}^{-1} = \overline{-11} = \bar{37}$. Vérification : $13 \times 37 = 481 = 10 \times 48 + 1$.

**Exemple dans $\mathbb{Z}/63\mathbb{Z}$.** L'inverse de $\bar{23}$ : $11 \times 23 - 4 \times 63 = 253 - 252 = 1$, donc $\bar{23}^{-1} = \bar{11}$.

> [!tip]
> **Résoudre un système dans $\mathbb{Z}/n\mathbb{Z}$** se fait comme dans $\mathbb{R}$ : on élimine une inconnue par soustraction, puis on multiplie par l'inverse du coefficient — à condition qu'il soit inversible. Exemple : $\begin{cases} 15x + y \equiv 14\ [48] \\ 2x + y \equiv 12\ [48] \end{cases}$ donne par soustraction $13x \equiv 2\ [48]$, donc $x \equiv 37 \times 2 = 74 \equiv 26\ [48]$, puis $y \equiv 12 - 52 \equiv 8\ [48]$.

## 4. Indicatrice d'Euler

> [!note]
> **Définition.** L'**indicatrice d'Euler** $\varphi(n)$ est le nombre d'éléments inversibles de $\mathbb{Z}/n\mathbb{Z}$, c'est-à-dire le nombre d'entiers entre 0 et n − 1 premiers avec n.

| n | Éléments inversibles | $\varphi(n)$ |
| --- | --- | --- |
| 15 | 1, 2, 4, 7, 8, 11, 13, 14 | 8 |
| 26 | 1, 3, 5, 7, 9, 11, 15, 17, 19, 21, 23, 25 | 12 |
| 32 | les 16 impairs | 16 |
| 48 | 1, 5, 7, 11, 13, 17, 19, 23, 25, 29, 31, 35, 37, 41, 43, 47 | 16 |
| 63 | (36 éléments) | 36 |

**Cas particuliers à connaître** :

- si p est premier : $\varphi(p) = p - 1$, tous les éléments sauf 0 sont inversibles ;
- si p est premier et k ≥ 1 : $\varphi(p^k) = p^k - p^{k-1}$, les non-inversibles sont les multiples de p (par exemple $\varphi(32) = 32 - 16 = 16$) ;
- si p et q sont deux premiers distincts : $\varphi(pq) = (p - 1)(q - 1)$ (par exemple $\varphi(15) = 2 \times 4 = 8$).

Le dernier cas est celui de RSA : le module est un produit $n = pq$ de deux grands premiers, et $\varphi(n) = (p-1)(q-1)$ est la quantité secrète qui permet de calculer la clé de déchiffrement. Connaître $\varphi(n)$ sans connaître p et q est aussi difficile que décomposer n. Les propriétés complètes de $\varphi$ seront vues en cryptographie au semestre 3.

## 5. Exercices corrigés

### 5.1 Classes et opérations

**a.** Dans $\mathbb{Z}/5\mathbb{Z}$ : $\bar{3} + \bar{4} = \bar{2}$ car $7 \equiv 2\ [5]$ ; $\bar{3} \times \bar{4} = \bar{2}$ car $12 \equiv 2\ [5]$ ; l'inverse de $\bar{3}$ est $\bar{2}$ car $3 \times 2 = 6 \equiv 1\ [5]$.

**b.** Dans $\mathbb{Z}/6\mathbb{Z}$, $\bar{2} \times \bar{3} = \bar{0}$ alors que ni $\bar{2}$ ni $\bar{3}$ n'est nul : 2 et 3 sont des **diviseurs de zéro**, et aucun des deux n'est inversible ($\mathrm{PGCD}(2, 6) = 2$, $\mathrm{PGCD}(3, 6) = 3$). Dans $\mathbb{Z}/p\mathbb{Z}$ avec p premier, c'est impossible.

### 5.2 Vrai ou faux et QCM : classes et inversibles

> [!tip]
> **À toi de jouer** : 9 questions vrai/faux et QCM (opérations dans $\mathbb{Z}/3\mathbb{Z}$, classe de −8, nombre d'inversibles de $\mathbb{Z}/48\mathbb{Z}$ et $\mathbb{Z}/15\mathbb{Z}$), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=nVXNbtpAEH6VkYVEopqENeanSFUPpOolldqmpwQOi1mSVe212bVRWoSUY8_tC_TKc_AmeZLMGGO8IRApB9CuvTsz38-MF87c6TPXSZ2-852dNTvw-PAPPikjonEoDFyfq2vow1xzCXEGU57dg0jh2-CL4zoSLw1CbgwejOJJFsagXIiT9UrzVMbK0NH1KlyvIqFSA1LNhTaSAp_h9YnTv1nkQX4z3P7ERTrFxQwXFxxv14bDiKd34_HienneqmxqLr0bc71gS3gHm6W3hA_FsrmsUQLu9FOdCdcRGLHG8KSHR1p4SMwyOYfmcAg3rVF-VmMxGwac0dItyvLeWhbWMhymMkJi9opjLxXnleepRL8skRUlogYeCJOCiRUkOk60KOgUW-pbB2G0ChhRUMBYP8AsE2EoIMjlg4k4ggp4knCdStQQHv_87cFHDBNTogIt0o1PSkUqGw83oxwreiwH2ugVEmzQnjRap6gLI4BYjkaIIsfJDqLxn4vyI84MXjZVqymkSWWh2UOmLGTIZlq1pZvzQn_4SqagCqWmPDSFVFciCwUlASNB5bWiGJEU-gz27dGx7eGBqnNIONZV38oXcA1fPw8uTjwXOqfIjncQevu5kIM4GqMudk6_Z6vXSBsyxIQvd-JOTY-YZR3887u08mzpBsQJwqY7GAQB5-w2Yf0f_O6WBAN8LgLweygoZv2FR4ED67gQ1IkrrHTOdXInT_ze6eHOoyoskS9LvjBnByZ7TPvYKhXUlKu732ed0nld6jNqu0qj-ezIMCBOXieftd9GPiPye0R7kwSwqb-sUG7zzNr0AodBk2Yt85F1hjZzwXeh60LPBYZ71sIfPsk9TQ24U4G1j6hA9VgqXElIqpbPB94OfGJjB3HPg3TTLAmNDmBHPgeWUC_1tOHZFHHmJrRZSFyYxCqwmO1XQCbUVgk0cM4cxPr-9VlvzY5y1vPdaB_TSJGkhKlOiRovbTYmm6mNyyzAl3w7i8uwGxOHdVF8jdH5OxsEsbrVyBE2Hy8_vgh6IvALvYmEjBFV69Utz3t2J8Ys42qC9GYYSItEr1cGH_OcZLpSBN_jarR8Ag)

### 5.3 Système dans $\mathbb{Z}/63\mathbb{Z}$

Résoudre $\begin{cases} 25x + y \equiv 12\ [63] \\ 2x + y \equiv 10\ [63] \end{cases}$. Par soustraction : $23x \equiv 2\ [63]$. L'inverse de 23 modulo 63 est 11 (vu plus haut), donc $x \equiv 22\ [63]$. Puis $y \equiv 10 - 2 \times 22 = -34 \equiv 29\ [63]$. Solution : $x \equiv 22$, $y \equiv 29$ modulo 63.

### 5.4 Compter les inversibles

**a.** $\varphi(32) = 16$ : les inversibles modulo $32 = 2^5$ sont exactement les impairs.

**b.** $\varphi(63) = 36$ : $63 = 3^2 \times 7$, les entiers de 0 à 62 premiers avec 63 sont ceux ni multiples de 3 ni multiples de 7 ; il y en a 36.
