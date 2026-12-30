> [!note]
> **Version simple – l'essentiel en 3 minutes**
> La note 10 choisissait les lignes et les colonnes. Cette note rend le résultat **présentable** : `ORDER BY` trie les lignes, les opérateurs `+ - * /` et `||` calculent de nouvelles colonnes à partir des champs, `AS` donne un nom lisible à ces colonnes, et `DISTINCT` supprime les doublons du résultat. S'y ajoutent les dates Oracle : `SYSDATE` pour aujourd'hui, `TO_DATE` et `TO_CHAR` pour convertir entre texte et date.
>
> ```sql
> SELECT libelle, prixUnitaire * 1.20 AS prixTTC
> FROM Produit
> WHERE prixUnitaire IS NOT NULL
> ORDER BY prixUnitaire ASC;
> ```
>
> « Les produits au prix connu, du moins cher au plus cher, avec leur prix TTC calculé. » Sans `ORDER BY`, l'ordre des lignes renvoyées n'est **jamais garanti**.
>
> **Test rapide** : `SELECT nom || ' ' || prenom AS nomComplet FROM Client;` fabrique une colonne « Martin Léa », « Durand Hugo »… Si tu sais pourquoi on renomme cette colonne avec `AS`, tu as l'essentiel.

> [!warning]
> **Pièges à éviter**
> - Compter sur l'ordre d'affichage sans `ORDER BY` : le SGBD renvoie les lignes dans l'ordre qu'il veut, qui peut changer d'une exécution à l'autre.
> - Réutiliser un alias `AS` dans le `WHERE` : le `WHERE` est évalué avant le `SELECT`, l'alias n'existe pas encore. Il faut répéter le calcul.
> - Un calcul avec `NULL` donne `NULL` : prix inconnu, prix TTC inconnu. Et diviser par zéro provoque une erreur, pas un `NULL`.
> - Confondre `TO_DATE` (texte → date) et `TO_CHAR` (date → texte), ou donner un format qui ne correspond pas à la chaîne.
> - `DISTINCT` ne supprime pas les doublons « par colonne » : il déduplique les **lignes entières** du résultat.

---

## 1. Trier avec `ORDER BY`

```sql
SELECT ...
FROM NomTable
WHERE condition
ORDER BY champ1 ASC, champ2 DESC;
```

`ASC` trie en ordre croissant (c'est le défaut, on peut l'omettre), `DESC` en ordre décroissant. Avec plusieurs clés, la deuxième ne sert qu'à départager les égalités de la première, la troisième les égalités des deux premières, et ainsi de suite.

```sql
-- Clients par nom alphabétique ; les homonymes par prénom
SELECT nom, prenom
FROM Client
ORDER BY nom ASC, prenom ASC;
-- Durand Hugo, Leroy Inès, Martin Léa, Martin Sofia, Petit Noah

-- Produits du plus cher au moins cher
SELECT libelle, prixUnitaire
FROM Produit
ORDER BY prixUnitaire DESC;
```

Dans ce dernier tri, le produit au prix inconnu arrive **en premier** : Oracle considère `NULL` comme plus grand que toute valeur, donc premier en `DESC` et dernier en `ASC`. On peut forcer avec `ORDER BY prixUnitaire DESC NULLS LAST`. On peut aussi trier sur un champ qui n'est pas affiché, par exemple trier les libellés par prix sans montrer le prix.

## 2. Calculer de nouvelles colonnes

Dans le `SELECT`, on peut combiner les champs avec les opérateurs arithmétiques `+`, `-`, `*`, `/` (et les parenthèses), comme dans un tableur :

```sql
-- Prix TTC à 20 % de TVA, et prix d'un lot de 10
SELECT libelle,
       prixUnitaire * 1.20 AS prixTTC,
       prixUnitaire * 10   AS prixLotDe10
FROM Produit
WHERE prixUnitaire IS NOT NULL;
```

| libelle | prixTTC | prixLotDe10 |
| --- | --- | --- |
| Cahier A5 | 5,40 | 45,00 |
| Stylo gel | 2,16 | 18,00 |
| Classeur | 7,44 | 62,00 |
| Règle 30 cm | 2,52 | 21,00 |
| Carnet cuir | 22,68 | 189,00 |
| Échantillon mystère | 1,188 | 9,90 |

