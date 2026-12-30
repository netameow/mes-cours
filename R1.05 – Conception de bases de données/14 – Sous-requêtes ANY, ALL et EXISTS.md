> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Une **sous-requête** est une question dans la question : la requête principale garde une ligne selon le résultat d'une autre requête, écrite entre parenthèses dans le `WHERE` (ou le `HAVING`). Imagine un videur avec une liste : « ton fournisseur est-il **dans la liste** des fournisseurs lyonnais ? » Cette liste n'est pas écrite en dur, elle est calculée par la sous-requête.
>
> - `= ANY (...)` : égal à **au moins une** valeur de la liste — c'est exactement `IN`.
> - `> ANY (...)` : supérieur à au moins une valeur, donc supérieur au **minimum**. `<= ALL (...)` : inférieur ou égal à **toutes** les valeurs, donc au minimum lui-même.
> - `EXISTS (...)` : la sous-requête renvoie **au moins une ligne** ; `NOT EXISTS` : elle n'en renvoie aucune. On ne regarde pas les valeurs, seulement l'existence.
> - **Indépendante** : la sous-requête se calcule une fois, sans la ligne en cours. **Corrélée** : elle dépend de la ligne en cours, donc se recalcule pour chacune.
>
> **Test rapide** : les produits dont le fournisseur est à Lyon s'écrivent `WHERE idFournisseur IN (SELECT id FROM Fournisseur WHERE ville = 'Lyon')`. La sous-requête renvoie {101}, donc on garde les produits du fournisseur 101 : Cahier A5 (11) et Stylo gel (12). Si tu sais expliquer d'où vient ce {101}, tu as l'essentiel.

> [!warning]
> **Pièges à éviter**
> - **`ALL` et `NOT IN` détestent les `NULL`** : si la liste comparée contient un `NULL`, la comparaison avec lui donne « inconnu », jamais vrai, et le résultat peut devenir **vide** sans erreur. Parade : `WHERE ... IS NOT NULL` dans la sous-requête, ou passer en `NOT EXISTS`.
> - Une sous-requête comparée sans `ANY`/`ALL` doit renvoyer **au plus une valeur** (scalaire). Plusieurs lignes = erreur Oracle ; zéro ligne = comparaison avec `NULL`, donc aucune ligne gardée.
> - `EXISTS` ignore les colonnes du `SELECT` interne : on écrit `SELECT *` par convention, seul compte « y a-t-il une ligne ? ».
> - Oublier l'alias dans une corrélée : sans `P.` / `P2.`, on compare une colonne à elle-même et tout passe (ou rien).
> - SQLite ne connaît ni `ANY` ni `ALL` : pour tester, on passe par les équivalents `IN`, `MIN`/`MAX`, `EXISTS`. Oracle, lui, les accepte.

---

## 1. Une requête dans la requête

> [!note]
> **Définition.** Une **sous-requête** est un `SELECT` entre parenthèses, placé dans la clause `WHERE` ou `HAVING` de la requête principale. Le type des valeurs qu'elle renvoie doit correspondre à celui de la comparaison (on compare des identifiants à des identifiants, des prix à des prix).

On retrouve le fil rouge des notes 8 à 11 : `Client(id, nom, prenom)`, `Fournisseur(id, raisonSociale, ville)` — 101 Atelier Lumière (Lyon), 102 Nord Bureautique (Lille), 103 Maison Céladon (Nantes) —, `Produit(id, libelle, prixUnitaire, #idFournisseur)` — 11 Cahier A5 (4,50 €, four. 101), 12 Stylo gel (1,80 €, 101), 13 Classeur (6,20 €, 102), 14 Règle 30 cm (2,10 €, 102), 15 Carnet cuir (18,90 €, 103), 16 Pochette transparente (prix `NULL`, 102), 17 Échantillon mystère (0,99 €, fournisseur `NULL`) — et `Commander(#idClient, #idProduit, dateCommande, quantite)`. Les deux `NULL` vont compter, tu vas voir.

Deux familles, à distinguer avant tout :

