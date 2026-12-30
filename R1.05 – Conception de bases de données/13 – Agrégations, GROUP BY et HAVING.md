> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Jusqu'ici, une ligne du résultat correspondait à une ligne d'une table. Les **agrégations** changent d'échelle : elles résument **plusieurs lignes en une seule valeur** — combien, combien au total, en moyenne, au minimum, au maximum. Imagine des tickets de caisse : `COUNT` les compte, `SUM` additionne leurs montants, `AVG` fait la moyenne. Et `GROUP BY`, c'est d'abord **trier les tickets en piles** (une pile par fournisseur, par client, par ville…), puis appliquer le résumé **pile par pile**. `HAVING` ne garde ensuite que les piles qui satisfont un critère sur leur résumé (« les piles d'au moins 3 tickets »).
>
> ```sql
> SELECT idFournisseur, COUNT(*) AS nbProduits
> FROM Produit
> GROUP BY idFournisseur
> HAVING COUNT(*) >= 2;
> ```
>
> « Les fournisseurs qui fournissent au moins 2 produits, avec leur nombre de produits » : ici 101 (2 produits) et 102 (3 produits).
>
> **Test rapide** : sur nos 7 produits, `COUNT(*)` vaut 7 mais `COUNT(prixUnitaire)` vaut 6. Si tu sais pourquoi (un prix est `NULL`, et `COUNT(champ)` ignore les `NULL`), tu as l'essentiel de la note.

> [!warning]
> **Pièges à éviter**
> - Mettre un agrégat dans `WHERE` (`WHERE COUNT(*) >= 2`) : interdit, le `WHERE` filtre les lignes **avant** le regroupement, les piles n'existent pas encore. C'est `HAVING`.
> - Afficher un champ hors `GROUP BY` et hors agrégat (`SELECT libelle, COUNT(*) … GROUP BY idFournisseur`) : pour une pile de plusieurs produits, quel libellé afficher ? Oracle refuse.
> - Croire que `AVG` compte les `NULL` comme des zéros : les agrégats **ignorent** les `NULL`, la moyenne divise par le nombre de valeurs connues.
> - Attendre une ligne pour une catégorie absente des données : un fournisseur sans produit n'apparaît pas dans un `GROUP BY` sur `Produit`, pas même avec un compteur à 0.
> - Confondre « filtrer les lignes » (`WHERE`) et « filtrer les piles » (`HAVING`) : les deux peuvent coexister, mais ils ne filtrent pas au même moment ni sur les mêmes choses.

---

## 1. Les fonctions d'agrégation

> [!note]
> **Définition.** Une **fonction d'agrégation** (ou agrégat) prend un ensemble de lignes et renvoie **une seule valeur** calculée sur cet ensemble.

| Fonction | Résultat |
| --- | --- |
| `COUNT(*)` | Nombre de lignes |
| `COUNT(champ)` | Nombre de valeurs **non `NULL`** de ce champ |
| `SUM(champ)` | Somme des valeurs |
| `AVG(champ)` | Moyenne des valeurs |
| `MIN(champ)` / `MAX(champ)` | Plus petite / plus grande valeur |

Sans `GROUP BY`, l'ensemble, c'est **toute la table** (après le `WHERE` éventuel), et le résultat tient en **une seule ligne** :

```sql
SELECT COUNT(*)          AS nbProduits,
       COUNT(prixUnitaire) AS nbPrixConnus,
       SUM(prixUnitaire)   AS sommePrix,
       AVG(prixUnitaire)   AS prixMoyen,
       MIN(prixUnitaire)   AS prixMin,
       MAX(prixUnitaire)   AS prixMax
FROM Produit;
```

| nbProduits | nbPrixConnus | sommePrix | prixMoyen | prixMin | prixMax |
| --- | --- | --- | --- | --- | --- |
| 7 | 6 | 34,49 | ≈ 5,75 | 0,99 | 18,90 |

Le prix de la Pochette transparente est inconnu (`NULL`) : il est compté dans les 7 lignes, mais pas dans les 6 prix connus, et la moyenne vaut $34{,}49 / 6 \approx 5{,}75$ € — pas $34{,}49 / 7$. C'est la règle générale : **`SUM`, `AVG`, `MIN`, `MAX` et `COUNT(champ)` ignorent les `NULL`** ; seul `COUNT(*)` les compte, parce qu'il compte des lignes, pas des valeurs. Le `NULL` n'est ni transformé en 0, ni propagé comme dans un calcul `prixUnitaire * 1.20` (note 11).

Deux précisions utiles :

