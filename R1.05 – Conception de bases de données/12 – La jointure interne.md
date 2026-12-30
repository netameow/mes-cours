> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Un produit ne connaît que le **numéro** de son fournisseur, pas son nom ni sa ville. La **jointure** recolle les morceaux le temps d'une requête, en suivant ce numéro comme un ticket de vestiaire : `Produit.idFournisseur` désigne la ligne de `Fournisseur` dont `id` porte le même numéro.
>
> ```sql
> SELECT P.libelle, F.raisonSociale, F.ville
> FROM Produit P
> JOIN Fournisseur F ON P.idFournisseur = F.id;
> ```
>
> Le `ON` dit **comment apparier** les lignes : clé étrangère d'un côté, clé primaire de l'autre.
>
> **Test rapide** : **6 lignes**, pas 7. L'Échantillon mystère (`idFournisseur` à `NULL`) ne désigne aucun vestiaire : la jointure **interne** le laisse de côté. La Pochette y est, malgré son prix inconnu : son fournisseur (102) est connu.

> [!warning]
> **Pièges à éviter**
> - Oublier le `ON` : chaque produit se combine avec **chaque** fournisseur, 7 × 3 = 21 lignes presque toutes fausses (**produit cartésien**).
> - La jointure interne **exclut** toute ligne sans correspondance des deux côtés, y compris quand la clé étrangère vaut `NULL` : `NULL = id` n'est jamais vrai.
> - `SELECT id` après une jointure `Produit`–`Fournisseur` est **ambigu** : les deux tables ont un champ `id`. Il faut préfixer : `P.id` ou `F.id`.
> - Égaler les deux clés primaires (`ON P.id = F.id`) ne relie rien : aucun id produit (11 à 17) n'égale un id fournisseur (101 à 103), résultat vide.
> - **Une ligne par correspondance** : un client ayant commandé deux fois apparaît deux fois ; pour une liste sans répétition, `DISTINCT`.

---

## 1. Pourquoi les données sont-elles éclatées ?

Pourquoi ne pas écrire raison sociale et ville dans chaque produit ? « Nord Bureautique, Lille » serait recopié sur trois produits : au déménagement, trois lignes à corriger, un oubli et les données se contredisent. C'est la **redondance** évitée par l'éclatement : chaque fait stocké **une seule fois**, les autres tables gardent un numéro qui le désigne.

Le prix de ce rangement : aucune table seule ne suffit. « Quels produits viennent de Lyon ? » demande libellé (`Produit`) **et** ville (`Fournisseur`). La jointure construit ce tableau regroupé, le temps de la requête, sans rien modifier.

## 2. Le principe : apparier clé étrangère et clé primaire

> [!note]
> **Définition.** La **jointure interne** associe chaque ligne d'une table aux lignes de l'autre **dont le champ d'appariement porte la même valeur** — typiquement **clé étrangère** contre **clé primaire**. Résultat : une table dont les champs sont l'union des deux, les lignes les paires qui se correspondent. Sans partenaire, pas de ligne.

`Produit`–`Fournisseur`, appariés par `idFournisseur = id` :

| Produit | idFournisseur | Fournisseur apparié |
| --- | --- | --- |
| Cahier A5 | 101 | Atelier Lumière (Lyon) |
| Stylo gel | 101 | Atelier Lumière (Lyon) |
| Classeur | 102 | Nord Bureautique (Lille) |
| Règle 30 cm | 102 | Nord Bureautique (Lille) |
| Carnet cuir | 103 | Maison Céladon (Nantes) |
| Pochette transparente | 102 | Nord Bureautique (Lille) |
| Échantillon mystère | `NULL` | **aucun : ligne exclue** |

Un fournisseur peut être apparié plusieurs fois : rien n'est dédupliqué. L'exclusion est **symétrique** : un fournisseur sans produit disparaîtrait aussi ; dans `Commander`–`Produit`, la Pochette jamais commandée est absente. Garder ces lignes demanderait une jointure externe, hors programme.

## 3. Syntaxe : `JOIN ... ON` et alias de tables

```sql
SELECT ...
FROM NomTable1 T1
JOIN NomTable2 T2 ON T1.cleEtrangere = T2.clePrimaire
WHERE ...
ORDER BY ...;
```

