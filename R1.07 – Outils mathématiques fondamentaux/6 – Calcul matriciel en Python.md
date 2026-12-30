> [!note]
> **Version simple – l'essentiel en 2 minutes**
> - Une matrice se code ici comme une **liste de listes** : chaque élément est une **ligne**. $A=\begin{pmatrix}2&-1&4\\0&3&5\end{pmatrix}$ devient `[[2, -1, 4], [0, 3, 5]]`.
> - Les indices commencent à **0** : `A[1][2]` est le coefficient de la 2ᵉ ligne, 3ᵉ colonne. `len(A)` = nombre de lignes, `len(A[0])` = nombre de colonnes.
> - Une **ligne** se lit directement (`A[i]`) ; une **colonne** se reconstruit en parcourant toutes les lignes : `[ligne[j] for ligne in A]`.
> - Scalaire, somme, transposée, produit (voir [[2 – Matrices]]) se programment avec des **compréhensions de listes** imbriquées.
> - Le produit matriciel, c'est une double boucle : le coefficient $(i,j)$ est le produit « ligne $i$ × colonne $j$ ».
> - **Copier n'est pas anodin** : `B = A` crée un alias, `A.copy()` ne copie que le premier niveau, `copy.deepcopy(A)` copie tout. Et `[[0] * p] * n` répète $n$ fois **la même** ligne.

> [!warning]
> **Pièges** : (1) indices à partir de 0, donc la « 2ᵉ colonne » est `j = 1` ; (2) `B = A` ne copie rien, modifier `B` modifie `A` ; (3) `[[0] * p] * n` partage la même ligne partout ; (4) avec NumPy, `*` multiplie terme à terme, le produit matriciel s'écrit `@`.

---

## 1. Deux façons de représenter une matrice

En pratique, le calcul matriciel en Python passe presque toujours par **NumPy** (*Numerical Python*) : son `ndarray` en dimension 2 est exactement une matrice, avec les opérations toutes faites (somme, scalaire, produits, transposée, inverse…).

Ici, on fait l'inverse : des **listes de listes**, et les opérations programmées à la main. Plus lent que NumPy, mais c'est le meilleur moyen de voir ce que chaque opération fait, coefficient par coefficient.

Le passage de l'une à l'autre est immédiat, avec `np.array()` :

```python
import numpy as np

A = [[2, -1, 4], [0, 3, 5]]   # liste de listes : 2 lignes de 3 nombres
tab = np.array(A)             # même matrice, en tableau NumPy
print(A)        # [[2, -1, 4], [0, 3, 5]]
print(tab)
# [[ 2 -1  4]
#  [ 0  3  5]]
print(A[1][2], tab[1, 2], tab.shape)   # 5 5 (2, 3)
```

| | Liste de listes | Tableau NumPy |
| --- | --- | --- |
| Création | `[[2, -1, 4], [0, 3, 5]]` | `np.array(A)` |
| Coefficient ligne $i$, colonne $j$ | `A[i][j]` | `tab[i, j]` |
| Taille | `len(A)`, `len(A[0])` | `tab.shape` |
| Produit terme à terme | à programmer | `tab1 * tab2` |
| Produit matriciel | à programmer (§5) | `tab1 @ tab2` |
| Transposée | à programmer (§3) | `tab.T` |

> [!tip]
> Chez NumPy, `*` est le produit **terme à terme** (Hadamard), `@` le **produit matriciel** de [[2 – Matrices]] : les confondre est l'erreur classique.

## 2. Lire une matrice : taille, ligne, coefficient, colonne

On garde $A=\begin{pmatrix}2&-1&4\\0&3&5\end{pmatrix}$, de taille $(2,3)$, codée `A = [[2, -1, 4], [0, 3, 5]]`.

```python
print(len(A), len(A[0]))   # 2 3   -> 2 lignes, 3 colonnes
print(A[0])                # [2, -1, 4]   première ligne, déjà une liste
print(A[1][0])             # 0   2ᵉ ligne, 1ʳᵉ colonne
```

La ligne est gratuite, puisque la matrice **est** une liste de lignes. La colonne, elle, n'existe nulle part : il faut aller chercher un élément dans chaque ligne, d'abord avec une boucle et `append` :

```python
col = []
for ligne in A:
    col.append(ligne[1])   # 2ᵉ élément de chaque ligne
print(col)                 # [-1, 3]
```

puis en **compréhension de liste**, plus courte :

```python
def extraire_colonne(M, j):
    return [ligne[j] for ligne in M]

print(extraire_colonne(A, 2))   # [4, 5]   3ᵉ colonne de A
```

