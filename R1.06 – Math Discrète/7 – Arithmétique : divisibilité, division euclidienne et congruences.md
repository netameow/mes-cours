> [!note]
> **Version simple – l'essentiel en 3 minutes**
> L'arithmétique, c'est l'étude des **nombres entiers** : qui divise qui, ce qui reste quand on partage, et quand deux nombres se comportent pareil « à un multiple près ».
>
> - **Divisibilité** : $a \mid b$ (« a divise b ») veut dire que b tombe **juste** dans a : il existe un entier k avec $b = ka$. Exemple : $4 \mid 28$ car $28 = 7 \times 4$.
> - **Division euclidienne** : partager a en paquets de taille b, c'est écrire $a = bq + r$ avec un **reste r toujours entre 0 et b − 1**. Le reste n'est **jamais négatif**, même si a l'est.
> - **Congruence** : $a \equiv b\ [n]$ veut dire que a et b ont **le même reste** dans la division par n. C'est l'horloge : sur un cadran de 12 heures, 15 h et 3 h pointent au même endroit, $15 \equiv 3\ [12]$.
> - **Règle d'or du calcul modulo n** : on peut remplacer chaque nombre par son reste **à n'importe quel moment** du calcul, le résultat final ne change pas (à congruence près).
>
> **Test rapide** : 47 divisé par 9 donne $47 = 9 \times 5 + 2$, donc $47 \equiv 2\ [9]$, et aussi $47 \equiv 29\ [9]$ car $47 - 29 = 18 = 2 \times 9$. Si tu sais refaire ces deux lignes, tu as l'essentiel de la note.

> [!warning]
> **Pièges à éviter**
> - Le reste d'une division euclidienne est **positif ou nul**, toujours : $-17 = 5 \times (-4) + 3$, et pas $5 \times (-3) - 2$.
> - $a \mid b$ se lit « a divise b », mais c'est **b le multiple** et **a le diviseur** : dans $4 \mid 28$, le grand nombre est à droite.
> - En Python, `%` avec un diviseur **négatif** donne un reste négatif : ce n'est plus la division euclidienne.
> - $a \equiv b\ [n]$ ne veut pas dire $a = b$ : seulement que leur **différence** est un multiple de n.

---

## 1. Pourquoi de l'arithmétique en informatique ?

Pendant longtemps, la théorie des nombres a eu la réputation d'être la branche la plus « inutile » des mathématiques : belle, mais sans application. Le petit théorème de Fermat en est l'exemple type. Énoncé par Fermat en 1640 dans une lettre, il dit :

> [!note]
> **Petit théorème de Fermat.** Si p est un nombre premier et si a est un entier non divisible par p, alors $a^{p-1} - 1$ est un multiple de p, c'est-à-dire $a^{p-1} \equiv 1\ [p]$.

| p | a | $a^{p-1} - 1$ | Multiple de p |
| --- | --- | --- | --- |
| 3 | 5 | $5^2 - 1 = 24$ | $3 \times 8$ |
| 5 | 4 | $4^4 - 1 = 255$ | $5 \times 51$ |
| 7 | 4 | $4^6 - 1 = 4\,095$ | $7 \times 585$ |
| 11 | 5 | $5^{10} - 1 = 9\,765\,624$ | $11 \times 887\,784$ |

Tout a changé en 1977 avec le chiffrement **RSA** : les nombres premiers sont devenus un pilier de la sécurité des échanges. L'idée de la cryptographie asymétrique repose sur une **asymétrie de calcul** :

- multiplier deux grands nombres premiers : facile ;
- retrouver les deux facteurs à partir du seul produit : très difficile quand ils sont grands.

C'est cette asymétrie qui protège la clé privée. Et le théorème de Fermat, généralisé par Euler, est ce qui garantit que le déchiffrement RSA retrouve bien le message d'origine. Il sert aussi à **tester si un grand entier est premier** : si pour un entier a premier avec n, $a^{n-1} - 1$ n'est **pas** un multiple de n, alors n n'est pas premier ; si c'est un multiple pour plusieurs valeurs de a, n est probablement premier. Tester toutes les divisions serait impossible pour un entier de plusieurs centaines de bits. Aujourd'hui, on utilise plutôt le test de Miller-Rabin, de la même famille.