| Famille | Idée | Exemple |
| --- | --- | --- |
| **Indépendante** (non corrélée) | La sous-requête ne mentionne aucune colonne de la requête principale : calculée une fois, son résultat sert pour toutes les lignes | Fournisseurs de Lyon : {101} |
| **Corrélée** | Elle mentionne la ligne en cours de la requête principale : conceptuellement recalculée pour chaque ligne | « Existe-t-il une commande **de ce client-ci** ? » |

## 2. `ANY` : au moins une valeur convient

```sql
SELECT ...
FROM ...
WHERE champ operateur ANY (SELECT champ2 FROM ...);
```

La ligne est gardée si la comparaison est vraie pour **au moins une** des valeurs renvoyées.

### `= ANY`, c'est `IN`

```sql
-- Produits dont le fournisseur est à Lyon
SELECT id, libelle
FROM Produit
WHERE idFournisseur = ANY (
    SELECT id FROM Fournisseur WHERE ville = 'Lyon'
);
-- Équivalent, et plus courant :
-- WHERE idFournisseur IN (SELECT id FROM Fournisseur WHERE ville = 'Lyon')
-- Résultat : 11 Cahier A5, 12 Stylo gel
```

C'est l'usage roi : remplacer une jointure quand on n'a **rien à afficher** de l'autre table, juste un filtre. Le produit 17, sans fournisseur, est écarté : `NULL IN {101}` est inconnu, pas vrai.

### Les autres opérateurs : `> ANY`, `< ANY`…

« Supérieur à au moins un prix » revient à « supérieur au plus petit prix » :

```sql
-- Produits qui ne sont pas les moins chers
SELECT id, libelle, prixUnitaire
FROM Produit
WHERE prixUnitaire > ANY (SELECT prixUnitaire FROM Produit);
-- Résultat : 11, 12, 13, 14, 15 (tous sauf l'Échantillon à 0,99 € ;
-- la Pochette au prix inconnu est écartée)
```

| Écriture | Se lit | Équivaut à |
| --- | --- | --- |
| `x = ANY (liste)` | égal à au moins un | `x IN (liste)` |
| `x > ANY (liste)` | supérieur à au moins un | `x > MIN(liste)` |
| `x < ANY (liste)` | inférieur à au moins un | `x < MAX(liste)` |
| `x <> ANY (liste)` | différent d'au moins un | presque toujours vrai : rarement utile |

Attention au dernier : différent d'**au moins un** n'est pas différent de **tous**. C'est `ALL` qu'il faut pour ça.

## 3. `ALL` : toutes les valeurs conviennent

```sql
WHERE champ operateur ALL (SELECT champ2 FROM ...);
```

La ligne n'est gardée que si la comparaison est vraie pour **toutes** les valeurs renvoyées.

```sql
-- Le(s) produit(s) le(s) moins cher(s) : inférieur ou égal à tous les prix
SELECT id, libelle, prixUnitaire
FROM Produit
WHERE prixUnitaire <= ALL (
    SELECT prixUnitaire FROM Produit
    WHERE prixUnitaire IS NOT NULL   -- indispensable, voir section 5
);
-- Résultat : 17 Échantillon mystère (0,99 €)

-- Symétrique : le plus cher, >= ALL  <=>  >= MAX
-- Résultat : 15 Carnet cuir (18,90 €)
```

| Écriture | Se lit | Équivaut à |
| --- | --- | --- |
| `x <= ALL (liste)` | inférieur ou égal à tous | `x <= MIN(liste)` |
| `x >= ALL (liste)` | supérieur ou égal à tous | `x >= MAX(liste)` |
| `x <> ALL (liste)` | différent de tous | `x NOT IN (liste)` |

Le `IS NOT NULL` ci-dessus n'est pas décoratif : sans lui, cette requête renvoie **zéro ligne**. Section 5 explique pourquoi — c'est LE piège de cette note.

## 4. Sous-requête scalaire : une seule valeur

Quand la sous-requête renvoie **une seule valeur** (une ligne, une colonne), on compare directement, sans `ANY` ni `ALL` :