Le calcul peut aussi apparaître dans le `WHERE` : `WHERE prixUnitaire * 1.20 > 10` garde les produits dont le prix TTC dépasse 10 € (ici, le Carnet cuir). En revanche, un calcul ne modifie **rien** dans la table : il ne vit que dans le résultat de la requête. Pour changer les prix stockés, c'est `UPDATE` (note 9).

## 3. Concaténer des chaînes avec `||`

L'opérateur `||` colle des chaînes bout à bout, champs et constantes mélangés :

```sql
SELECT nom || ' ' || prenom AS nomComplet
FROM Client;
-- Martin Léa, Durand Hugo, Martin Sofia, Petit Noah, Leroy Inès

SELECT raisonSociale || ' (' || ville || ')' AS fournisseur
FROM Fournisseur;
-- Atelier Lumière (Lyon), Nord Bureautique (Lille), Maison Céladon (Nantes)
```

Particularité Oracle : concaténer avec `NULL` ne donne pas `NULL`, la valeur absente est traitée comme une chaîne vide. `'Prix : ' || prixUnitaire` sur le produit 16 donne donc « Prix : », là où un calcul arithmétique aurait donné `NULL`.

## 4. Renommer avec `AS`

Sans alias, une colonne calculée s'affiche sous son expression (`PRIXUNITAIRE*1.20`), illisible pour l'utilisateur. `AS nouveauNom` lui donne une étiquette, le temps de la requête :

```sql
SELECT libelle AS produit, prixUnitaire AS prixHT
FROM Produit;
```

L'alias ne change ni le champ dans la table, ni les autres requêtes. Deux limites à connaître : on ne peut pas l'utiliser dans le `WHERE` de la même requête (évalué avant, voir section 7), mais Oracle l'accepte dans le `ORDER BY` : `ORDER BY prixTTC DESC` fonctionne.

## 5. Les dates sous Oracle

Une colonne `DATE` stocke un jour (et une heure). L'unité de l'arithmétique des dates est le **jour** : ajouter ou soustraire un nombre décale d'autant de jours, et la différence de deux dates donne un nombre de jours.

| Outil | Rôle | Exemple |
| --- | --- | --- |
| `SYSDATE` | Date et heure courantes du serveur | `SELECT SYSDATE FROM DUAL;` |
| `date + n`, `date - n` | Décaler de n jours | `SYSDATE - 7` : il y a une semaine |
| `date1 - date2` | Nombre de jours entre les deux | `SYSDATE - dateCommande` : ancienneté en jours |
| `TO_DATE(texte, format)` | Convertir une chaîne en date | `TO_DATE('03/09/2026', 'DD/MM/YYYY')` |
| `TO_CHAR(date, format)` | Formater une date en chaîne | `TO_CHAR(dateCommande, 'DD/MM/YYYY')` |

`DUAL` est la table fictive d'Oracle, à une ligne, qui sert à évaluer une expression sans vraie table. Dans le format, `DD` est le jour sur deux chiffres, `MM` le mois, `YYYY` l'année sur quatre chiffres ; le format doit décrire **exactement** la chaîne fournie, séparateurs compris.

```sql
-- Commandes des 30 derniers jours
SELECT idClient, idProduit, dateCommande
FROM Commander
WHERE dateCommande >= SYSDATE - 30;

-- Commandes de septembre 2026, dates affichées au format français
SELECT idClient, idProduit,
       TO_CHAR(dateCommande, 'DD/MM/YYYY') AS jour
FROM Commander
WHERE dateCommande BETWEEN TO_DATE('01/09/2026', 'DD/MM/YYYY')
                       AND TO_DATE('30/09/2026', 'DD/MM/YYYY');

-- Ancienneté de chaque commande, en jours
SELECT idClient, idProduit, SYSDATE - dateCommande AS ancienneteJours
FROM Commander;
```

Comparer une date à une chaîne sans `TO_DATE` (`WHERE dateCommande > '01/09/2026'`) force Oracle à convertir tout seul, avec un format qui dépend des réglages de session : c'est le genre de requête qui marche sur un poste et casse sur un autre. Toujours convertir explicitement.