Plus largement, l'arithmétique modulaire (les « modulos ») sert partout en informatique : calculs sur des entiers codés avec un nombre fini de bits, fonctions de hachage, etc.

**Programme de cette partie du cours** : division euclidienne, divisibilité et congruences (cette note) ; nombres premiers, PGCD et algorithme d'Euclide ; théorème de Bézout et Euclide étendu ; ensemble $\mathbb{Z}/n\mathbb{Z}$ et inversibilité.

## 2. Divisibilité dans $\mathbb{Z}$

> [!note]
> **Définition.** Soient a et b deux entiers relatifs. On dit que **a divise b**, noté $a \mid b$, s'il existe un entier relatif k tel que $b = ka$. On dit aussi que b est un **multiple** de a, et que a est un **diviseur** de b.

**Exemples**

- $3 \mid 12$ car $12 = 4 \times 3$ ;
- $-5 \mid 35$ car $35 = (-7) \times (-5)$ : les signes ne gênent pas, k peut être négatif ;
- $a \mid 0$ pour tout a, car $0 = 0 \times a$ ;
- $1 \mid b$ pour tout b, car $b = b \times 1$.

**Propriétés**

- **Transitivité** : si $a \mid b$ et $b \mid c$, alors $a \mid c$. Exemple : $3 \mid 12$ et $12 \mid 60$, donc $3 \mid 60$.
- **Combinaisons linéaires** : si $a \mid b$ et $a \mid c$, alors a divise toute combinaison $ub + vc$ avec u, v entiers. Exemple : $5 \mid 10$ et $5 \mid 15$, donc $5 \mid (2 \times 10 - 3 \times 15) = -25$.

La deuxième propriété est l'outil de base pour prouver qu'une expression est divisible par quelque chose : on la réécrit comme combinaison de morceaux déjà divisibles.

> [!note]
> **Définition.** Deux entiers a et b sont **premiers entre eux** si leurs seuls diviseurs communs sont 1 et −1. Exemple : 8 et 15 le sont ; 8 et 12 ne le sont pas, car 4 les divise tous les deux.

Une fraction est **irréductible** quand son numérateur et son dénominateur sont premiers entre eux : on ne peut plus simplifier.

## 3. Division euclidienne

> [!note]
> **Théorème.** Soient a un entier relatif et b un entier naturel non nul. Il existe un **unique** couple d'entiers (q, r) tel que $a = bq + r$ avec $0 \le r < b$. On appelle a le **dividende**, b le **diviseur**, q le **quotient** et r le **reste**.

| Écriture | Dividende | Diviseur | Quotient | Reste |
| --- | --- | --- | --- | --- |
| $47 = 9 \times 5 + 2$ | 47 | 9 | 5 | 2 |
| $-17 = 5 \times (-4) + 3$ | −17 | 5 | −4 | 3 |
| $40 = 7 \times 5 + 5$ | 40 | 7 | 5 | 5 |

Le cas négatif est le point délicat : pour −17 divisé par 5, on descend le quotient jusqu'à −4 pour que le reste redevienne positif. Écrire $-17 = 5 \times (-3) - 2$ est une égalité vraie, mais ce n'est **pas** la division euclidienne, car le reste −2 est négatif.

**Lien avec la divisibilité** : $b \mid a$ si et seulement si le reste de la division euclidienne de a par b vaut **0**. La division euclidienne est donc le test mécanique de la divisibilité.

### En Python

Les opérateurs `//` et `%` donnent le quotient et le reste :

```python
47 // 9   # 5
47 % 9    # 2
-25 % 6   # 5   (reste positif : c'est bien la division euclidienne)
25 % -6   # -5  (diviseur négatif : reste négatif, ce n'est plus euclidien)
```

