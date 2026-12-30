> [!note]
> **Version simple – l'essentiel en 3 minutes**
> `SELECT` est la question qu'on pose à une table. Deux choix à faire : **quelles colonnes** afficher (la *projection*, après `SELECT`) et **quelles lignes** garder (la *restriction*, après `WHERE`). Imagine un tableur : la projection cache les colonnes qui ne t'intéressent pas, la restriction filtre les lignes, comme un filtre automatique.
>
> ```sql
> SELECT nom, prenom
> FROM Client
> WHERE nom = 'Martin';
> ```
>
> « Dans `Client`, garde les lignes dont le nom est Martin, et n'affiche que le nom et le prénom. » Résultat sur nos données : Léa Martin et Sofia Martin.
>
> **Test rapide** : `SELECT libelle FROM Produit WHERE prixUnitaire > 5;` affiche les libellés des produits à plus de 5 € : Classeur (6,20 €) et Carnet cuir (18,90 €). Le produit au prix inconnu n'apparaît pas : on ne sait pas s'il coûte plus de 5 €, donc il est écarté.

> [!warning]
> **Pièges à éviter**
> - `WHERE prixUnitaire = NULL` ne renvoie **jamais rien** : toute comparaison avec `NULL` est « inconnue ». Pour tester l'absence de valeur, c'est `IS NULL` (et `IS NOT NULL` pour le contraire).
> - `AND` est prioritaire sur `OR` : `A OR B AND C` se lit `A OR (B AND C)`. Sans parenthèses, on obtient souvent plus de lignes que prévu.
> - Les chaînes s'écrivent entre apostrophes simples, et une apostrophe dans la chaîne se **double** : `'Maison d''Art'`.
> - `=` compare, il n'affecte pas ; et « différent » s'écrit `<>` (ou `!=`), jamais `==`.
> - Une condition sur un champ `NULL` écarte la ligne, même avec `<>` : `prixUnitaire <> 4.50` ne garde pas le produit au prix inconnu.

---

## 1. Projection : choisir les colonnes

```sql
SELECT listeChamps
FROM NomTable;
```

La projection construit un tableau avec les seules colonnes demandées, dans l'ordre demandé. Toutes les lignes sont présentes, y compris les doublons éventuels (pour les éliminer, voir `DISTINCT` en note 11).

```sql
-- Tous les champs, toutes les lignes : l'étoile
SELECT *
FROM Fournisseur;

-- Deux colonnes seulement
SELECT raisonSociale, ville
FROM Fournisseur;

-- Une seule colonne : les villes des fournisseurs
SELECT ville
FROM Fournisseur;
```

Sur nos données, la dernière requête renvoie Lyon, Lille, Nantes. L'étoile `*` est pratique pour explorer une table, mais dans une vraie requête on nomme les champs : le résultat reste stable si la table gagne une colonne.

## 2. Restriction : choisir les lignes avec `WHERE`

```sql
SELECT listeChamps
FROM NomTable
WHERE condition;
```