## 6. Éliminer les doublons avec `DISTINCT`

```sql
SELECT DISTINCT listeChamps
FROM NomTable
WHERE condition;
```

`DISTINCT` supprime les lignes **entièrement identiques** dans le résultat :

```sql
-- Quels fournisseurs ont au moins un produit ? (sans répétition)
SELECT DISTINCT idFournisseur
FROM Produit;
-- 101, 102, 103 et NULL (l'échantillon sans fournisseur)

-- Quels clients ont commandé au moins une fois ?
SELECT DISTINCT idClient
FROM Commander;
-- 1, 2, 3, 4, 5
```

Sans `DISTINCT`, la première requête renverrait 101 deux fois et 102 trois fois. Note que `NULL` compte comme une valeur : il apparaît une fois. Et `SELECT DISTINCT nom, prenom` ne déduplique que les couples identiques : les deux Martin restent, car leurs prénoms diffèrent.

## 7. L'ordre d'évaluation d'une requête

On écrit `SELECT ... FROM ... WHERE ... ORDER BY ...`, mais le SGBD ne traite pas les clauses dans cet ordre. Le modèle du cours, suffisant pour raisonner :

```mermaid
flowchart LR
    F["1. FROM<br>quelle table"] --> W["2. WHERE<br>quelles lignes"] --> O["3. ORDER BY<br>dans quel ordre"] --> S["4. SELECT<br>quelles colonnes, quels calculs"]
```

Ce modèle explique deux choses déjà rencontrées : le `WHERE` peut filtrer sur un champ qu'on n'affiche pas (la projection vient après), et l'alias défini dans le `SELECT` est inconnu du `WHERE`. `DISTINCT` agit sur les lignes produites par le `SELECT`. Les clauses `GROUP BY` et `HAVING` viendront s'insérer entre `WHERE` et `ORDER BY` dans la note 13.

> [!tip]
> **Construire une requête dans l'ordre d'évaluation.** D'abord la table (`FROM`), puis les lignes à garder (`WHERE`), puis le tri (`ORDER BY`), et seulement à la fin les colonnes et calculs à afficher (`SELECT`). Répondre dans cet ordre aux quatre questions évite la plupart des requêtes bancales.

## 8. Exercices corrigés

**a. Les produits au prix connu, affichés « libellé : prix € », du moins cher au plus cher.**

```sql
SELECT libelle || ' : ' || prixUnitaire || ' €' AS etiquette
FROM Produit
WHERE prixUnitaire IS NOT NULL
ORDER BY prixUnitaire ASC;
-- Échantillon mystère : 0.99 €, Stylo gel : 1.8 €, …
```

**b. Les commandes de plus de 2 exemplaires, triées par quantité décroissante puis par date croissante, avec la date au format français.**

```sql
SELECT idClient, idProduit,
       TO_CHAR(dateCommande, 'DD/MM/YYYY') AS jour,
       quantite
FROM Commander
WHERE quantite > 2
ORDER BY quantite DESC, dateCommande ASC;
-- (2, 12, 05/10/2026, 10), (1, 12, 03/09/2026, 5),
-- (5, 14, 05/10/2026, 4), (3, 11, 12/09/2026, 3)
```

**c. Les villes des fournisseurs, sans doublon, par ordre alphabétique.**

```sql
SELECT DISTINCT ville
FROM Fournisseur
ORDER BY ville ASC;
-- Lille, Lyon, Nantes
```

**d. Les commandes passées il y a plus de 60 jours, avec leur ancienneté en jours.**

```sql
SELECT idClient, idProduit, dateCommande,
       SYSDATE - dateCommande AS ancienneteJours
FROM Commander
WHERE dateCommande < SYSDATE - 60;
```

Le résultat dépend du jour d'exécution, c'est le principe de `SYSDATE` : la même requête renvoie plus de lignes au fil du temps.