Au passage, la syntaxe d'une fonction : `def nom(paramètres):`, corps **indenté** (4 espaces), `return` pour la valeur renvoyée. Pas d'accolades : l'indentation délimite le bloc, comme pour `for`.

> [!warning]
> On ne peut pas remplir une liste par indices avant qu'elle ait la bonne taille : `vide = []` puis `vide[2] = 9` lève `IndexError: list assignment index out of range`. Python ne « devine » pas les cases manquantes. Deux solutions : construire la liste par `append`/compréhension, ou la pré-remplir, par exemple `[None] * 4` donne `[None, None, None, None]` (`None` = « pas encore de valeur »), qu'on peut ensuite modifier par indice.

## 3. Scalaire, somme, transposée

Opérations terme à terme de [[2 – Matrices]] : $(\lambda M)_{ij}=\lambda m_{ij}$, $(M+N)_{ij}=m_{ij}+n_{ij}$ (même taille obligatoire), $M^T$ échange lignes et colonnes. En compréhension imbriquée (extérieur : les lignes ; intérieur : les coefficients), chacune tient en une ligne.

Avec $C=\begin{pmatrix}5&0&-2\\1&-4&3\end{pmatrix}$, de même taille que $A$ :

```python
C = [[5, 0, -2], [1, -4, 3]]

def multiplier_scalaire(M, k):
    return [[k * x for x in ligne] for ligne in M]

def additionner(M, N):
    return [[M[i][j] + N[i][j] for j in range(len(M[0]))]
            for i in range(len(M))]

def transposer(M):
    return [extraire_colonne(M, j) for j in range(len(M[0]))]

print(multiplier_scalaire(A, -2))   # [[-4, 2, -8], [0, -6, -10]]
print(additionner(A, C))            # [[7, -1, 2], [1, -1, 8]]
print(transposer(A))                # [[2, 0], [-1, 3], [4, 5]]
```

Vérification à la main : $-2A=\begin{pmatrix}-4&2&-8\\0&-6&-10\end{pmatrix}$, $A+C=\begin{pmatrix}7&-1&2\\1&-1&8\end{pmatrix}$ et $A^T=\begin{pmatrix}2&0\\-1&3\\4&5\end{pmatrix}$ (taille $(3,2)$ : les colonnes de $A$ sont devenues les lignes). ✅

La transposée réutilise `extraire_colonne` : chaque colonne de $M$ devient une ligne du résultat. Ces trois fonctions **créent** une nouvelle matrice sans toucher à l'originale — ce qui amène au point délicat.

## 4. Copie superficielle, copie profonde

Une variable qui désigne une liste ne contient pas la liste : elle contient une **référence** vers elle (identité visible avec `id()`). Conséquence :

```python
u = [4, 7, 9]
v = u          # aucun nouvel objet : v et u désignent la même liste
v[0] = 0
print(u, v, u is v)   # [0, 7, 9] [0, 7, 9] True
```

`v = u` est un **alias**, pas une copie. Pour une liste de nombres, `u.copy()` suffit : la nouvelle liste contient les mêmes nombres, et modifier l'une ne touche pas l'autre. Mais pour une **liste de listes**, `copy()` ne duplique que le niveau extérieur ; les lignes intérieures restent partagées. C'est une copie **superficielle** :

```python
M = [[1, 2], [3, 4]]
N = M.copy()
N[0][1] = 99
print(M, N)            # [[1, 99], [3, 4]] [[1, 99], [3, 4]]
print(M is N, M[0] is N[0])   # False True  -> listes différentes, lignes partagées
```

Pour copier tous les niveaux, c'est la copie **profonde**, `copy.deepcopy` :

```python
import copy
P = copy.deepcopy(M)
P[0][1] = 2
print(M, P)   # [[1, 99], [3, 4]] [[1, 2], [3, 4]]  -> M intacte
```

Le même piège guette l'**initialisation** d'une grille de zéros. `[0] * 3` répète un nombre, sans danger ; mais `[[0] * 3] * 2` répète **la même liste-ligne** :

```python
grille = [[0] * 3] * 2
grille[0][0] = 1
print(grille)   # [[1, 0, 0], [1, 0, 0]]  les deux lignes ont changé !

grille = [[0] * 3 for _ in range(2)]   # une ligne neuve à chaque tour
grille[0][0] = 1
print(grille)   # [[1, 0, 0], [0, 0, 0]]
```

