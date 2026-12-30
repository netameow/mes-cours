> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Une table créée par le LDD est une coquille vide. Le **LMD** (Langage de Manipulation des Données) la remplit et l'entretient : `INSERT INTO` ajoute des lignes, `UPDATE` modifie des lignes existantes, `DELETE FROM` en efface. Imagine un classeur : `CREATE TABLE` fabrique le classeur avec ses intercalaires, `INSERT` y glisse des fiches, `UPDATE` corrige une fiche au stylo, `DELETE` en retire.
>
> - Les contraintes de la note 8 surveillent chaque opération : clé primaire en double, clé étrangère vers une ligne inexistante, `CHECK` violé… l'opération est **refusée**.
> - **Ordre d'insertion** : les lignes référencées avant celles qui les référencent (fournisseurs et clients, puis produits, puis commandes). Pour effacer, c'est l'inverse.
> - `UPDATE` et `DELETE` sans `WHERE` touchent **toutes** les lignes : c'est l'accident classique.
>
> **Test rapide** : pour enregistrer une commande du client 1 pour le produit 11, il faut que le client 1 existe dans `Client` **et** le produit 11 dans `Produit`, sinon la clé étrangère refuse l'insertion. Si tu sais dans quel ordre peupler les quatre tables du fil rouge, tu as l'essentiel.

> [!warning]
> **Pièges à éviter**
> - `UPDATE Produit SET prixUnitaire = 0;` sans `WHERE` : tous les prix passent à zéro. Idem `DELETE FROM Commander;` vide toute la table.
> - Insérer sans liste de champs en se trompant d'ordre : les valeurs partent dans les mauvaises colonnes, parfois sans erreur si les types sont compatibles.
> - Oublier les apostrophes autour des chaînes (`VALUES (1, Martin, Léa)` est une erreur), ou mettre des apostrophes autour des nombres.
> - Effacer un fournisseur encore référencé par des produits : refusé par l'intégrité référentielle.
> - Confondre `DELETE FROM` (efface des lignes, la table reste) et `DROP TABLE` (supprime la table, note 8).

---

## 1. Le jeu de données du fil rouge

Les exemples des notes 9 à 11 utilisent les mêmes données inventées. Les tables sont celles créées dans la note 8 :

| Table | Lignes |
| --- | --- |
| `Fournisseur` | 101 Atelier Lumière (Lyon), 102 Nord Bureautique (Lille), 103 Maison Céladon (Nantes) |
| `Client` | 1 Martin Léa, 2 Durand Hugo, 3 Martin Sofia, 4 Petit Noah, 5 Leroy Inès |
| `Produit` | 11 Cahier A5 (4,50 €, four. 101), 12 Stylo gel (1,80 €, four. 101), 13 Classeur (6,20 €, four. 102), 14 Règle 30 cm (2,10 €, four. 102), 15 Carnet cuir (18,90 €, four. 103), 16 Pochette transparente (prix inconnu, four. 102), 17 Échantillon mystère (0,99 €, fournisseur inconnu) |
| `Commander` | (1, 11, 03/09/2026, ×2), (1, 12, 03/09/2026, ×5), (2, 13, 10/09/2026, ×1), (3, 11, 12/09/2026, ×3), (4, 15, 01/10/2026, ×1), (2, 12, 05/10/2026, ×10), (5, 14, 05/10/2026, ×4) |

## 2. `INSERT INTO` : ajouter des lignes

### Avec la liste des champs (forme recommandée)

```sql
INSERT INTO Fournisseur (id, raisonSociale, ville)
VALUES (101, 'Atelier Lumière', 'Lyon');

INSERT INTO Client (id, nom, prenom)
VALUES (1, 'Martin', 'Léa');
```

La liste des champs dit explicitement où va chaque valeur : l'ordre de la liste est libre, du moment que les valeurs suivent le même ordre. C'est la forme à privilégier, car elle survit à un ajout de colonne ultérieur (`ALTER TABLE ... ADD`).