- Le `WHERE` s'applique **avant** l'agrégation : `SELECT COUNT(*) FROM Produit WHERE prixUnitaire > 2;` compte les produits à plus de 2 €, soit 4 (Cahier A5, Classeur, Règle 30 cm, Carnet cuir). De même, le prix moyen de ces 4 produits vaut $31{,}70 / 4 = 7{,}925$ €.
- Si aucune ligne ne survit au `WHERE`, `COUNT(*)` vaut 0, mais `SUM` et `AVG` valent `NULL` : la somme et la moyenne d'un ensemble vide sont inconnues, pas nulles.

On peut aussi compter des valeurs distinctes : `COUNT(DISTINCT idFournisseur)` vaut 3 sur `Produit` — les fournisseurs 101, 102 et 103, le `NULL` de l'Échantillon mystère n'étant pas compté.

## 2. `GROUP BY` : découper en catégories

> [!note]
> **Définition.** `GROUP BY champ1, champ2, …` **partitionne** les lignes en catégories : toutes les lignes ayant les mêmes valeurs dans les champs du `GROUP BY` forment une catégorie, résumée en **une seule ligne** du résultat. Les agrégats s'exécutent alors **catégorie par catégorie**.

```sql
SELECT idFournisseur,
       COUNT(*)            AS nbProduits,
       COUNT(prixUnitaire) AS nbPrixConnus,
       AVG(prixUnitaire)   AS prixMoyen
FROM Produit
GROUP BY idFournisseur;
```

| idFournisseur | nbProduits | nbPrixConnus | prixMoyen | Lignes de la catégorie |
| --- | --- | --- | --- | --- |
| 101 | 2 | 2 | 3,15 | Cahier A5 (4,50), Stylo gel (1,80) |
| 102 | 3 | 2 | 4,15 | Classeur (6,20), Règle 30 cm (2,10), Pochette transparente (`NULL`) |
| 103 | 1 | 1 | 18,90 | Carnet cuir (18,90) |
| `NULL` | 1 | 0 | `NULL` | Échantillon mystère (0,99) |

Trois observations sur ce tableau :