| Écriture | Ce qui est dupliqué | Danger |
| --- | --- | --- |
| `B = A` | rien (alias) | toute modification de `B` touche `A` |
| `A.copy()` | le niveau extérieur seulement | les lignes restent partagées |
| `copy.deepcopy(A)` | tous les niveaux | aucun |
| `[[0] * p] * n` | la même ligne, $n$ fois | modifier une case modifie toute la colonne |
| `[[0] * p for _ in range(n)]` | $n$ lignes indépendantes | aucun |

## 5. Le produit matriciel

Rappel de [[2 – Matrices]] : $AB$ existe si le nombre de colonnes de $A$ égale le nombre de lignes de $B$, et $(AB)_{ij}$ est la somme des produits « ligne $i$ de $A$ » × « colonne $j$ de $B$ » : $(AB)_{ij}=\sum_k a_{ik}b_{kj}$.

D'abord ce produit ligne-colonne, pour deux listes de même longueur :

```python
def produit_ligne_colonne(ligne, colonne):
    total = 0
    for k in range(len(ligne)):
        total += ligne[k] * colonne[k]
    return total

print(produit_ligne_colonne([3, -2, 5], [4, 1, -1]))   # 5
```

($3\times4+(-2)\times1+5\times(-1)=12-2-5=5$.) Puis le produit complet : résultat préparé à la bonne taille (compréhension du §4, pas `*`), chaque case remplie par un produit ligne-colonne :

```python
def produit_matriciel(M, N):
    resultat = [[0] * len(N[0]) for _ in range(len(M))]
    for i in range(len(M)):
        for j in range(len(N[0])):
            resultat[i][j] = produit_ligne_colonne(M[i], extraire_colonne(N, j))
    return resultat

B = [[1, 2], [-3, 0], [4, -2]]       # taille (3, 2)
print(produit_matriciel(A, B))       # [[21, -4], [11, -10]]
print(produit_matriciel(B, A))       # [[2, 5, 14], [-6, 3, -12], [8, -10, 6]]
```

Contrôle : $AB$ est $(2,2)$, $BA$ est $(3,3)$ — les deux existent ici mais diffèrent : le produit n'est pas commutatif. Premier coefficient : $2\times1+(-1)\times(-3)+4\times4=21$ ✅, et `np.array(A) @ np.array(B)` confirme.

> [!tip]
> **Le schéma à retenir** : taille du résultat = (lignes de la première, colonnes de la seconde) ; double boucle sur $i$ et $j$ ; chaque case = `produit_ligne_colonne(M[i], extraire_colonne(N, j))`. On suppose ici les tailles compatibles ; en vrai code, on vérifierait `len(M[0]) == len(N)` avant de calculer.

## 6. Exercices corrigés

**Exercice 1 – Lire et transposer.** Soit $D=\begin{pmatrix}-2&6\\3&1\\0&-5\end{pmatrix}$. Écris-la en Python, donne sa taille, sa 2ᵉ colonne et sa transposée.

*Correction.* `D = [[-2, 6], [3, 1], [0, -5]]`, taille $(3,2)$ (`len(D)` vaut 3, `len(D[0])` vaut 2). La 2ᵉ colonne est `extraire_colonne(D, 1)`, soit `[6, 1, -5]`. La transposée échange les rôles : $D^T=\begin{pmatrix}-2&3&0\\6&1&-5\end{pmatrix}$, c'est-à-dire `[[-2, 3, 0], [6, 1, -5]]`.

**Exercice 2 – Combinaison linéaire.** Avec $E=\begin{pmatrix}2&-3\\4&5\end{pmatrix}$ et $F=\begin{pmatrix}-1&0\\2&6\end{pmatrix}$, calcule $3E+F$ avec les fonctions du §3.

*Correction.* `additionner(multiplier_scalaire(E, 3), F)` renvoie `[[5, -9], [14, 21]]` : $3E=\begin{pmatrix}6&-9\\12&15\end{pmatrix}$, puis on ajoute $F$ terme à terme, par exemple $(3E+F)_{11}=6+(-1)=5$ et $(3E+F)_{22}=15+6=21$.

**Exercice 3 – Produit.** Calcule $EF$ avec $E$ et $F$ de l'exercice 2, puis contrôle un coefficient à la main.

*Correction.* `produit_matriciel(E, F)` renvoie `[[-8, -18], [6, 30]]`. Contrôle du coefficient $(1,1)$ : ligne 1 de $E$ × colonne 1 de $F$ $=2\times(-1)+(-3)\times2=-2-6=-8$ ✅ ; coefficient $(2,2)$ : $4\times0+5\times6=30$ ✅.

**Exercice 4 – Prédire la copie.** Que vaut `G` après ce code, et pourquoi ?