> [!tip]
> **À toi de jouer** : 9 questions (tri multi-clés, `DISTINCT`, alias, concaténation, dates Oracle), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=hVbdbts2FH6VA904HbQ0Sddlcy6KzHbRAm7Txc6GIigmRqITdpTkUGTgIgmwd9gL7DLuRV9Cb7In2XdIyk7SeWuBWBLJ8_Od73yH18lV0t9NE5v0k-Pd7Z3n9Pcff9LUqJRyoXOnG5KW8rqc63ZZyso2VEhq2qWWuVV1laSJwtFJfoFlQTOlydTuXFKfBlphf0ova2cq1TTSmZTembpwCl8HdVmKqpCGto6MyDWfmLyfDA-no5SmR7-tHgavDo-fbMNPkfRPr723y128_o4HO8PDJR6GomooOzoejo7pp_dU1SUdTgYpqYKGo8kgS0kLBO4Wqr0rJeVIhirkIY2lS9dr_6KiXc6FseIcEWnZ0EVd1tWnUjbsWiR9a5xMEwlfvxihECwitkbBBM2EslT0xFltCmqcoQz-MzogmOVI2uW50NjotGQEU8pUkbHD3NTARVQ4vfLO7gwyDdVIPtymMee9mHOZx5yzyWg8Gkxp-Hoyff0WD6q4BzW9PD5608F9kJG4kjkQQPlqd6ZrwIW6uoqytyfjcYZ8Lh1wqSvLRePkTLtsnLbC0gs4rDmkwYXgXVdCswMHAGdIAPkEG3KRa4e9_7NtzpbZSbeCI9PaWcTGwGt1XknsBrjtUvLiia8U0AtrBKRgxCeWfPDFAYG5Ml87DseCe-QbI2A6W862BBd4WzzRJ9BXzGFftF_W8VHTw3fZ2FXoG4v07DExTyoSWgnA3i5nqlJUMFMRU6wemBnCyOZGLU4qZYUykr6h3e09UBge1WI6ZQLPpbPUfrZYRRTOKq3Qhmt7v74aHY9AK6AkqGw_w6aRlw4nPKeA0kzoJnL4pXCLwOHuHKfXLgGEg1FxxaR8EKXuhTyqnlyoBujN8SKrvDZym15rNAHCQ2Dzdml9C0X9eBzgRui-i9BBQnQEDxoB2bmDs34XiW-o6-vd21vq4f_19R6e5kaGjudVfwi19vwPGnSQBQBOT5ObG1Am_IA6DMW4VyNmIywzAOihB3Jh22UlWN8oihPDk93cAAg09TpNGEc98sC7sja5FG5jhs8fd_DPnqzALYvKR9_SfkZN7ZrO76r3xtAvxAidARc_kaB9-ohu5_74l6ULJON7ZyypciXyq6lw_gTCVKjIfhr8zGoDpiBvQHdmZGw3aUxoCCDAbYSdFrKHDkDVoRphMzxyj7Dz2Ig7HaYOTGZ2rjZ4BJGQD4HLeT9jv7YhwTSS2ae0EdvvHzdeFkfHFhvthk1KveHw6Zs3T9_jX-9JBpEBOwMEnX9ZcT3bLxw3kxh1sO0d0PRQMTO6fvpqJHQ-s7g1iEtn1coFHg7QSaq6kgatGD_xi98FjWKaxem3uVX2HxPpHYOKskRVhMajfR8oShaJ5gUw9WIfPvy37Kz5t4MHLOJvsPGQKB4pbvfIg72AC9QvqoAfP1F-ER1OrgYP-yIFJakqB5njN7juvmwE4YcOhPL-HQAMK-uivcNv0Qt6FvoY7M8DnZC75kGTa-Ea_DYMlmc3z5tO-wSD-TFcclYySC9oa65do5Bz42UAg1Q2TzqQMhYdhiaKHT9149m_dDeULOJ0upPups-iEh2ZgnsqBsp88uaAicMQiia7t5UlP9g2hAvW4YZVKWm2aR0IiXNwhC8q63nbUYefMF7vSf_GAvz4uOUma93CsF9dxh4wzN_GaK5Fjo7zblHu7v7ABJYlovUx8MQERTc1WxRIkKRRKDhsr6c72pnLROdo78KT3fIFI875lBmYr3xxa-Iid_8-hh0Btm5xfVPbaoSbBVcTGh9OGOXFXKsc2Plr6gOsPtz-Aw)