Seules les lignes pour lesquelles la condition est **vraie** sont gardées. Si elle est fausse **ou inconnue** (à cause d'un `NULL`), la ligne est écartée : c'est la logique à trois valeurs de SQL (vrai / faux / inconnu).

La condition de base compare un champ à une valeur, ou deux champs entre eux :

| Opérateur | Signification | Exemple |
| --- | --- | --- |
| `=` | Égal | `ville = 'Lyon'` |
| `<>` ou `!=` | Différent | `ville <> 'Lyon'` |
| `<`, `<=`, `>`, `>=` | Comparaisons d'ordre | `prixUnitaire >= 5` |
| `IS NULL` / `IS NOT NULL` | Valeur absente / présente | `prixUnitaire IS NULL` |

Les comparaisons marchent aussi sur les chaînes (ordre alphabétique) et sur les dates (ordre chronologique) :

```sql
-- Produits à plus de 5 euros
SELECT libelle, prixUnitaire
FROM Produit
WHERE prixUnitaire > 5;

-- Produits dont le prix n'est pas encore connu
SELECT id, libelle
FROM Produit
WHERE prixUnitaire IS NULL;

-- Commandes de plus de 3 exemplaires
SELECT idClient, idProduit, quantite
FROM Commander
WHERE quantite > 3;
```

La deuxième requête renvoie le produit 16, la Pochette transparente. La troisième renvoie les commandes (1, 12, ×5), (2, 12, ×10) et (5, 14, ×4).

## 3. Combiner les conditions : `AND`, `OR`, `NOT`

| Opérateur | Vrai quand… | Exemple |
| --- | --- | --- |
| `A AND B` | A et B sont vraies toutes les deux | Produits du fournisseur 101 **et** à moins de 2 € |
| `A OR B` | Au moins une des deux est vraie | Fournisseurs de Lyon **ou** de Lille |
| `NOT A` | A est fausse | Fournisseurs **pas** à Lyon |

```sql
SELECT libelle, prixUnitaire
FROM Produit
WHERE idFournisseur = 101 AND prixUnitaire < 2;
-- Résultat : Stylo gel (1,80 €)

SELECT raisonSociale, ville
FROM Fournisseur
WHERE ville = 'Lyon' OR ville = 'Lille';
-- Résultat : Atelier Lumière, Nord Bureautique
```

**Priorités** : `NOT` d'abord, puis `AND`, puis `OR`. La requête suivante ne dit pas ce qu'on croit :

```sql
-- Lue comme : ville = 'Lyon' OR (ville = 'Lille' AND id > 200)
SELECT raisonSociale
FROM Fournisseur
WHERE ville = 'Lyon' OR ville = 'Lille' AND id > 200;
```

Elle renvoie Atelier Lumière (Lyon suffit), alors qu'on voulait peut-être « Lyon ou Lille, et dans les deux cas un identifiant supérieur à 200 ». La parade est simple : **parenthéser** dès qu'on mélange `AND` et `OR`.

```sql
SELECT raisonSociale
FROM Fournisseur
WHERE (ville = 'Lyon' OR ville = 'Lille') AND id > 200;
-- Résultat : aucune ligne, aucun identifiant ne dépasse 200
```

## 4. Trois opérateurs de confort : `LIKE`, `BETWEEN`, `IN`

### `LIKE` : chercher un motif dans une chaîne

| Motif | Signification | Exemple sur les libellés |
| --- | --- | --- |
| `'C%'` | Commence par C | Cahier A5, Classeur, Carnet cuir |
| `'%cuir'` | Se termine par cuir | Carnet cuir |
| `'%a%'` | Contient un a | Cahier A5, Classeur, Carnet cuir, Pochette transparente, Échantillon mystère |
| `'_a%'` | Deuxième lettre = a | Cahier A5, Carnet cuir |

`%` remplace n'importe quelle suite de caractères (y compris vide), `_` remplace **exactement un** caractère. La comparaison tient compte des majuscules : `'c%'` ne trouverait pas « Cahier ». `NOT LIKE` inverse le test.

```sql
SELECT libelle
FROM Produit
WHERE libelle LIKE 'C%';
```

### `BETWEEN` : dans un intervalle, bornes incluses

```sql
SELECT libelle, prixUnitaire
FROM Produit
WHERE prixUnitaire BETWEEN 2 AND 7;
-- Équivaut à prixUnitaire >= 2 AND prixUnitaire <= 7
-- Résultat : Cahier A5, Classeur, Règle 30 cm
```

### `IN` : dans une liste de valeurs

```sql
SELECT raisonSociale, ville
FROM Fournisseur
WHERE ville IN ('Lyon', 'Nantes');
-- Équivaut à ville = 'Lyon' OR ville = 'Nantes'
```

`NOT IN` et `NOT BETWEEN` existent aussi. Attention avec `NOT IN` si la liste peut contenir un `NULL` : le résultat devient inconnu pour toutes les lignes, piège classique dès qu'on écrira des sous-requêtes.

## 5. Chaînes, apostrophes et casse

- Une chaîne s'écrit entre apostrophes simples : `'Martin'`. Les guillemets doubles servent aux noms d'objets, pas aux valeurs.
- Une apostrophe à l'intérieur se double : `'Maison d''Art'`.
- La comparaison de chaînes est sensible à la casse et aux accents : `'martin'` ne trouve pas `'Martin'`, `'Lea'` ne trouve pas `'Léa'`.
- Un nombre ne prend pas d'apostrophes : `prixUnitaire > 5`, pas `> '5'` (Oracle convertirait, mais c'est une mauvaise habitude).

## 6. Exercices corrigés

**a. Les noms et prénoms des clients dont le nom commence par M.**

```sql
SELECT nom, prenom
FROM Client
WHERE nom LIKE 'M%';
-- Léa Martin, Sofia Martin
```

**b. Les produits (libellé, prix) du fournisseur 102 coûtant au plus 3 €, ou sans prix connu.**

Le « ou sans prix » impose un `OR` parenthésé, et le prix inconnu se teste par `IS NULL`, pas par la comparaison :

```sql
SELECT libelle, prixUnitaire
FROM Produit
WHERE idFournisseur = 102
  AND (prixUnitaire <= 3 OR prixUnitaire IS NULL);
-- Règle 30 cm (2,10 €), Pochette transparente (prix inconnu)
```