```python
G = [[8, 1], [2, 3]]
H = G.copy()
H[1][0] = 7
```

*Correction.* `G` vaut `[[8, 1], [7, 3]]` : `copy()` a dupliqué la liste extérieure, mais les deux lignes sont partagées entre `G` et `H`, donc écrire dans `H[1]` écrit aussi dans `G[1]`. Pour isoler `G`, il fallait `H = copy.deepcopy(G)`.

### À toi de jouer

> [!tip]
> **Quiz interactif** : 9 questions (accès et indices, colonne, produit, transposée en code à compléter, alias et grille partagée, `*` contre `@` chez NumPy, somme), correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=nVbNbttGEH6VAWHAUkwKoijLrgqhLXJpAbuNA_TECCFNrpJ1-eclacgWBPQdeui1R6t9hN7CN-mT9JslqR9LCpAcJC5ndmdnvvlmhgvjwRjbplEYY-Ot3etf0H-__0Gv_SgoI4r9QslAiohEQm8ei49pYpiGxNYrmRcip1BQpFcm-UFQPeOZZtVK-YVME7wEaSaxTRSUqTQsZbEx2aO31SpLkxDbIh87lRIBHyMxzyJ5X1YrQTkfCT7696Ug_HLW9-BCaIzdhXYke7Tx_htWxQyLeyx-eBABeTc0IdcdmWQNTOpPTXIdk85NGk6nngm1a0_dwdSjB78saMhGfWNcqFKYhoARvcEjXMnehaKcy-o55nA_JIK8tTHYQnQ53K5WUbWKRVJQeCqTUAaCBvr8sEdXAKGW5Q2OCDjG5oD3V39Rnx1QiKpOgjFdmm18gya-OPiC-BgwJZKHVLKz2mm3P6VZqpoIZEI3iO872Ez5Wm9jyoNMvzrNsq8D5eXIM6YaKDCGUfolQWJFElJ0eiD8PvOjyV5965hGlJUyJ_ganDbgwkIMcBX2plGaJOI4Fs5X5ToSSeem26TaaVI986O8zXW7ATnJCviKLGl_czg84OxRksa3cJDjqX0EqeF9fRLIdjXmcuuKwwEMXybzBtjoQ5HYrxG-z3NdBGVzUMiD5SAkynzF8iHetQKhDli-lU33slXyqRG0OpWuDWQ0QpaNUy8UkO2fuGAi1JfAIKQ7DLjSea3-bHEBYieDd-8KGYt8eGY3q_OJ7ZyYG03Hsrtr5WDSZ12_PWU561NwaFvFx9bawcQanejkaAIJBaqlck65UD5A3MKzEAqViyrTizpRiWZf5iPTB4A_nsDzJoEzGUVNCl-DNVH1zMTxqVB-kmdpzt1rTF4oZmuRUJ3r7hhlWZQqIVfMoZBKvG-Q61ybtFjYy2VXl-liMVguuUxx-oPoMNGumWhdnRckwHWNO-RC_yMlbTn6KkhLxfFvWs6GtuTdefzaZzg0e7VRssj26Nu2WNvNTL9r3v8gubBLiOo65r6_E-txwEZ7JZspDAry5ly0NjOXa_QRb3Mwm5uD99jzswxtpeNwXXmQ6xLx9Hbdl_b7dWMAzumhU6fWr8cTMsFwcBfnSsaqWuUcCIJC-uPqb_Ajvb0ThUlhmgQUp6GcMaWi0zJp3_ACL9RnYr3Ya9VNrE-6QaEBv0K4-HPaSJ94DNlTqM-brl1H-rRbzKhIXbR4thXaXxfolnDzbJWoWi3ceWrlr4BKYOiWarei2eK2owpjWrO7UClcnvEfgK1B0_BabXNfw8ZM-fRPQ5ZP_2r0WxSLtMQHQ49-imhWZ7W5T9P-_YbyDqh-HOvLg6Pg5zJ-8wjKFP6tDZt4DNDW9dcM9_UjLZZ3Y9bDF33gwIR45VFcRoXElwki2Okn1GmNwtSPfujHvgq7TWN6eVuOORkoiGoPv689PB7lN4fmRTvYwccwlPqb6YVL9dxAtVjDhhF6PnCEmhJaaqHjc0PfYRqGaD0eoORZU7OIR-tlM1c3UosHkBY3F6wpZ9mjbXHNr_66SbVucz8BM4JUzGaMT1LoXlVTC42ljg0TxT47n4x4EljDs2EzLixnYtVD5cyeOCd7GE6X_wM)