### Sans la liste des champs

```sql
INSERT INTO Client
VALUES (2, 'Durand', 'Hugo');
```

Ici, il faut fournir une valeur pour **chaque** champ, dans l'ordre exact de déclaration de la table (`id, nom, prenom`). Rapide à écrire, fragile à relire : si quelqu'un ajoute une colonne, toutes ces insertions cassent ou se décalent.

### Champs omis : `DEFAULT` ou `NULL`

Un champ absent de la liste prend sa valeur par défaut s'il en a une, sinon `NULL` si la colonne l'autorise, sinon l'insertion est refusée.

```sql
-- prix inconnu : on omet prixUnitaire, il vaudra NULL
INSERT INTO Produit (id, libelle, idFournisseur)
VALUES (16, 'Pochette transparente', 102);

-- fournisseur inconnu : idFournisseur vaudra NULL
INSERT INTO Produit (id, libelle, prixUnitaire)
VALUES (17, 'Échantillon mystère', 0.99);

-- quantite omise : DEFAULT 1 ; date omise : DEFAULT SYSDATE
INSERT INTO Commander (idClient, idProduit)
VALUES (1, 11);
```

Attention au séparateur décimal : en SQL, c'est le **point** (`0.99`), jamais la virgule, qui sépare déjà les valeurs entre elles. Et les chaînes s'écrivent entre apostrophes simples : `'Léa'`.

### Ce que le SGBD refuse

| Insertion fautive | Contrainte violée |
| --- | --- |
| Un deuxième client avec `id = 1` | Clé primaire (unicité) |
| Un produit avec `idFournisseur = 999` | Clé étrangère (fournisseur inexistant) |
| Un produit avec `prixUnitaire = -3` | `CHECK (prixUnitaire > 0)` |
| Un client sans nom (`nom` omis ou `NULL`) | `NOT NULL` |
| Un deuxième fournisseur « Atelier Lumière » | `UNIQUE` sur `raisonSociale` |

## 3. L'ordre d'insertion et de suppression

Les clés étrangères imposent un ordre, le même qu'à la création des tables :

1. **Insérer** : d'abord `Client` et `Fournisseur`, puis `Produit` (qui référence un fournisseur), puis `Commander` (qui référence un client et un produit).
2. **Effacer** : l'inverse. On efface d'abord les commandes, puis les produits, puis clients et fournisseurs. Effacer un client qui a des commandes, ou un fournisseur qui a des produits, est refusé tant que les lignes référençantes existent.

C'est la même logique qu'un déménagement : on ne peut pas retirer l'étagère (le fournisseur) tant que les livres (les produits) sont dessus ; on enlève d'abord les livres.

## 4. `UPDATE` : modifier des lignes

```sql
UPDATE NomTable
SET champ1 = valeur, champ2 = valeur
WHERE condition;
```

Le `WHERE` désigne les lignes à modifier ; le `SET` dit quoi changer. La nouvelle valeur peut être une constante ou un calcul à partir de l'ancienne valeur :

```sql
-- Corriger le prix d'un seul produit
UPDATE Produit
SET prixUnitaire = 1.95
WHERE id = 12;

-- Augmenter de 10 % tous les prix d'un fournisseur
UPDATE Produit
SET prixUnitaire = prixUnitaire * 1.10
WHERE idFournisseur = 101;

-- Renseigner un prix jusqu'ici inconnu
UPDATE Produit
SET prixUnitaire = 0.60
WHERE id = 16;
```

Trois remarques :