- Les `NULL` du champ de regroupement forment **leur propre catégorie** : l'Échantillon mystère, sans fournisseur, n'est pas jeté, il donne la ligne `NULL`. (`GROUP BY` regroupe les `NULL` ensemble, alors qu'un `WHERE idFournisseur = NULL` ne garderait rien, note 10.)
- Pour la catégorie 102, la moyenne ignore le prix inconnu : $(6{,}20 + 2{,}10) / 2 = 4{,}15$ €, et `nbPrixConnus` (2) diffère de `nbProduits` (3).
- Seules les catégories **présentes dans les données** apparaissent. Si un fournisseur ne fournissait aucun produit, il n'aurait pas de ligne à 0 : pour l'obtenir, il faudrait une jointure externe, hors programme ici.

### La règle du `SELECT`

> [!note]
> **Règle.** Dans une requête avec `GROUP BY`, le `SELECT` ne peut contenir que : les **champs du `GROUP BY`**, des **agrégats**, et des calculs ou constantes construits à partir d'eux.

C'est logique : le résultat a une ligne par catégorie, donc chaque colonne affichée doit avoir **une valeur bien définie par catégorie**. Le champ du `GROUP BY` est constant dans la catégorie, l'agrégat la résume ; en revanche `libelle` varie d'une ligne à l'autre dans la catégorie 101 (Cahier A5 ou Stylo gel ?), donc :

```sql
-- INTERDIT : libelle n'est ni dans le GROUP BY, ni dans un agrégat
SELECT libelle, COUNT(*)
FROM Produit
GROUP BY idFournisseur;
```

Si on veut quand même un libellé par catégorie, il faut dire lequel, par exemple `MIN(libelle)` (le premier par ordre alphabétique) — c'est alors un agrégat, donc autorisé. Même règle avec une jointure : pour afficher le nom du fournisseur à côté de son nombre de produits, on regroupe par les deux champs affichés :

```sql
SELECT F.id, F.raisonSociale, COUNT(*) AS nbProduits, AVG(P.prixUnitaire) AS prixMoyen
FROM Fournisseur F
JOIN Produit P ON P.idFournisseur = F.id
GROUP BY F.id, F.raisonSociale;
-- (101, Atelier Lumière, 2, 3.15), (102, Nord Bureautique, 3, 4.15),
-- (103, Maison Céladon, 1, 18.90) ; l'Échantillon mystère est exclu par la jointure
```

Regrouper sur **plusieurs champs** affine la partition : `GROUP BY idClient, idProduit` sur `Commander` forme une catégorie par couple (client, produit), là où `GROUP BY idClient` seul forme une catégorie par client, toutes commandes confondues.

## 3. `HAVING` : filtrer les catégories

> [!note]
> **Définition.** `HAVING condition` ne garde que les catégories qui satisfont la condition, laquelle porte sur des **agrégats** (éventuellement combinés par `AND` / `OR`). Elle se place après le `GROUP BY`.

```sql
-- Fournisseurs fournissant au moins 3 produits
SELECT idFournisseur, COUNT(*) AS nbProduits
FROM Produit
GROUP BY idFournisseur
HAVING COUNT(*) >= 3;
-- Une seule ligne : (102, 3)

-- Fournisseurs dont le prix moyen dépasse 3 €
SELECT idFournisseur, AVG(prixUnitaire) AS prixMoyen
FROM Produit
GROUP BY idFournisseur
HAVING AVG(prixUnitaire) > 3;
-- (101, 3.15), (102, 4.15), (103, 18.90) ; la catégorie NULL (0.99) est écartée
```

### `WHERE` ou `HAVING` ?

Les deux clauses filtrent, mais pas au même moment ni sur les mêmes objets :

| | `WHERE` | `HAVING` |
| --- | --- | --- |
| Filtre | Des **lignes**, une à une | Des **catégories** entières |
| Quand | **Avant** le regroupement | **Après** le regroupement |
| Condition sur | Des champs simples | Des **agrégats** |
| Exemple | `WHERE prixUnitaire > 2` | `HAVING COUNT(*) >= 2` |

Un agrégat dans `WHERE` est donc une erreur (`WHERE AVG(prixUnitaire) > 3` : au moment du `WHERE`, aucune moyenne n'existe encore), et une condition sur un champ simple va dans `WHERE`, pas dans `HAVING`.

Les deux peuvent coexister, et leur combinaison se lit dans l'ordre : d'abord on ne garde que certaines lignes, puis on regroupe ce qui reste, puis on ne garde que certaines catégories. Attention, le `WHERE` change le **contenu** des catégories, donc les agrégats :

```sql
-- Fournisseurs ayant au moins 2 produits à plus de 2 €
SELECT idFournisseur, COUNT(*) AS nbProduitsChers
FROM Produit
WHERE prixUnitaire > 2
GROUP BY idFournisseur
HAVING COUNT(*) >= 2;
-- Une seule ligne : (102, 2) — Classeur et Règle 30 cm
```

Sans le `WHERE`, la même question « au moins 2 produits » gardait 101 et 102 ; avec le `WHERE`, le Stylo gel (1,80 €) sort de la catégorie 101 avant le comptage, qui tombe à 1 produit et disparaît du résultat. C'est le piège classique des énoncés du type « les restaurants servant au moins 3 vins rouges » : « rouge » est un filtre de lignes (`WHERE`), « au moins 3 » un filtre de catégories (`HAVING`).

## 4. Synthèse : ordre d'évaluation et démarche

Le format général d'une requête de sélection est maintenant complet :

```sql
SELECT ...
FROM ...
[ WHERE ... ]
[ GROUP BY ... ]
[ HAVING ... ]
[ ORDER BY ... ]
```

mais, comme en note 11, l'ordre d'écriture n'est pas l'ordre d'évaluation :

```mermaid
flowchart LR
    F["1. FROM<br>quelles tables, quelles jointures"] --> W["2. WHERE<br>quelles lignes"] --> G["3. GROUP BY<br>quelles catégories"] --> H["4. HAVING<br>quelles catégories garder"] --> O["5. ORDER BY<br>dans quel ordre"] --> S["6. SELECT<br>quelles colonnes, quels agrégats"]
```

Ce modèle explique tout ce qui précède : le `WHERE` ignore les agrégats (étape 2, avant le regroupement de l'étape 3), `HAVING` les connaît (étape 4), et l'alias défini dans le `SELECT` (étape 6) reste inconnu du `WHERE` comme du `HAVING` — dans `HAVING`, on répète donc l'agrégat (`HAVING COUNT(*) >= 2`, pas `HAVING nbProduits >= 2`).

> [!tip]
> **Démarche de construction.** Face à une question en français : (1) repérer sur le schéma relationnel les champs à afficher et ceux des restrictions ; (2) en déduire les tables et les jointures nécessaires ; (3) écrire la requête **dans l'ordre d'évaluation** en répondant à chaque étape : quelles tables (`FROM`) ? quelles lignes garder (`WHERE`) ? « par quoi » regroupe-t-on — le « par client », « pour chaque fournisseur » de l'énoncé donne le `GROUP BY` ? quel critère sur les catégories (`HAVING`) ? quel tri (`ORDER BY`) ? et seulement à la fin, quelles colonnes et quels agrégats afficher (`SELECT`), en vérifiant la règle du `SELECT`.

## 5. Exercices corrigés

**a. Combien de fois le client 1 a-t-il commandé le produit 12 ?**

Agrégation sans regroupement : une seule valeur, après filtrage des lignes.

```sql
SELECT COUNT(*) AS nbCommandes
FROM Commander
WHERE idClient = 1 AND idProduit = 12;
-- 1 (la commande du 03/09/2026, quantité 5)
```

Attention à ne pas confondre nombre de commandes (`COUNT(*)`, ici 1) et quantité totale (`SUM(quantite)`, ici 5).

**b. Pour chaque produit commandé par le client 1, la quantité totale commandée.**

« Pour chaque produit » → `GROUP BY idProduit` ; « par le client 1 » → filtre de lignes, donc `WHERE`.

```sql
SELECT idProduit, SUM(quantite) AS quantiteTotale
FROM Commander
WHERE idClient = 1
GROUP BY idProduit;
-- (11, 2), (12, 5)
```

**c. Pour chaque ville, le nombre de produits fournis par un fournisseur de cette ville.**

Il faut la jointure pour atteindre `ville`, puis un regroupement par ville.

```sql
SELECT F.ville, COUNT(*) AS nbProduits
FROM Fournisseur F
JOIN Produit P ON P.idFournisseur = F.id
GROUP BY F.ville
ORDER BY F.ville;
-- (Lille, 3), (Lyon, 2), (Nantes, 1)
```

L'Échantillon mystère, sans fournisseur, ne se joint à rien : il n'apparaît dans aucune ville, et il n'y a pas de catégorie `NULL` ici, contrairement au `GROUP BY idFournisseur` sur `Produit` seul.

**d. Nom et prénom des clients ayant commandé au total au moins 5 exemplaires du produit 12.**

« Au total au moins 5 » porte sur une somme par client : `HAVING`. Le produit 12 est un filtre de lignes : `WHERE`. Nom et prénom affichés → ils vont dans le `GROUP BY`, avec l'identifiant pour ne pas fusionner deux homonymes.

```sql
SELECT C.nom, C.prenom, SUM(Co.quantite) AS quantiteTotale
FROM Client C
JOIN Commander Co ON Co.idClient = C.id
WHERE Co.idProduit = 12
GROUP BY C.id, C.nom, C.prenom
HAVING SUM(Co.quantite) >= 5;
-- (Martin, Léa, 5), (Durand, Hugo, 10)
```

**e. Les fournisseurs (identifiant, raison sociale) fournissant au moins 2 produits, avec leur prix moyen, du plus grand nombre de produits au plus petit.**

```sql
SELECT F.id, F.raisonSociale,
       COUNT(*) AS nbProduits, AVG(P.prixUnitaire) AS prixMoyen
FROM Fournisseur F
JOIN Produit P ON P.idFournisseur = F.id
GROUP BY F.id, F.raisonSociale
HAVING COUNT(*) >= 2
ORDER BY nbProduits DESC, F.raisonSociale ASC;
-- (102, Nord Bureautique, 3, 4.15), (101, Atelier Lumière, 2, 3.15)
```

Le prix moyen de Nord Bureautique ignore toujours le prix inconnu de la Pochette transparente : $(6{,}20 + 2{,}10)/2 = 4{,}15$ €, alors que son `nbProduits` vaut bien 3.

> [!tip]
> **À toi de jouer** : 9 questions (COUNT et NULL, catégories GROUP BY, HAVING contre WHERE, ordre d'évaluation), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=lVfbbttGEP2VAV9M1YRjWb7ELprASZwLIEuOE6ctDANci5SyLkXKS1KIYRgo-lA0r-0P9DFKi74XfQv_JF_SM7vLiyS7lxdxxb3NnDlzZnjtTJ29tudkzp5z3F5b36LP3_9C-yNVzEYik0mcevTsuH9yRI--pTCj5_tvXvSeOZ4jseGw-DgO6SLMKVgJ34XjSRTSZR5SFKYUJxl-d6n4ldpt2qMdmqgkyGWGAydKvqNNb2ud7lHbu8-PbW-DHxteW7-87-3ys3fS7eKx7u3u0pc0THIVyzQNc5VSe71N3askJnejOrnl4fUGdWUEQ9zO_PsO9UTMNrntcgLv4VL1l1IRp81b1uBn4OydXjtCgxTCZ_9x_6T32v2i5dMgGU8y420kRzEeTTfXyC5lb09imQmpwvldGocYPvjsqI_t2x4NhMKkmQuwTtBRMngbZtiTKRg4ESqEHxSmGcl4kMRxznZyPEQbg-8wGA8wSGC5s8Me7uCfHmxjsD032HHOPOcSW14ibjh4mkicXprOXmLR7Y6kOQwVlIlzmOsfGbd9eoijFV-t6eSc3XhN-LpwW1h2pQTUEvZGo1GBME6uwjgO6StymSSrTJFVJsgq02NVk2OVOdG6t41FnU1vcxejz-9_oi1vBwz-4fc16sImc2C8wlDF0iBfzPgJ2q57_A7RmohRMasg3FiCcNPb7fCZ5KZ6YyCnMi1mCBEitdPCsvJWAn5SMSfNSm3Z_Hp2dNsEV4cu5f0dr633Y8gme5w0A5GnuCs3a22gm8GaihyR2X_zbDEudwQgU3loYvBGCQmY_Vcnh76nj-DH4Yuefux_04z54K0YT3DoLZFao1dhHjWpwnOG3sjxXKaX-YqMSsIHVZpUWHcs1tkQA_aLTVp0R_tpkNyrEsOGlgObStadMdumjUSAA85jUFNHgW-7m48vc5GpEGiDGKNESZ3ErC3LsrIsKA0l0ZAZo9xopXgP3OIMOgQyjK_SrPiASxblBWMFlqRCs3DOihbUo5RdH3k5Ukk-MaJRuh6n4RiZ5xEgRrLw1IVWiYmoEd5cYnOn1qpFPTVusiKuc2Q265XlpHEbK3LcWFurdVprjNnh6Xmmu4UHc20zZ2KYJZmISjL7rw66B49fkwye1gZ5VNKKnh73D8nKS12L5lazaoBm59AurZnWChgKWFCRUA_Su_JiKKLUJkYP0dqjtwngqDTKI1wQgU7MbU6GlJOyEZxJmE-ZfGICh0XxB9PJEBAKZFxDqhzB2EXUYOkkylOp8a-rI9tLfiTP2WyfxHAoof-KHlJX8GTKZRmqBtoIGAMCgQse9ZUY4ErQXoVDaEfFga3lLDOA2yv-L9ScdOyJCi_z4iMIZ2-eikgG_5Ju8ABCFkjtwiRR2M1lJI8rwD0KknhgigtD3kjMoJhdQBk5ayCnzMuBlnbfNCVA2f_6-cHxgU9DGXEYGpWZDcZePDwSU-QmOAhdKTOL5UPzhSMEpeU4anhDCC9OqkWugpVL6HxqPeGoWxPKW5gEFVew0KyxBmPRRBUfDFWWV_WPnxwcN9_wsn7PR7fF7lwkMs5yFZZ59Ok3asSpVho2Q-SoqhJH1BpGn_4CgknxJwLHrKnjUjlLD1Bd7ywop6dOaTMWaBzPr2DMqWObxDMYxkHvI9RCZboC6G4BPZjPVPOho7hvOVquRdHOa5lcZINbI7Z0zPw6i7ZZlXHmuTW2eMuliqdspmHWpm2rCjZ3UBxs3BHZLOqrgDN9pZiB-KgijByKqvaLPv_4c0VGHl9ft29u7GjDjmobzN9SK_4xgXqJCugRoo6qKLnXdnW327LRRqVsKMl-FkYSytHNx1JXIJc75ha6bDoUMoXBj4tZJJBw5JrmuEVttE631y8o4UIBQwfF6mOYyOkl8gEz0yg9lMlf0GjQrGQtWposVLwYnw6DKC8T32raQnEhOZBVMO4vZZ7p-Due-SKAe7bVR9VihdXZb4yylerODbp6zxreLxVtVhxtMXduejsfo89rnFPdgXeLd5QJ20PFYgpxT2NzkmvmVO9DkWne6la4WXnGZ1oDXMPhKiPMGX4LkOtqAmlN8ygT2X8rghyKHHmqm6q9pjrbrw5EDlphylxJc9ckAtqvSvma6mq-tdCrDLmfw5G1sQv1RUzDQSmRtNTf0gNIUkWF3cXaxloT4gLEUGG5te6OY1CBAB1YMRIqQJ6U365zjRFYqZ3Rfaf-NOFCBJqC-Pq7YClhz27-Bg)