`T1`, `T2` sont des **alias**, surnoms des tables pour la requête. Ils **préfixent** les champs (`P.libelle`, `F.ville`) : obligatoire si un nom existe dans plusieurs tables (`id` !), recommandé partout pour voir d'où vient chaque champ.

```sql
-- Les produits avec leur fournisseur, triés par libellé
SELECT P.id, P.libelle, F.raisonSociale
FROM Produit P
JOIN Fournisseur F ON P.idFournisseur = F.id
ORDER BY P.libelle;
-- 6 lignes : Cahier A5 / Atelier Lumière, Carnet cuir / Maison Céladon, …
```

On commence en pratique par la table portant la clé étrangère : chaque ligne de départ produit **au maximum une** ligne de résultat (« chaque produit, enrichi de son fournisseur »). `WHERE` et `ORDER BY` suivent comme aux notes 10 et 11 : le `ON` apparie, le `WHERE` filtre les paires.

Ainsi, ajouter `WHERE F.ville = 'Lyon'` à la requête précédente ne garde que le Cahier A5 et le Stylo gel.

## 4. Jointure, filtre et calcul : le coût d'une commande

Quantité dans `Commander`, prix dans `Produit` : le coût `quantite * prixUnitaire` n'existe qu'après jointure :

```sql
SELECT Co.idClient, Co.idProduit, Co.dateCommande,
       Co.quantite * P.prixUnitaire AS cout
FROM Commander Co
JOIN Produit P ON Co.idProduit = P.id
ORDER BY Co.dateCommande;
```

Résultats, dans l'ordre des dates : 9,00 € ; 9,00 € ; 6,20 € ; 13,50 € ; 18,90 € ; 18,00 € ; 8,40 €.

Les 7 commandes apparaissent : la clé étrangère garantit que chacune référence un produit existant. Un filtre peut porter sur un champ de n'importe quelle table jointe :

```sql
-- Les commandes dont le coût dépasse 10 euros
SELECT Co.idClient, P.libelle, Co.quantite * P.prixUnitaire AS cout
FROM Commander Co
JOIN Produit P ON Co.idProduit = P.id
WHERE Co.quantite * P.prixUnitaire > 10;
-- client 3 : 3 Cahiers (13,50 €) ; client 4 : Carnet cuir (18,90 €) ;
-- client 2 : 10 Stylos gel (18,00 €)
```

On répète le calcul dans le `WHERE`, l'alias `cout` y étant inconnu (note 11). Une commande de Pochette, au prix inconnu, aurait un coût `NULL`, écarté par le filtre sans erreur.

## 5. Enchaîner plusieurs jointures

Le résultat d'une jointure est une table, joignable à une troisième puis une quatrième, chaque `JOIN` avec son `ON`. Raconter une commande en entier traverse les quatre tables :

```sql
SELECT C.nom, C.prenom, P.libelle, Co.quantite,
       Co.dateCommande, F.raisonSociale
FROM Commander Co
JOIN Client C      ON Co.idClient = C.id
JOIN Produit P     ON Co.idProduit = P.id
JOIN Fournisseur F ON P.idFournisseur = F.id
ORDER BY Co.dateCommande, C.nom;
-- 7 lignes, une par commande, de Léa Martin / Cahier A5 à Inès Leroy / Règle
```

Méthode : repérer **champs à afficher** et **restrictions** avec leur table ; en déduire les **tables nécessaires**, ponts compris (de `Client` à `Produit`, via `Commander`) ; un `JOIN ... ON` par lien, depuis la table centrale, puis `WHERE`, `ORDER BY`.

Chaque maillon doit trouver sa correspondance : une commande d'Échantillon disparaîtrait au dernier `JOIN`. Ici les 7 commandes traversent la chaîne ; Pochette et Échantillon, jamais commandés, en sont absents.

## 6. Doublons et `DISTINCT`

« Quels clients ont commandé un produit du fournisseur 101 ? » donne quatre lignes, pas trois :

```sql
SELECT C.nom, C.prenom, P.libelle
FROM Commander Co
JOIN Client C  ON Co.idClient = C.id
JOIN Produit P ON Co.idProduit = P.id
WHERE P.idFournisseur = 101;
-- Martin Léa / Cahier A5, Martin Léa / Stylo gel,
-- Martin Sofia / Cahier A5, Durand Hugo / Stylo gel
```

Léa apparaît deux fois : deux lignes de commande, c'est le grain du résultat. Pour une liste de clients, projeter moins et dédupliquer (`DISTINCT`, note 11) :