```sql
-- Produits du même fournisseur que le Cahier A5 (produit 11)
SELECT id, libelle
FROM Produit
WHERE idFournisseur = (
    SELECT idFournisseur FROM Produit WHERE id = 11
);
-- La sous-requête vaut 101. Résultat : 11 Cahier A5, 12 Stylo gel

-- Produits plus chers que la moyenne (moyenne ≈ 5,75 €, NULL ignoré)
SELECT id, libelle, prixUnitaire
FROM Produit
WHERE prixUnitaire > (SELECT AVG(prixUnitaire) FROM Produit);
-- Résultat : 13 Classeur (6,20 €), 15 Carnet cuir (18,90 €)
```

Un agrégat sans `GROUP BY` (`MIN`, `MAX`, `AVG`, `COUNT`…) renvoie toujours exactement une ligne : c'est la fabrique à scalaires. En revanche, si la sous-requête scalaire renvoie plusieurs lignes, Oracle refuse (erreur « sous-requête ramenant plus d'une ligne ») ; si elle n'en renvoie aucune, la comparaison se fait contre `NULL` et ne garde rien.

### Et dans le `HAVING` ?

Même principe, mais le filtre porte sur les groupes (note 13) :

```sql
-- Fournisseurs dont le prix moyen dépasse le prix moyen global
SELECT idFournisseur, AVG(prixUnitaire) AS prixMoyen
FROM Produit
WHERE idFournisseur IS NOT NULL
GROUP BY idFournisseur
HAVING AVG(prixUnitaire) > (SELECT AVG(prixUnitaire) FROM Produit);
-- Moyennes : 101 -> 3,15 € ; 102 -> 4,15 € ; 103 -> 18,90 € ; global ≈ 5,75 €
-- Résultat : 103 seulement
```

## 5. Le piège `NULL` : `ALL` et `NOT IN` rendent du vide

Rappel de la logique à trois valeurs (note 10) : `1 < 0` est faux, `1 < 7` est vrai, `1 < NULL` est **inconnu**. Or `ALL` exige que la comparaison soit **vraie pour toutes** les valeurs. Un seul `NULL` dans la liste, et « vrai pour toutes » devient impossible : au mieux inconnu, jamais vrai.

Concrètement, sans le `IS NOT NULL` de la section 3, la liste des prix contient le prix inconnu de la Pochette : pour l'Échantillon, `0,99 <= NULL` est inconnu, donc il est écarté — comme tous les autres. Résultat : aucune ligne, sans le moindre message d'erreur.