Avec un diviseur positif, Python suit la division euclidienne, y compris pour un dividende négatif. Avec un diviseur négatif, le reste prend le signe du diviseur : attention si tu compares avec le cours, où le diviseur est toujours dans $\mathbb{N}^*$.

## 4. Congruences

> [!note]
> **Définition.** Soit n un entier naturel non nul. Deux entiers a et b sont **congrus modulo n**, noté $a \equiv b\ [n]$, si n divise leur différence : $n \mid (a - b)$.

**Écritures équivalentes**, toutes disent la même chose :

$$a \equiv b\ [n] \iff a - b \text{ est divisible par } n \iff a - b = kn,\ k \in \mathbb{Z} \iff a = b + kn,\ k \in \mathbb{Z}$$

Et le critère le plus pratique au quotidien : **a et b sont congrus modulo n si et seulement s'ils ont le même reste dans la division euclidienne par n**. En particulier, tout entier est congru à son reste : $47 \equiv 2\ [9]$.

```mermaid
flowchart TD
    Q["a ≡ b [n] ?"] --> D["Calculer a − b"]
    D --> T{"n divise a − b ?"}
    T -->|"Oui"| V["Congrus : même reste modulo n"]
    T -->|"Non"| F["Pas congrus"]
    Q --> R["Ou : réduire a et b modulo n<br>(remplacer chacun par son reste)"]
    R --> C{"Même reste ?"}
    C -->|"Oui"| V
    C -->|"Non"| F
```

### Calculer modulo n

La congruence est compatible avec les opérations : si $a \equiv a'\ [n]$ et $b \equiv b'\ [n]$, alors $a + b \equiv a' + b'\ [n]$, $a - b \equiv a' - b'\ [n]$, $ab \equiv a'b'\ [n]$, et donc aussi $a^k \equiv a'^k\ [n]$ pour tout exposant k. Concrètement : **on réduit quand on veut**, avant, pendant ou après le calcul.

| Calcul | Réduction | Résultat |
| --- | --- | --- |
| $17 + 12$ modulo 5 | $29 = 5 \times 5 + 4$ | $\equiv 4\ [5]$ |
| $8 \times 9$ modulo 7 | $8 \equiv 1$ et $9 \equiv 2$, donc $1 \times 2$ | $\equiv 2\ [7]$ |
| $6^2$ modulo 10 | $36 = 3 \times 10 + 6$ | $\equiv 6\ [10]$ |
| $3 - 8$ modulo 4 | $-5 = 4 \times (-2) + 3$ | $\equiv 3\ [4]$ |

> [!tip]
> **Le réflexe horloge.** Pour les jours de la semaine, on travaille modulo 7 ; pour les heures, modulo 12 ou 24 ; pour les derniers chiffres d'un nombre, modulo 10, 100, 1000… À chaque fois, seul le reste compte, le nombre de tours complets est jeté.

### Deux applications classiques

**Critère de divisibilité par 9.** Comme $10 \equiv 1\ [9]$, on a $10^k \equiv 1\ [9]$ pour tout k. Un nombre écrit en base 10, $N = a_k \dots a_1 a_0$, vérifie donc $N \equiv a_k + \dots + a_1 + a_0\ [9]$ : **N est divisible par 9 si et seulement si la somme de ses chiffres l'est**. Exemple : $4\,731$ a pour somme de chiffres $4 + 7 + 3 + 1 = 15 \equiv 6\ [9]$, donc le reste de 4 731 dans la division par 9 est 6 (et en effet $4\,731 = 9 \times 525 + 6$).

**Grandes puissances avec Fermat.** Pour calculer $2^{100}$ modulo 7 sans y passer la journée : 7 est premier et ne divise pas 2, donc $2^6 \equiv 1\ [7]$ d'après Fermat. Comme $100 = 16 \times 6 + 4$, on obtient $2^{100} = (2^6)^{16} \times 2^4 \equiv 1^{16} \times 16 \equiv 2\ [7]$. Le théorème d'Euler généralise ce principe aux modules non premiers ; il sera vu en cryptographie en S3.

