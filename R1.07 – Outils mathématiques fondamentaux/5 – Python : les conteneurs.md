> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Un **conteneur** est un objet Python qui en contient d'autres. Il y en a quatre à connaître : la **liste** `[…]`, le **tuple** `(…)`, le **dictionnaire** `{clé: valeur}` et l'**ensemble** `{…}` (type `set`).
>
> - Tous répondent aux mêmes trois questions : `x in c` (appartenance), `len(c)` (nombre d'éléments) et le parcours `for … in c`.
> - **Liste et tuple** sont **ordonnés** et **indexables** : premier élément à l'indice `0`, dernier à l'indice `-1`.
> - **Dictionnaire** : on accède par la **clé**, pas par un indice ; `in` y teste les clés, `.values()` les valeurs.
> - **Ensemble** : comme un ensemble mathématique, ni ordre ni doublons.
> - **Mutable** (modifiable après création) : liste, dictionnaire, ensemble. Le **tuple est immuable**.
>
> **Test rapide** : `len({4, 4, 7})` vaut 2, car l'ensemble écrase le doublon.

> [!warning]
> **Pièges à éviter**
> - `{}` crée un **dictionnaire** vide, pas un ensemble : l'ensemble vide s'écrit `set()`.
> - Sur un dictionnaire, `40 in stock` teste les **clés** ; pour les valeurs, il faut `40 in stock.values()`.
> - Les indices commencent à **0** : le dernier élément d'une liste de longueur n est à l'indice `n - 1`, ou `-1`.
> - `range(3)` donne `0, 1, 2` : la borne de fin n'est **jamais** atteinte.

---

## 1. Quatre façons de ranger des objets

En mathématiques, on manipule des objets qui en contiennent d'autres : ensembles, matrices, vecteurs. Python fournit des types intégrés pour les représenter, les **conteneurs**. Chacun répond à une intention différente : une suite qu'on va modifier (liste), une suite figée (tuple), un annuaire clé → valeur (dictionnaire, le « tableau associatif »), une collection sans doublons (ensemble, calqué sur l'ensemble mathématique).

```python
courses = ["pâtes", "riz", "lait"]        # liste
point = (4, -1)                            # tuple
prix = {"pâtes": 1.2, "riz": 2.5}          # dictionnaire
rayons = {"épicerie", "frais", "épicerie"} # ensemble

print(type(courses).__name__, type(point).__name__,
      type(prix).__name__, type(rayons).__name__)
# list tuple dict set
print(len(rayons))  # 2 : le doublon "épicerie" a disparu
```

Les éléments peuvent être de types mélangés, et un conteneur peut en contenir d'autres (une liste de tuples, un dictionnaire de listes…) : on y accède alors en enchaînant les crochets, de l'extérieur vers l'intérieur.

Les conteneurs vides : `[]`, `()`, `{}` (dictionnaire !) et `set()`.

## 2. Le socle commun : `in`, `len`, itération

### 2.1 Appartenance et taille

L'opérateur `in` répond par un booléen à « cet élément est-il dans le conteneur ? », et `len` donne le nombre d'éléments (de couples clé-valeur pour un dictionnaire). Attention au dictionnaire : `in` y regarde les **clés**.

```python
stock = {"vis": 40, "écrous": 25}
print("vis" in stock, 40 in stock, 40 in stock.values(), len(stock))
# True False True 2
```

### 2.2 Parcourir avec `for`

Tous les conteneurs sont **itérables** : une boucle `for` les parcourt élément par élément. La syntaxe : la ligne se termine par `:`, et le bloc répété est défini par l'**indentation** (4 espaces), sans accolades.

Pour un dictionnaire, on choisit ce qu'on parcourt : les clés (`for cle in stock` ou `stock.keys()`), les valeurs (`stock.values()`), ou les couples (`stock.items()`, déballés en deux variables) :

```python
for cle, qte in stock.items():
    print(cle, qte)
# vis 40
# écrous 25
```

## 3. Ce qui les différencie

Trois questions suffisent à classer les quatre conteneurs : l'ordre compte-t-il ? Peut-on accéder par un indice ? Peut-on modifier après création ?

| | Liste | Tuple | Dictionnaire | Ensemble |
| --- | --- | --- | --- | --- |
| Écriture | `[1, 2]` | `(1, 2)` | `{"a": 1}` | `{1, 2}` |
| Ordonné | oui | oui | ordre d'insertion conservé, mais égalité insensible à l'ordre | non |
| Accès | par indice `l[i]` | par indice `t[i]` | par clé `d[cle]` | ni indice ni clé |
| Mutable | oui | **non** | oui | oui |
| Doublons | oui | oui | clés uniques | non |

### 3.1 Ordonné ?

Pour une liste ou un tuple, permuter les éléments change l'objet. Pour un ensemble ou un dictionnaire, non : `{"a": 1, "b": 2} == {"b": 2, "a": 1}` et `{1, 2, 3} == {3, 1, 2}` valent `True`. Nuance : un dictionnaire **retient** l'ordre dans lequel les clés ont été insérées (c'est celui du parcours), mais cet ordre ne fait pas partie de son identité. Un ensemble, lui, ne garantit aucun ordre de parcours : ne jamais compter dessus.

### 3.2 Indexable ?

Liste et tuple se numérotent à partir de **0** ; les indices négatifs comptent depuis la fin (`-1` = dernier).

```python
notes = [12, 15, 9]
print(notes[0], notes[-1], [12, 15, 9] == [15, 12, 9])
# 12 9 False
```

Un ensemble n'est pas indexable : `rayons[0]` lève un `TypeError` (« set object is not subscriptable »). Un dictionnaire accepte les crochets, mais avec une **clé** : `prix["riz"]` vaut `2.5`, tandis que `prix[0]` cherche la clé `0` et lève un `KeyError` si elle n'existe pas — ce n'est jamais « le premier élément ».

### 3.3 Mutable ?

Liste, dictionnaire et ensemble se modifient sur place ; le tuple, non :

```python
notes[1] = 16
print(notes)   # [12, 16, 9]
point[0] = 9   # TypeError : 'tuple' object does not support item assignment
```

C'est pour cela qu'un tuple convient aux données qui forment un tout figé (coordonnées, date), et une liste à ce qui évolue.

## 4. `range` : parcourir par les indices

`range` génère une suite arithmétique d'entiers. Un paramètre : de `0` à ce nombre exclu. Deux : départ et fin exclue. Trois : on ajoute le **pas** (négatif pour descendre).

```python
print(list(range(3)))          # [0, 1, 2]
print(list(range(2, 11, 3)))   # [2, 5, 8]
print(list(range(5, 0, -1)))   # [5, 4, 3, 2, 1]
```

Parcourir les valeurs suffit le plus souvent ; parcourir les indices sert quand on a besoin de la position (ou de modifier en place) :

```python
mots = ["nord", "sud", "est"]
for i in range(len(mots)):
    print(i, mots[i])
# 0 nord / 1 sud / 2 est
```

En revanche, `range` ne permet pas de parcourir un dictionnaire ou un ensemble, qui n'ont pas d'indices : là, c'est `for` direct (et `.items()` pour les couples).

## 5. Ajouter et retirer des éléments

**Liste** : `append` ajoute à la fin, `insert(i, x)` à la position i, `remove(x)` retire la première occurrence de x, `pop(i)` retire l'élément d'indice i **et le renvoie**.

```python
sac = ["clés", "carte"]
sac.append("ticket")
sac.insert(1, "stylo")
print(sac)            # ['clés', 'stylo', 'carte', 'ticket']
retire = sac.pop(0)
print(retire, sac)    # clés ['stylo', 'carte', 'ticket']
sac.remove("ticket")
print(sac)            # ['stylo', 'carte']
```

**Dictionnaire** : affecter une clé nouvelle l'ajoute, affecter une clé existante la modifie ; `del d[cle]` supprime, `d.pop(cle)` supprime et renvoie la valeur.

```python
fiche = {"nom": "Ada", "score": 7}
fiche["score"] = 9      # modification
fiche["ville"] = "Pau"  # ajout
print(fiche)            # {'nom': 'Ada', 'score': 9, 'ville': 'Pau'}
del fiche["ville"]
print(fiche.pop("score"), fiche)  # 9 {'nom': 'Ada'}
```

**Ensemble** : `add` ajoute (sans effet si déjà présent), `remove` retire mais lève une erreur si l'élément est absent, `discard` retire en silence dans ce cas.

```python
tags = {"python", "maths"}
tags.add("python")   # déjà présent : rien ne change
tags.add("code")
tags.discard("absent")  # pas d'erreur
print(sorted(tags), len(tags))  # ['code', 'maths', 'python'] 3
```

**Tuple** : rien de tout cela, il est immuable ; pour « ajouter », on crée un nouveau tuple, par exemple par concaténation.

## 6. Exercices

### 6.1 Accès en cascade

Soit `biblio = {"romans": ["Dune", "Fondation"], "bd": {"serie": "Astérix", "tomes": (3, 7, 12)}, "ouvert": True}`. Comment obtenir `"Fondation"`, puis `12`, puis `True` ?

**Correction.** On enchaîne les crochets en suivant la structure : `biblio["romans"][1]` (la liste des romans, deuxième élément), `biblio["bd"]["tomes"][-1]` (le sous-dictionnaire, son tuple de tomes, dernier élément), `biblio["ouvert"]`. Vérifié : l'affichage donne `Fondation 12 True`.

### 6.2 Prédire avant d'exécuter

Avec `panier = {"pommes": 6, "poires": 4}`, que valent `"pommes" in panier`, `6 in panier`, `6 in panier.values()`, `len({2, 2, 5})` et `list(range(0, 12, 4))` ?

**Correction.** `True` (clé présente), `False` (`in` teste les clés, 6 est une valeur), `True` (avec `.values()`), `2` (doublon écrasé), `[0, 4, 8]` (pas de 4, 12 exclu).

### 6.3 Construire une liste en parcourant un dictionnaire

À partir de `ventes = {"lundi": 12, "mardi": 5, "mercredi": 20}`, construire la liste des jours où les ventes atteignent au moins 10.

**Correction.** On parcourt les couples avec `.items()`, on teste la valeur, on accumule les clés retenues avec `append` :

```python
ventes = {"lundi": 12, "mardi": 5, "mercredi": 20}
bons = []
for jour, nb in ventes.items():
    if nb >= 10:
        bons.append(jour)
print(bons)  # ['lundi', 'mercredi']
```

### 6.4 Vrai ou faux et code à compléter : les conteneurs

> [!tip]
> **À toi de jouer** : 9 questions vrai/faux, QCM et code à compléter (ensemble vide, `in` sur un dictionnaire, indice du dernier élément, tuple immuable, doublons, pas de `range`), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=jVVbbttGFN3KxfxIAmhBlJw6FhAUQZMCRf2RtsmXJIBjcmRPQg7pmaEQQxDQPXQD_avVbXAnXUnPHdK05EeQD0HDedx7z7lnzmzFRszjSHgxF7_H48kZ_ffnX_Th1l-XhuaUK0dpabwyqrZOREJj34V2XrmIfF1hPaJMp16XxkhtsV15Usap4pLPzklWlbQ4L02qItIGm_lMUXt5qXPtmz2fsNJcqTHiZ2K-2Aop5muZOxUJhXzJdpdQapu9otocZaONztSYLgb3GcMEuUGzT632lDjlh6OEA3PhaYzBFwz8GoMbDN6bDmtEx1mOAvJ5i8JahsRqF4USQRuX90dtH9eFaNokBJa8ajnMmz1QV9KFz43MmU_QMyPswXEkCnNgszQpJTNQRVmC2drTz8zFmD6UyHR8vNs3xkyt3CHUaQe1SDEoufiPtlYYh2D4_4ScyloEol_V7XtrSytWLStvNwolZPSGtkshlwJlRrQUlzx6tUsiuqm5XlTW1_nj8xQtFuKESZ-KFWIzWxeKMmWNVpaaPVgplIFgwEHzN-WDVh80jais6SRGGyC_ovISmzJV1Rr8SVojJ7CbEgQvTuJVR1Mc9-hnHfq1zvOu1T8hTt7coSEV8yjXa51eo4o47mMB8OJ1RPEpfhw15Esqq40ftsm223i3W7U0PwP3QLSfTHs_AjZdFLVkNSGTX0xWSHSeEKrZBLF9vK1UaMCYfslpLevMSqg3iDFoy5T1Rsm6jdiDPH2s5reVbe5QsUf8YRzRdIReManO2zqo8zC9VSBEgm3UVeHjuCXZQbaXtQ-U_U2Bnq6kxfVLryUL5CHWTT1gha9L0DknnSM1X4wteD6L6HzXiT5Ht0MjZz3EV09UzDPcXSiqBf1br0WcH3LMNmyIPPqWMmeHovQW1enmrgAZ0soCSoG_AE2wptBF5gkXeM6zQZpyI03zT6tNviLgt7z0miGDfS4DbZiQGfDpz7KQwC-9V9DTqIf4w7ek2qdMcpjuMNTCnY0nEQUtjoAwKyEWMGjQwGTRZV69pFFIoZPoO1V_fWTeDl6Pxl1JrLiBzh0wMXBHRfNvER6DYPrB0E7uLQvdzoMnOK4kH5Q2Y-46F67tg2TPHks2gcN8ZV9B2Utxy6Ppjt4E52m_eL7dAX8OjWYjewHc9BlZDiQZHTwDf1XpNONlTtEu-bmsQbNkw5NZNubnSpmMnyTcGmV9y0gWCNjjoeARms3deED1-olK3bgNNJyNMOXGbbAhutZNIBmvHRku-8-Wr21nsTmqP7y7XbGz1ip7gC8LfCk22i0F1gcYDHq5v5PA_-TJ4gxp2twBHhI8PEl8H8jJ0HJWovNl-mXRxb733tNJz8b593vv6aQP2D42IeYc8-j1ofu2OV9039Xufw)