```sql
SELECT DISTINCT C.nom, C.prenom
FROM Commander Co
JOIN Client C  ON Co.idClient = C.id
JOIN Produit P ON Co.idProduit = P.id
WHERE P.idFournisseur = 101;
-- Martin Léa, Martin Sofia, Durand Hugo : 3 clients
```

Vigilances : `DISTINCT` déduplique les lignes **entières** (avec `P.libelle`, les deux lignes de Léa resteraient), et le seul nom fusionnerait Léa et Sofia Martin. Projeter ce que demande la question, puis `DISTINCT` si besoin.

## 7. Exercices corrigés

**a. Les produits (identifiant, libellé) commandés le 3 septembre 2026.**

```sql
SELECT P.id, P.libelle
FROM Commander Co
JOIN Produit P ON Co.idProduit = P.id
WHERE Co.dateCommande = TO_DATE('03/09/2026', 'DD/MM/YYYY');
-- Cahier A5, Stylo gel
```

**b. Nom et prénom des clients ayant acheté un produit de plus de 5 €, sans répétition.**

```sql
SELECT DISTINCT C.nom, C.prenom
FROM Commander Co
JOIN Client C  ON Co.idClient = C.id
JOIN Produit P ON Co.idProduit = P.id
WHERE P.prixUnitaire > 5;
-- Durand Hugo (Classeur), Petit Noah (Carnet cuir)
```

**c. Les produits (libellé, prix) fournis depuis Lille, prix inconnu compris.**

```sql
SELECT P.libelle, P.prixUnitaire
FROM Produit P
JOIN Fournisseur F ON P.idFournisseur = F.id
WHERE F.ville = 'Lille';
-- Classeur (6,20 €), Règle 30 cm (2,10 €), Pochette transparente (NULL)
```

**d. Fournisseurs dont un produit a été commandé en octobre 2026, sans répétition.**

```sql
SELECT DISTINCT F.raisonSociale
FROM Commander Co
JOIN Produit P     ON Co.idProduit = P.id
JOIN Fournisseur F ON P.idFournisseur = F.id
WHERE Co.dateCommande >= TO_DATE('01/10/2026', 'DD/MM/YYYY');
-- Maison Céladon, Atelier Lumière, Nord Bureautique : les trois
```