## 5. Exercices corrigés

### 5.1 Divisibilité

**a. Tous les diviseurs de 28 dans $\mathbb{Z}$** : $\pm 1, \pm 2, \pm 4, \pm 7, \pm 14, \pm 28$. Ne pas oublier les négatifs : si d divise 28, −d aussi.

**b. Montrer que $n^2 + n$ est divisible par 2.** On factorise : $n^2 + n = n(n+1)$. Parmi deux entiers consécutifs, l'un est pair, donc le produit est pair.

**c. Les fractions $\frac{21}{35}$ et $\frac{17}{25}$ sont-elles irréductibles ?** $21 = 3 \times 7$ et $35 = 5 \times 7$ ont 7 en diviseur commun : $\frac{21}{35} = \frac{3}{5}$, pas irréductible. 17 est premier et ne divise pas 25 : $\frac{17}{25}$ est irréductible.

### 5.2 Vrai ou faux : division euclidienne et congruences

> [!tip]
> **À toi de jouer** : 9 affirmations vrai/faux (division euclidienne vraie ou à corriger, congruences), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=jZRNjptAEIWvUkIsxgpYND_-U7KIlE2kWUSRshp7wUAz04oNNjRWpNFIWWadXCBbn8M3mZPkVXtM8GALb1AL8ep9VfWaJ2trzYRjaWtmfRVDb0QvP__Qx1Lpx9V-p9WmljSjbRkrKmrK4vqH5VgKH39SW1WpIidZJ0uVKpnnkqSmpMgfylrmiayG9KWoS0oeY64SZ5kqV7GGxqFUVVQpksslRJU2BvLVoarkECapNbt7smJrlsXLSjqWhOmtpBKfSxKC0v1uHeNbQomUYSS8JkO6jV-rmZcdQpjZ0ZQ-0ITmc61WsqIxvaPAZk9uDDKB43ccdYbDBoe3ihEUQtim2jI-75RKgmodMxTKlGjnMGFr8eyYxjTm9LYv2u53pcqAf48yZHvwRIOC3tO0jeh3EMcBEKcN4oQRewkhYsLpBcJzo3_59ds3ZfP97gHrzBxKJG1qbBMvVa5lmSo9pM9LXqaGS5XIPC3NojZ1oWGukSnbFSGIw4b4xg0HgPbbbQadNruqYEAuVH2tghtS7ja8fh_RhX1E2Me4DRp2QEMPnOOGM0JrUS8kREw47iW0owBdRzyKCR6j_3u3nYNBloGc76HxPBjeA71JJJPzbT2T9gDlJFa6pWg-p7vJwu7lCQV4blwxYCT_pPWRPaRvOSa6Lve7CtuPEYBjegydLhCU_V8ERmlay3KlqjZhN-xwOxK6ghFHlxBbEbaF53FU-J7wmHLM_3QuQuD_cdw91sGCw3uDKfDjKvKETKGjv7EXYtGkgYm7uW1L_KOkd6ruGMCCb7brc57MHWkidc2qozZWN6UwaBoJGCu6gsr3fObiQeJoQuhFLay2ZdSxNOqTUZzxXDz_Aw)

**Restes en cascade.** Si n a pour reste 3 dans la division par 5, alors $n \equiv 3\ [5]$, donc $n + 4 \equiv 7 \equiv 2\ [5]$, $2n \equiv 6 \equiv 1\ [5]$ et $n^2 \equiv 9 \equiv 4\ [5]$ : les restes cherchés sont 2, 1 et 4.

**Jours de la semaine.** Nous sommes mercredi. Dans 100 jours : $100 = 14 \times 7 + 2$, on avance de 2 jours, ce sera **vendredi**. Dans 1 000 jours : $1000 = 142 \times 7 + 6$, on avance de 6 jours, ce sera **mardi**.

Test d'entraînement (divisibilité, division euclidienne, congruence) : [elearn.univ-pau.fr](https://elearn.univ-pau.fr/mod/quiz/view.php?id=719922)