**c. Les commandes passées par les clients 1 et 2, en quantité d'au moins 5.**

```sql
SELECT idClient, idProduit, dateCommande, quantite
FROM Commander
WHERE idClient IN (1, 2) AND quantite >= 5;
-- (1, 12, 03/09/2026, 5) et (2, 12, 05/10/2026, 10)
```

**d. Les fournisseurs qui ne sont ni à Lyon ni à Lille.**

```sql
SELECT raisonSociale, ville
FROM Fournisseur
WHERE ville NOT IN ('Lyon', 'Lille');
-- Maison Céladon (Nantes)
```

> [!tip]
> **À toi de jouer** : 9 questions (`IS NULL`, `LIKE`, `BETWEEN`, priorité de `AND` sur `OR`, apostrophes), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=dVbdTuNGFH6VI0srJ5IVLbT0hxIqlg0qaoBuYLsXgNaDPYFpx3YyM46yQkh9h75A75Zspd5XvVu_SZ-k3xk7wQVyZ4_PnDnfOd_3jW-DWbC9EQUu2A5GG72XW_Tvb7_TSE7L6pOTllJJtlpomThV5GRVNtHSBlGgEH-a3FSLTNBYaTJFeS1pm_a1krmL6KAoTa6slaWJ6CdTpKXC6n6RZSJPpekhRRpsn9_6RNMNvP6KBzfGwxQP8bsfBqMBTYyav82VE8pI6tPx2-EwbtWTS0I1iPLpLVmR85uac3oRbI-FtjIKJBIeiHKO8lxROklJkU2EEcoCkpjJhOI6c-pTfv6TVJ7gsaTP_0T0i8gQSTPE9-hQ01iUjp6r7_C0LpAPN8BW9zO4vIsalJsNyixpUL4p293F0U3avMhoePjjgMKjF2FM3yO84IRDgMU3ywAymVcfRe4ISOgIEa2PuZM5fypzOqI8xNAKA9hF9Xc7zkpy0mTKhz7JkoZyLhIncY4DC9A9LZ0z-Pz08Evf7Zd1p-MXMRkJnohEtg6fllJrwMWgJLMqwQASV91zxk5WfcokzVQquxgSz_R5mGtb-8UaAk1L7OUTXw3O3g0Gx7RJe8evaSuma2FQhSitVf7AJrJaWMRIR1sNh5wpGwr9DAagurhJFTNLNLjAu32DrgqTSxtREkoLiqzO3u03x65WdvooYS2YLx_zhGXDY-C0GpzRgoecKq_JeI9ORvTKH7APdXgNCIP4m-reorYVfeJOHdptYrFeb-40u7u89FqiN2VyI6n6g1JToN5opazCcIsQte8xluCsNAYi90bxIXdiLhs6wFQ8HZA59pU3271WLHbEJ6MY_Wy69aiQHg1ycMQbUMqijVagFrb2j2d7t9X0Dp6kH7o30dU92o7hnQ6Gg_0zr7Db2427u7ZRUc2ZGbZKfN3E1044_FDkYUThkFfD7nfcIqA7Pw8ORidM_fPg8Di4BGaPlhdhJChSXbM9CXLiSqP6-BCMgaOiDB2KCcB4kUIjaDP3USv-BrgzoVGMXQvxqzVcf3CN94Jto2b4SkwwN7BHeKqq6h56qwXtZwOnEGsJ_74l6JYpYM-DiCPOnyAlCZ9Q5q2DJoX1XAWPSjVTDLJtDIVai_XrdVKoFolhIrEUbkT1Fxp4VBt6Gu4ZOBYTlttqmquMTt8MW1K4CNrhF4EXQ7hcu7jg1fD_i-Eza_VKTfjNumtDTLewzhQTSEjBimEK7LVgMYjA_XyccS36b5bos4cLQ1sqJtXCCMckIeRxzBhYJ0Zcg26ukbiGTJ2JLq3y0aZaTIocptBdNWJn1yPiy-vkrL7A-H1pcvzc7y8hnr-MNqLNJdexlTqpGo9RDmbSZZK30rCLPphlu9AecU5wQM496SfQOQiDcpfmCRBQpEbc-u58-1gHp4piL97abyDCRAtAxr26Kgo11mrhlU4t9T7UzSrvxqDVFAzlGx6qbCLroJ3dJsoX9JxOvEc2fxJggFVe9yBoXi2uhfdq1mPIb5pt1Fd5hf8lL8tlHxPZoz3-KeGJ1umQZXnHyDnuHJxX38rN_8xYVB-RPUGQZtt56h2Xd_8B)