- Un calcul sur `NULL` donne `NULL` : l'augmentation de 10 % laisse un prix inconnu inconnu, ce qui est le comportement souhaité.
- La modification doit respecter les contraintes : passer un prix à `-1` ou rattacher un produit à un fournisseur inexistant sera refusé, et **aucune** ligne ne sera modifiée (l'opération est tout ou rien).
- Sans `WHERE`, toutes les lignes sont modifiées. C'est parfois voulu (augmenter tous les prix), mais à écrire en connaissance de cause.

## 5. `DELETE FROM` : effacer des lignes

```sql
DELETE FROM NomTable
WHERE condition;
```

```sql
-- Effacer une commande précise (clé primaire complète dans le WHERE)
DELETE FROM Commander
WHERE idClient = 2 AND idProduit = 12
  AND dateCommande = TO_DATE('05/10/2026', 'DD/MM/YYYY');

-- Effacer les commandes anciennes, avant le 1er octobre 2026
DELETE FROM Commander
WHERE dateCommande < TO_DATE('01/10/2026', 'DD/MM/YYYY');
```

`TO_DATE` transforme une chaîne en vraie date selon le format indiqué (détail en note 11) : comparer une date à une chaîne sans conversion est une source d'erreurs. Sans `WHERE`, `DELETE FROM Commander;` efface toutes les commandes mais conserve la table vide, prête à recevoir de nouvelles lignes.

> [!tip]
> **Le réflexe avant un `UPDATE` ou un `DELETE`** : écrire d'abord la condition dans un `SELECT` (`SELECT * FROM Produit WHERE ...`) pour voir exactement quelles lignes seront touchées. Si le `SELECT` renvoie les bonnes lignes, on remplace la première ligne par l'`UPDATE` ou le `DELETE`.

## 6. Exercices corrigés

**a. Insérer un nouveau client, Inès Leroy, avec l'identifiant 5, puis sa commande de 4 règles (produit 14) le 5 octobre 2026.**

Le client d'abord (ligne référencée), la commande ensuite :

```sql
INSERT INTO Client (id, nom, prenom)
VALUES (5, 'Leroy', 'Inès');

INSERT INTO Commander (idClient, idProduit, dateCommande, quantite)
VALUES (5, 14, TO_DATE('05/10/2026', 'DD/MM/YYYY'), 4);
```

**b. Le fournisseur 102 déménage de Lille à Arras, et ses prix baissent de 5 %. Écrire les deux mises à jour.**

```sql
UPDATE Fournisseur
SET ville = 'Arras'
WHERE id = 102;

UPDATE Produit
SET prixUnitaire = prixUnitaire * 0.95
WHERE idFournisseur = 102;
```

Le produit 16, dont le prix est inconnu, garde un prix inconnu : `NULL * 0.95` vaut `NULL`.

**c. On veut retirer définitivement le produit 17 du catalogue. Que faut-il vérifier avant le `DELETE` ?**

Qu'aucune commande ne le référence, sinon la clé étrangère de `Commander` refuse l'effacement. On efface donc d'abord ses éventuelles commandes, puis le produit :

```sql
DELETE FROM Commander WHERE idProduit = 17;
DELETE FROM Produit   WHERE id = 17;
```

> [!tip]
> **À toi de jouer** : 9 questions (insertions, valeurs par défaut, dangers du sans-`WHERE`, ordre imposé par les clés étrangères), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=fVZtbttGEL3KgH9kA7RgOU3aKm0Dx5Ibo4rtWnKKwjDADblyNl2SMncpBDAM9A69QNFfUa_Bm_QkfbNcftix8sMwKe7HmzfvzcxdsA7GozCwwTi4GA33n9N_f_5F57JcaVmQtJTmiVoqPGtpKMmzrNpIE4SBwoZ5_KHapIKWSlORlzeSxnSklcxsSMd5WWTKGFkWIZ0XeVIq_HqUp6nIElkMKbotRWaVlREJiibT48PL2YJGEV-qJa0K9Yk_HL2ZHv1CO_x6mSkrVCHpJ9rfjciIzFB0erag08vZLBoCVBKMr-4ctNsRXv_Ag13i4RYPE7f85HQ-vVjQyenizEOld4ezy-mcdl6ENJhVGzHA_7eisCob7L7012hlrKREUvxBpCsTkh7kRQIoCVhZC40oDWUDQSsBlgYqXeWFFVksGZUIxkuhjQwDCRzHovwEnrYc2zvOlGrN-LqrKKk2sRaFsCrP3NVxrpESPIxJxYoilYSU5WkI-iT-RyGnLOafmNZVUW340chCuNBVtpaFqTaGYRYgr9ZAcH0fehoPPI1p7Gl8yGCTTtpRSZN5lbTpToSVzZrdluhRSCP8zX-fTw4XU-Z4TLelROCl7ckipDxVxsWthafqFVDkjBP7b4rqn1iSKFv1RPgaOTHgZtBr8xIcM02CJbuPv9lAZQjfESiNpUIuSxAgg2uXp_06RzOfEYfAcZkgYT4zyHHBmVgy3HFfup7t0ZDmTmwNLHCiOboEtCPCGuGOURyXzyCyjOPyAgHvbk3Gs8eavswoujxnFr1OoY4SlEW_vZle4DdvXibCggamQqsb1ktNqhXvdSNRW5Reoe8As1GoPwnKZKhZolrm1qwhWsHmzBXnzx09pKMBf2YLq-ozagIwGaN4QX2pS2r1N33krfgpxWfJUmQmnMG3EvDNYzWeZdhoqs-wR8kkMoI691GrzagGWWZA4lR_Wyp4VX5yimLDyizO2WD1PrcoGtKvQAxgWGDknt1DClv1zViPfBVHygA2cBbeXNj-Fv4U4-dqA4naPIVpwUGKTyzDpw8QaxmziT0GpoqZqhXzFfU6SXKGNG6rNrYQ2Q2Tsv2mVOBocK6MggS8-g-8-r88qL6J63sPXZJDzTCC4fP7BDtq4eIhnWhyNqkvdl2kWbTT1HlXK3YRO3bUMqsTt1UFz70K0Ha01wGSvdLVZ-TTGXI2XUzp7m50f98rUU7JSH5dXugHGqHyrErw4D3UtCnsPMDOBy3nR3rmD1AJXkYHLzkf4OzqKji-OHsLBq-C-XQRXINKJrFBwR_R05ZLgVrFJbs2YNheOhyiXEwXnVldXXf9YCsDLx4Xgv5tXcjcvcoV4kg7tz8whtRa7qXVv-n2PsWVS_WqBTvWlxPTi8bpCWsMykhsS6cY2AuheQBOn-6EkGJXIaLJxdk5LQ5fz1CpdmaTyfbC9-0Tvl9L6Krm1Wlv2Q0cjaGh9CXLLouhZle1gdgLztQGX3JFRlTzn19POn9Dtj5jKKdcp3v7nnAzlnt_sOpdL-vfxOd3UNotKQwAN_UGpagze12M-vfWmzwsnPggXks3ouAs9a-1UhsGo433N-Y8zmwHd9wS-OhAjXS6KQEGx5GPYebF6oPUMHXn8GQg3mNOaQ_MS45ZLJcytn56bIGhkWAJJsntCv-uyXjqM37ONZyViHbTmJ3pZ1m9FzwmlL051PWutcp5iHUDAOoZSmlX0CBZZoa_OVECHfS0h7pa3yEzbvspD76vMH3q0ig3lCGmVY4abHYbrTQNg2ePPkn83lmN33x5iXw2rg6aUtFzZE8nbSvi9LabkbPaPgweMQw85CYBQ5pmmBxR4NotmAZdlesf10e6NQnfPy4zJ00Zh998Nuue5d4xsHvxMj4Rx3JlYbyHcw5_ykqt60qQCo0xbvOVMX_bdOIqGW-KCKcW8qO0iNmNIb0Zmls9T29eKN0EA83y1PHSt1wHO6w5rRsllma4sp7omli-7EnX9_8D)