Le même piège frappe `NOT IN` (c'est `<> ALL`) dès que la liste contient un `NULL` :

```sql
-- Fournisseurs ne fournissant aucun produit à moins de 2 €
-- Produits < 2 € : Stylo gel (four. 101) et Échantillon (four. NULL)
SELECT id, raisonSociale
FROM Fournisseur
WHERE id NOT IN (
    SELECT idFournisseur FROM Produit WHERE prixUnitaire < 2
);
-- Liste comparée : {101, NULL}. Pour 102 : 102 <> 101 vrai,
-- mais 102 <> NULL inconnu -> ligne écartée. Résultat : AUCUNE ligne,
-- alors qu'on attendait 102 et 103 !
```

Deux corrections, au choix :

```sql
-- Correction 1 : chasser le NULL de la liste
WHERE id NOT IN (
    SELECT idFournisseur FROM Produit
    WHERE prixUnitaire < 2 AND idFournisseur IS NOT NULL
);
-- Résultat : 102 Nord Bureautique, 103 Maison Céladon

-- Correction 2 : NOT EXISTS corrélé (section 6), insensible au piège
WHERE NOT EXISTS (
    SELECT * FROM Produit P
    WHERE P.idFournisseur = Fournisseur.id AND P.prixUnitaire < 2
);
```

> [!tip]
> **Réflexe** : dès que tu écris `ALL` ou `NOT IN` sur une colonne qui peut contenir `NULL`, ajoute `IS NOT NULL` dans la sous-requête — ou écris `NOT EXISTS`, qui ne compare aucune valeur et ne peut pas tomber dans le piège.

## 6. `EXISTS` : tester l'existence, pas comparer des valeurs

> [!note]
> **Définition.** `WHERE EXISTS (sous-requête)` garde la ligne si la sous-requête renvoie **au moins une ligne** ; `WHERE NOT EXISTS (...)` la garde si elle n'en renvoie **aucune**. Le contenu des colonnes du `SELECT` interne est ignoré, on écrit `SELECT *` par convention.

`EXISTS` est presque toujours **corrélé** : la sous-requête parle de la ligne courante de la requête principale, via un alias. « Les clients ayant passé au moins une commande » :

```sql
SELECT C.nom, C.prenom
FROM Client C
WHERE EXISTS (
    SELECT * FROM Commander Co
    WHERE Co.idClient = C.id
);
```

Et le complémentaire, « les produits jamais commandés » — avec nos données, la Pochette transparente (16) et l'Échantillon mystère (17) :

```sql
SELECT P.id, P.libelle
FROM Produit P
WHERE NOT EXISTS (
    SELECT * FROM Commander Co
    WHERE Co.idProduit = P.id
);
```

L'exemple canonique de sous-requête corrélée : **le produit le moins cher de chaque fournisseur**. Pour chaque produit, on demande s'il existe un produit du même fournisseur strictement moins cher ; si non, c'est le minimum de sa catégorie :

```sql
SELECT P.idFournisseur, P.id, P.libelle, P.prixUnitaire
FROM Produit P
WHERE P.prixUnitaire IS NOT NULL
  AND NOT EXISTS (
    SELECT * FROM Produit P2
    WHERE P2.idFournisseur = P.idFournisseur
      AND P2.prixUnitaire < P.prixUnitaire
  );
-- (101, 12, Stylo gel, 1.80), (102, 14, Règle 30 cm, 2.10),
-- (103, 15, Carnet cuir, 18.90)
```

Note le `P.prixUnitaire IS NOT NULL` : sans lui, la Pochette (prix inconnu) passerait le `NOT EXISTS`, car aucune comparaison `P2.prixUnitaire < NULL` n'est vraie. Même famille de piège qu'à la section 5.

## 7. Une même question, trois écritures

« Les produits dont le fournisseur est à Lyon » (réponse : Cahier A5 et Stylo gel) s'écrit des trois façons :

```sql
-- 1. Jointure : indispensable si on veut afficher la raison sociale
SELECT P.id, P.libelle
FROM Produit P
JOIN Fournisseur F ON P.idFournisseur = F.id
WHERE F.ville = 'Lyon';

-- 2. Sous-requête indépendante : la liste des fournisseurs lyonnais
SELECT id, libelle
FROM Produit
WHERE idFournisseur IN (
    SELECT id FROM Fournisseur WHERE ville = 'Lyon'
);

-- 3. EXISTS corrélé : « il existe un fournisseur lyonnais pour ce produit »
SELECT P.id, P.libelle
FROM Produit P
WHERE EXISTS (
    SELECT * FROM Fournisseur F
    WHERE F.id = P.idFournisseur AND F.ville = 'Lyon'
);
```

| Écriture | Quand la préférer |
| --- | --- |
| Jointure | Il faut afficher des champs des deux tables |
| `IN` / `= ANY` | La condition est « appartenir à une liste calculée » |
| `EXISTS` / `NOT EXISTS` | La condition est « il existe / il n'existe pas de ligne liée », surtout en négatif |
| `ALL` | Comparaison à toutes les valeurs (minimum, maximum), en chassant les `NULL` |

En pratique, le SGBD optimise souvent ces formes les unes vers les autres ; le choix est d'abord une question de lisibilité — et en contrôle, on demande fréquemment plusieurs écritures de la même requête.

## 8. Exercices corrigés

**a. Les produits plus chers que le Stylo gel (id 12), en sous-requête scalaire.**

```sql
SELECT id, libelle, prixUnitaire
FROM Produit
WHERE prixUnitaire > (
    SELECT prixUnitaire FROM Produit WHERE id = 12
);
-- Cahier A5, Classeur, Règle 30 cm, Carnet cuir
-- (la Pochette, prix NULL, est exclue : comparaison inconnue)
```

**b. Les clients ayant commandé le Cahier A5 (id 11), avec `EXISTS`, puis avec `IN`.**

```sql
SELECT C.nom, C.prenom
FROM Client C
WHERE EXISTS (
    SELECT * FROM Commander Co
    WHERE Co.idClient = C.id AND Co.idProduit = 11
);
-- Martin Léa, Martin Sofia

SELECT nom, prenom
FROM Client
WHERE id IN (
    SELECT idClient FROM Commander WHERE idProduit = 11
);
```

**c. Les fournisseurs ne fournissant aucun produit, avec `NOT EXISTS`.** Avec nos données, aucun : les trois fournisseurs fournissent au moins un produit. La requête reste la bonne façon de poser la question, là où `NOT IN` tomberait dans le piège `NULL` de l'Échantillon mystère.

```sql
SELECT F.id, F.raisonSociale
FROM Fournisseur F
WHERE NOT EXISTS (
    SELECT * FROM Produit P
    WHERE P.idFournisseur = F.id
);
-- aucune ligne
```

**d. Le produit le plus cher de chaque fournisseur, avec `ALL` corrigé.**

```sql
SELECT P.idFournisseur, P.id, P.libelle, P.prixUnitaire
FROM Produit P
WHERE P.prixUnitaire >= ALL (
    SELECT P2.prixUnitaire
    FROM Produit P2
    WHERE P2.idFournisseur = P.idFournisseur
      AND P2.prixUnitaire IS NOT NULL
);
-- (101, 11, Cahier A5, 4.50), (102, 13, Classeur, 6.20),
-- (103, 15, Carnet cuir, 18.90)
```

> [!tip]
> **À toi de jouer** : 9 questions (ANY/ALL, piège NULL de NOT IN, EXISTS corrélé, trois écritures d'une même question), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=nVjdThtHFH6VU99gqq2FTUiBlEbEISqtY1IDTSOE5MnumAxd75r9saAIKepdrvsCvaritG_Qu-yb8CT9zszsn20SlBu0y8yeOfOd73znHF83po3tttNIGtuNQbu1tkG3b_-kwzCNv4nkRZp9SGRMu_1XDu32eiQT2vt1__DosOE0FL54nn0YSzqXKXkr8lKOJ76ki1SSLygIE0nNkfIpCtMzqd9j2qTsL2q3V2mbRmEaBSqOZRrF1F5r024ifSUj6qVjlb2P8HXvKgxWHSx2qB9GHj1JIynSRPERzZ7yfalX1-m5UHEYUDeb-cLDQ7MvAhy3So9oEoVeqhIc0aaueMMH7G5Q84GzsUa3f_zraD9a7ADb6tBhcuWHdCZ9aradTbvHrq5T1xfaY2o-dDrFYocXH9Age38GANbXyB1Ts-O06xs2cH4UAEI3VTDQ3nS2ig3rvOEhvQjdNzIBcEkkgngiIolrUHMSqUvqH_d6ha1vKXvnvsElAQLuO76KEwPZmrO1ZYzGsFAFebWFoHmN7ZPrhmhsJ1EqnYZEDH-JhEI4hjsc5iHF6ixQIyXp4z-Uzc6EzxETKY1DBXtpIMlDHKfC13GDg9PwKpvhXx__c8hdkXFC8lK4iRzDdxru94ct2ncV-djiyfTSfKJ4kf9VDQ-gaXdghHd5adV3zQ_4wYTgazD34jYefsNDMsLDBR6GyntW-UZfiJqHe7297hEpj54NDp5TdcfLH_YGezRlImH3CltfWR0S3yGbXaSKbwk_cfCc6f3-F9hlxyPgb_KscXrj6Egg-TgMw-8N_jsUp5NsFik2VIceYKlLh0Bwt7qJd6hAjVOQrgy_v7KUIZx5FcyZ8kxszV_Gf6NFPVHysKTeqoZFXro-iMMJ7oZjENQkXjZLcBKpwA2DgNdhas6BQFNj_m6uvVUR1I4N6tjFQ8ho1T9JoEyWOHCsCYDH4pLvvor9dVD0DouMRU1_HYt0BBNNyINBFneN8HaHgfBKBpw5ajTCGvPBQ35W3WicWv7xy3GgEqGQijqeBU1qS5owL0wUwLczEcFkLRvgLeeHcQHA3b79-5Ps2WUkYQPJKznCICOuJVgorc2FmImpdIsjhhziId8Mu4rowwuYO-7_1D942XfoXIzxKR0NjvcsnsPvkGT8oYmu3RCLRMUjoZIWdcMokm6icN42ifMwTaC_Q5MfNUj2D6l_cKSZBjdYuuBIXC1DDsFI-DrR0iH8EOpzB8fLNNCap3m1vsCrniy13slRYkBKUmBrFVi8HpVxt5EybCpBw6ZjfCBxb8TgIBKuLwuCWDJ8XWOAlYsaHAbX-7DHCr1bAO1YcC7SFZtcOnNthLcpymZx6iciocfLKbVQGuYjkUs4XUOWHR2zG52KZe1czP8iOIt1Cdhpie_gLP57-w49AgSf3Z7CBQc5DlrlS3yeXiuIabjI_EG5sVycCFQp9p9dETYzjLK7IkpQslCXPDk2uYIK3KLhV5bN2A4a6N7Gy2YjtBwFjx4sKTqaubWSUC0Gnw01daABE5kmtpoiQ36H0oTW5zyaRiHmuqaOFm10QNhYLHF-WGU1p0I3DamR38CQywP-5Yo0xgVZ58y2-cjcUbDWDDn2AlMNWPgBV01BfBWDJkZtgLRTBieSnpzqFB4p8Rrfwf-cTuV1WrTrQykCCMlUiy3fKI5VTnPWOG3SdKND_X80f9nMQRECArFi23xJCBy6yTNZRHBjQQl267o0V-o_K0wwM-DWV7hsI78obq67H9aQ3P5TOLvf7x7lhoCaoQy2RyieaiJ8FhlUIBQg1ufhweDp3oCevIJXw1xGfk4ldxZlyjOCHvtVZOgEaLjZzNP9YwHaHQl_ctKwXf2pc9IoYcVuvORLOFz3KTnktmrlqYXgLOhEEZVSMmqdpPnyUT2Uxq7LV4TMcnLiAfTX7_riSHB9ZWuQBbqI7kMbXQweDCXD1QUN_ey9Jo2LCSOAaosrpi0IOhYBUhwENbG_vm7fQMvqOg0DvA0x6doE7raU19Wm0K91fbwhhSuzhi2Ehf24ckDnvgfkmrFDL_QBn-4f0bUtF2kGGkwGbqZpx-TBqo33aoMNGSimI-4RTSevv61ZjV3hs2zhQrpd5V0qwEzmQ08HRWnZrs5aPO8hr6uTVaeszN8u5CNGAe0wTxD4Xz4ZLC2_oAq3107ZtCCPfAhbrQ5jqEA6YhYFzKykcH2-JisPmKjXmmBLJHt-tLi31qM87PDEy9KnA3JnKzcSfmwLb1_3S0Wq4R6YZnE3XQUwabO8BpA2b2Uxn1p0wA25G8EFFiG05FMAyTJR9B_oGrSAQB0CzO4A1A1RpAPOMA7oWRAicYsQbc4XvV2tTdY9tlUxwNqvB8IFjTNyUecTkgPSiC7dDIRld3IH20_WnLbTsVrUwylJFCLTJpE0Pxro1lkby2mDul6VF72MvkCfxhUK8sRE07UY485cA17NkbKxsKMoWhek3TnwT_DLBMUrajwJUVOhhUB7yiXdlC0xGiluKLVGm_Y7Dl2FfCww3srTYJynwY-5XUso_DBT5ZqpD4Zkz1r1YZOrzvJq9iWDa2lsodxioENdq5hA86TnCmGt2PwsTSyt2vc2Y5MWv01YUJZHSvd5Jkb4XQKplNcPkxcAFY07f5eXxpgeI_jQDZ798LNGNpuE6CP0UFhj4enN_w)