> [!tip]
> **À toi de jouer** : 9 questions (ligne sans correspondance, `ON` oublié, champ ambigu, doublons, coût calculé), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=fVhNcxtFEP0rXeIQWbVRJJmEYCpFgUMgKWEbTLi4UrXj1UiesB_y7ozLLleqKG6cOXDlGAHFKTdu7D_JL-F1z-xqJSMOllaz89H9-vXrHt_2rnoH46hnewe9b8fD0UN6_-MvNFX0ujC5daUmfOky172oZzDnNLmoV5miAzpMjc5t38wiyossomWp8b0X0bPClbmpKu1KeVsqUxX5aZEYleqIrkyaakw7KYuZM36D1JxrjPIm5vplbqwyJX59YGadzbDmsMgylc902ccrb4DMCntFNFNWN5MiunQqt8bqvSG90I5m9_S1zpapppmuYLTF58dU_0bjCfx5SIlsWFF_VuSWpvVKkbZ0WsyNoq9VaU0OE_ZpvjYJc8ejMX1mNZaWNHWZqd-W-sH0psgjGo8mdFSUM_ocOCpnzaXDK3af3-1jTwaGDutVqnDkgyNYqyuc8RFwEIcaW1JFJ0Vyoa3VZEuVV0sFtPFDOYGMjl5Op2xseq_-Oblgr9MUW2c3lWWDqMKaruFySBKAqoAHVXppdXZe6vtFYgt802Q0eTRE2Ge9g7PbnuodzFVa6ainQYMjbH5AOr9Dk4hcrhHPBT7l0KQoS10ti3ym8gTIG7Zd1X_ZIcVi9RMys5jye7qy9FplwISuQBnEssiTnQ7xbH2dpI76j_xxFVWu7ECHoH-pSnCFUrxrptw1KaJEzgYtyvpdIEfjVoVDxC9E4qJAvLH7olRZBocTs8fwcFa8HuPhBzzYOR4u8fAS_rfYDAYBncEAmFmMxIGxMQct7pA8pgUbvctvQQUrNhIjpiuwy8MZR6SudCJR8IlHlc88JrqfwlaXCKpP-N6rN5GEFyrAoT3OqV4teAFYl6T1Cj-ZcwvBfcaEE9OpH58MN-3Y82c368BMhNMv6nAPC59hYYwA1T_zQSXgwACYIOOkKjZZw3wrwQixu3QGNGH3lUtcjmHwL4NxmNoGYhICkSV4KNjJ-PiIOtt37cWU5m1nuLGjfRvUScY3xKy7QbvqlSfAN07WJGCZsQZhQFBbQpSsF4T4QhFaPBGfwQCbgyRdtD7972hNfLQON_dgIiOtz00O_CUY4ZDujgfIkvpXKNkTmowDuqLfFc-0hWNhVOdIJ6A_pMMmPaqbbGnrd-B-kiJGLGfQVEQCGMRUuPPU1Ks2Evt3IjEe4ekj_E04XfYbpEA4AUbytCN9LGcY2RJcQORzOOAKtOT4fgNBAqWuVxXIAYKhFpwzTTijPIuKc_Alt_cRkR3I2tIFlfse0QZa_5OszEYAxgrqrpF0DHe25PyMh_Q8pTkn5rKsV3NzDZ5D-pDZKjWqkn2F7oXDpvJUac71RKdg-qUD1elKY72azw3Ef03yD7fV5ilDEp9-Mf3i8DvIKT379vjrpsDSCb04fn7ULcv0jHbTHtVYqBncEEopoLhw7P5xqRJWSj13lShEqS9d_bvVO0RlFGgK9jBWApOvs1x2zHxer6SSMR5ScftNVWLV2F-Xpb11Le6jXq_HUUeC40-fn373_AgPnX4kFg55TQ3M5gFvB0cDP5LCoSkI5kDkYOcnFHd349C4VCbDb7Au9-qElLVFadvAPLzD-RNVouohmCalG1JbAPiuItrsNbhvMcIsRAFCxyIikCClwbBDdcG9xmd8VrO7RKJVF45YplLodlKi-9mYJyf5Y2HNEmmMXcWokB_AaR0BveO0FhxPjwKZv1C2EK1nKgrSrUFNoqOrbNhC__zRtlvqBmVuh4_0z9_Ubx3zHR8a1LYPxHOg-R72zq8KyGrwTjxdOrQTYUDAHaKRcuWlKwzTHKFtwViGvuQ-IiWAzAus3aERZ2c9Tip4dtY7xhc8ZJqf3uRWXWvObavOUz0myfWxz0AZmvihCWdgK2IQiylQZR1bgk--9K4rxz0xzuiMqXmnJD_ZrLYtGR8FMs7RQgSdAG7LtH6LA2Dhlkjc3o7fvNlSidvbCcZ218fdXcR4xCVmHD0eYfr4cTQa0fuf_hQ3E5UmSCbIx5xzyPeKooz8hP4FevkWadphNCcEyKMAADxF4KTpdeGiwGmY1O-g-qLzqun7O8WIq85WMRLbYBMGWvv4eT3MzVLD3a_coqCnDqDPYMmarPDz1N6kBTRGI-Nwlwjrh4QOIDRmzT2EBhsXHA424EykrfcwdLNvB_XudOFdoLjr017tJE-3-sQ-YjGaRHduJRBRJGd7xWhzIaLK8IVJiBf6So996CTpJaq_PPLRi_p3fPLBFesdS4PIQVtQuj0Qyp685KIpjHgAz_lcbrDawD3eLnVdO7tXoaYz3gR4ozFe3z0CT1pbmgp_p1Lu6pXPRtE45DwMgnP1X57EsnXc6lOM-HDp8FWnbW1a_lQoCnIj4IssCoBXfLjCvRygTtFa2LJwV1BD7uU7rRArWcABCzduC50uec2niAzMkCqM3k6U95PQcrUXQdiAphVfQBZH8iyZAhOghe2lqI3Ox01aZU1a7Q5PuNu1rnNdmu665WxPZhe377C8vk1FSZ1JKBwVVw5WlG61Awk77cT2Ym5jD7mrZYHjpZ2EbzTgRVtgcx9xONGJtSePr1H-eSerwApkCUPdlN3BIPcqD7cFdpRmtLZN-qCDrFxqlaVP0emCFUaaYQzjGlvhnwbbNH315l8)
