> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Le schéma logique dit *quoi* stocker ; le **LDD** (Langage de Définition des Données) le transforme en vraies tables dans un SGBD précis, ici Oracle. C'est le passage du plan de l'architecte au chantier : chaque **relation devient une table**, chaque attribut devient un **champ** (colonne) avec un **type**, et les règles du modèle deviennent des **contraintes** que le SGBD fera respecter tout seul.
>
> - `CREATE TABLE` crée la structure (vide au départ), `ALTER TABLE` la modifie, `DROP TABLE` la supprime.
> - Une **clé primaire** identifie chaque ligne de façon unique ; une **clé étrangère** pointe vers la clé primaire d'une autre table et garantit que la référence existe.
> - **Ordre de création** : on crée d'abord la table **référencée**, ensuite celle qui la **référence**. Pour notre fil rouge : `Client` et `Fournisseur`, puis `Produit`, puis `Commander`.
>
> **Test rapide** : dans `Produit(id, libelle, prixUnitaire, #idFournisseur)`, le `#` annonce une clé étrangère vers `Fournisseur`. Donc `Fournisseur` doit exister avant `Produit`, sinon Oracle refuse la création. Si tu sais expliquer pourquoi, tu as l'essentiel de la note.

> [!warning]
> **Pièges à éviter**
> - Créer `Produit` avant `Fournisseur` : la clé étrangère référence une table qui n'existe pas encore, erreur immédiate.
> - Oublier la clé étrangère : la colonne `idFournisseur` existe, mais rien n'empêche d'y mettre un fournisseur inexistant. Une colonne qui *ressemble* à une référence n'est pas une contrainte.
> - `VARCHAR2` sans taille, ou trop petit : Oracle exige une taille maximale, et une valeur trop longue est **refusée**, pas tronquée.
> - Un prix en `NUMBER(10)` : pas de décimales, les centimes disparaissent. Pour un prix, c'est `NUMBER(10,2)`.
> - Croire que `CHECK (prixUnitaire > 0)` interdit un prix absent : avec `NULL`, la condition est « inconnue », pas fausse, donc acceptée. Il faut `NOT NULL` en plus si le prix est obligatoire.

---

## 1. De la relation à la table

Le fil rouge de ces notes, issu du schéma relationnel :

```plain text
Client      (id, nom, prenom)
Fournisseur (id, raisonSociale, ville)
Produit     (id, libelle, prixUnitaire, #idFournisseur)
Commander   (#idClient, #idProduit, dateCommande, quantite)
```

Le `#` marque une clé étrangère. Dans `Commander`, la clé primaire est composée de `idClient`, `idProduit` et `dateCommande` : un client peut commander le même produit plusieurs fois, mais pas deux fois le même jour dans ce modèle.

Le passage au physique est une traduction presque mot à mot :

| Niveau logique | Niveau physique (Oracle) |
| --- | --- |
| Relation | Table |
| Attribut | Champ / colonne |
| Tuple | Enregistrement / ligne |
| Domaine de l'attribut | Type du champ (+ contraintes) |
| Clé primaire | Contrainte `PRIMARY KEY` |
| Clé étrangère `#...` | Contrainte `FOREIGN KEY ... REFERENCES ...` |

Différence essentielle : au niveau logique, les règles sont sur le papier ; au niveau physique, le SGBD les **applique** : une donnée qui viole une contrainte est refusée.

## 2. Les contraintes d'intégrité

> [!note]
> **Définition.** Une **contrainte d'intégrité** est une règle que les données doivent respecter en permanence. Le SGBD la vérifie automatiquement : toute opération qui la violerait est rejetée.

On distingue cinq familles, toutes visibles dans notre fil rouge :

| Famille | Question posée | Traduction SQL | Exemple fil rouge |
| --- | --- | --- | --- |
| Type | Quelle sorte de valeur ? | `NUMBER`, `VARCHAR2`, `DATE` | `prixUnitaire` est un nombre |
| Domaine | Quelles valeurs sont permises ? | `CHECK (condition)` | prix strictement positif |
| Existence | La valeur est-elle obligatoire ? | `NOT NULL` | un client a toujours un nom |
| Unicité | La valeur peut-elle se répéter ? | `UNIQUE`, `PRIMARY KEY` | deux fournisseurs, deux raisons sociales différentes |
| Intégrité référentielle | La référence existe-t-elle ? | `FOREIGN KEY ... REFERENCES` | le fournisseur d'un produit existe dans `Fournisseur` |

Deux précisions : une **clé primaire** cumule unicité et existence (ses champs sont implicitement `NOT NULL`) ; et `NULL` signifie « valeur absente / inconnue », ni zéro ni chaîne vide — un champ l'accepte par défaut, `NOT NULL` l'interdit.

## 3. `CREATE TABLE` : syntaxe et types

```sql
CREATE TABLE NomTable (
    champ1 type [contraintes],
    champ2 type [contraintes],
    PRIMARY KEY (listeChamps),
    FOREIGN KEY (listeChamps) REFERENCES AutreTable (listeChamps)
);
```

Les types Oracle utilisés dans ce cours :

| Type | Usage | Exemple |
| --- | --- | --- |
| `NUMBER(n)` | Entier d'au plus n chiffres | `id NUMBER(5)` : jusqu'à 99 999 |
| `NUMBER(n, d)` | Nombre de n chiffres significatifs dont d décimales | `prixUnitaire NUMBER(10,2)` : jusqu'à 8 chiffres avant la virgule, 2 après |
| `VARCHAR2(n)` | Chaîne d'au plus n caractères | `nom VARCHAR2(50)` |
| `DATE` | Date (et heure) | `dateCommande DATE` |

Les contraintes qui se mettent **derrière un champ** :

| Contrainte | Effet |
| --- | --- |
| `NOT NULL` | Valeur obligatoire |
| `UNIQUE` | Pas deux lignes avec la même valeur (les `NULL` restent possibles) |
| `CHECK (condition)` | La condition doit être vraie (ou inconnue si `NULL` s'en mêle) |
| `DEFAULT valeur` | Valeur utilisée quand l'insertion n'en fournit pas |
| `PRIMARY KEY` | Clé primaire à un seul champ (forme courte) |
| `REFERENCES AutreTable (champ)` | Clé étrangère à un seul champ (forme courte) |

Quand une clé porte sur **plusieurs champs**, on l'écrit en fin de définition (voir `Commander`). On peut nommer une contrainte avec `CONSTRAINT nom ...` pour des erreurs plus lisibles.

## 4. Le fil rouge en SQL, dans le bon ordre

`Client` et `Fournisseur` ne référencent personne : on les crée en premier, dans n'importe quel ordre entre elles.

```sql
CREATE TABLE Client (
    id     NUMBER(5),
    nom    VARCHAR2(50) NOT NULL,
    prenom VARCHAR2(50) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE Fournisseur (
    id            NUMBER(5),
    raisonSociale VARCHAR2(80) NOT NULL UNIQUE,
    ville         VARCHAR2(50) NOT NULL,
    PRIMARY KEY (id)
);
```

Ensuite `Produit`, qui référence `Fournisseur`. Le prix peut être absent (`NULL` autorisé) mais, s'il est renseigné, il doit être positif ; le fournisseur aussi peut être inconnu, mais s'il est renseigné, il doit exister.

```sql
CREATE TABLE Produit (
    id            NUMBER(5),
    libelle       VARCHAR2(80) NOT NULL,
    prixUnitaire  NUMBER(10,2) CHECK (prixUnitaire > 0),
    idFournisseur NUMBER(5),
    PRIMARY KEY (id),
    FOREIGN KEY (idFournisseur) REFERENCES Fournisseur (id)
);
```

Enfin `Commander`, qui référence `Client` **et** `Produit` : c'est donc la dernière. Sa clé primaire est composée, la quantité vaut 1 par défaut et doit être positive, et la date de commande vaut le jour courant (`SYSDATE`, voir note 11) si on ne la précise pas.

```sql
CREATE TABLE Commander (
    idClient     NUMBER(5) NOT NULL,
    idProduit    NUMBER(5) NOT NULL,
    dateCommande DATE DEFAULT SYSDATE NOT NULL,
    quantite     NUMBER(5) DEFAULT 1 NOT NULL CHECK (quantite > 0),
    PRIMARY KEY (idClient, idProduit, dateCommande),
    FOREIGN KEY (idClient)  REFERENCES Client (id),
    FOREIGN KEY (idProduit) REFERENCES Produit (id)
);
```

> [!tip]
> **Lire un `CREATE TABLE` comme une phrase.** « Un produit a un identifiant unique, un libellé obligatoire, un prix positif quand il est connu, et un fournisseur qui, quand il est connu, existe dans la table des fournisseurs. » Si la phrase ne correspond pas aux règles de gestion, le `CREATE TABLE` est faux, même s'il s'exécute.

## 5. L'ordre de création, et le cas du cycle

La règle est mécanique : **une table référencée doit exister avant celle qui la référence**, car Oracle vérifie la clé étrangère dès le `CREATE TABLE`. On suit les flèches à l'envers, des tables indépendantes vers les dépendantes :

```mermaid
flowchart LR
    C["Client"] --> CO["Commander"]
    F["Fournisseur"] --> P["Produit"] --> CO
```

Lecture : `Client` et `Fournisseur` d'abord, puis `Produit`, puis `Commander`. Suppression : ordre inverse.

**Et si deux tables se référencent mutuellement ?** Par exemple un `Employe` qui appartient à un `Service`, et un `Service` dont le responsable est un `Employe`. Aucun ordre ne fonctionne directement. La solution : créer une première table **sans** sa clé étrangère, créer la seconde normalement, puis ajouter la clé manquante par `ALTER TABLE` (section suivante). Le cycle n'est donc pas impossible, il demande juste une étape de plus.

## 6. `ALTER TABLE` : faire évoluer la structure

La structure d'une table existante se modifie sans la recréer (et sans perdre ses données) :

```sql
-- Ajouter un champ (les lignes existantes vaudront NULL, ou le DEFAULT)
ALTER TABLE Client ADD email VARCHAR2(100);

-- Modifier un champ : ici élargir le nom à 80 caractères
ALTER TABLE Client MODIFY nom VARCHAR2(80) NOT NULL;

-- Supprimer un champ et ses valeurs
ALTER TABLE Client DROP COLUMN email;

-- Ajouter une contrainte oubliée à la création
ALTER TABLE Produit
    ADD CONSTRAINT produit_fournisseur_fk
    FOREIGN KEY (idFournisseur) REFERENCES Fournisseur (id);
```

Vigilance : ajouter un champ `NOT NULL` sans `DEFAULT` à une table peuplée est refusé (les lignes existantes n'auraient pas de valeur) ; réduire un `VARCHAR2` peut échouer si des données ne rentrent plus ; `DROP COLUMN` détruit les valeurs du champ, irréversiblement.

## 7. `DROP TABLE` : supprimer une table

```sql
DROP TABLE Commander;
```

`DROP TABLE` supprime la structure **et** les données, contrairement à `DELETE FROM Commander;` (note 9) qui vide la table en la laissant exister. Si une autre table référence celle qu'on supprime, Oracle refuse : on supprime d'abord les tables référençantes, dans l'ordre inverse de création (l'option `CASCADE CONSTRAINTS`, qui supprime au passage les clés étrangères pointant vers la table, est à réserver aux cas maîtrisés).

## 8. Exercices corrigés

**a. Écrire la création d'une table `Categorie(id, libelle)` où le libellé est obligatoire et unique, puis ajouter à `Produit` un champ `idCategorie` référençant cette table.**

`Categorie` ne référence personne, on la crée d'abord ; ensuite seulement on peut ajouter la clé étrangère dans `Produit` :

```sql
CREATE TABLE Categorie (
    id      NUMBER(5),
    libelle VARCHAR2(50) NOT NULL UNIQUE,
    PRIMARY KEY (id)
);

ALTER TABLE Produit ADD idCategorie NUMBER(5);
ALTER TABLE Produit
    ADD CONSTRAINT produit_categorie_fk
    FOREIGN KEY (idCategorie) REFERENCES Categorie (id);
```

**b. Un collègue propose `prixUnitaire NUMBER(6) NOT NULL CHECK (prixUnitaire >= 0)` pour un catalogue où certains prix sont inconnus et où l'on vend des articles à 4,50 €. Quels sont les problèmes ?**

Trois problèmes : `NUMBER(6)` sans décimales arrondirait 4,50 en 5 (ou le refuserait selon le SGBD) ; `NOT NULL` interdit les prix inconnus alors que le catalogue en contient ; et `>= 0` autorise un prix de 0, ce qui est rarement voulu pour un prix de vente. Version corrigée : `prixUnitaire NUMBER(10,2) CHECK (prixUnitaire > 0)`.

**c. Dans quel ordre créer, puis supprimer, les tables d'un schéma `Auteur(id, nom)`, `Livre(id, titre, #idAuteur)`, `Emprunt(#idLivre, #idLecteur, dateEmprunt)`, `Lecteur(id, nom)` ?**

Création : `Auteur` et `Lecteur` (indépendantes), puis `Livre` (référence `Auteur`), puis `Emprunt` (référence `Livre` et `Lecteur`). Suppression : l'ordre inverse, `Emprunt`, `Livre`, puis `Auteur` et `Lecteur`.

> [!tip]
> **À toi de jouer** : 9 questions (ordre de création, types, contraintes, cycle de références), avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=pVZdbttGEL7KgC-WAEKw1DpNHaCBLMmJEcVyZKlAYBjgmlzZ2_LPu6TgwDDQO_QCfWuUHiFv4U16kn6zpCjKtpCHvtjc1e7szDfffDP3ztI57LpO5hw6025n_4D-_eNPGuhiJTWF0lAmrvhfazwcth3XUTh37t8Uq0jQQoWkk_xa0iENQiXjzKXjJNexMkbm2qUznQS5wu4giSIRB1J3aB5Lwq-hpKskxjdeSpPYYFPkC4pgRCUx-UmcaaG07ODNwDm8uLcv33ax_B0f2QIft_iYxJTKPCO_9NirnvRILKUPm-SHxYqKFazF18VnLWkptSGv4SefFXFGwZ5YJkpbU7izdYTdEM7hQoRGuo7Ew8civ0PcoSgR4jgWxUrL2IcjFCQqI3mnTAanSvP1ydtc8WJzQXboxFfuI6fgzlWiA5fSXMHhdWDsiQYgZbacywe3gqZXQRP5FTQfcoCqrmO1UBKppOxTKsk7nb8_Gk1b3X231_YoxYuUA0Ot7ug1LiZsurtP_o1aLDQSXzu_VPqa0yYz6pFIdfHZ4HzzaPWYLzK1wMWcsiQToQswYGF9p2EK1-cxxUl0hbQg8fgLc2y_NBwUK19FAvTb2FjAPtgnjXNpMwLqcjb-jxvIIg6lYW7o5e64d-L-w2NK9pl5HiM6j1XGJKYm6DR4Oxq8o9bWgV9ov-25pGLDlNikBOkajz2SJiMtFzl-pVRwYZJnzewmpr3Jdj1aChTIt39gHWUV5_TtK0glDG8t-DCvAY7fMIvAmYd8zHDVnjFPVAw2B-xuCG4aZi4FOANH4XrIxjISvyU5k947ncwQN7zfidyPzzA2hA9V8eM1lBCsR5JdxWP-jYjSsrayJMdDqOTiC_MGZWQk8g58vn3dENmbn558mI88rKvA-Kv2jBfD0XF_Pp55FZ96JYiDPYYc2W_4EuyVBc1hM77fje9gHV-0FZ-BJoncMFOZkQFv1K8YPIP_xepaK_ylQMSG2eANpqP-bESz_tF45NFr8AeEVVAKU0uoYYEu4z6bnrzvTz_Su9FHG-XxZDo6eXNarzdgTKbD0ZSOsF0CcLHvdt0evi0MLJ6cASap-1RLUatrwjwXS4c25iH6OqPiL8q0KgkOt00eZoKvkXc-Go8GM9QAMxPHUPwLFUOOczQJK5w7cX5R4Yx-FFZIo-GkYfEZWUOmKuju77sPD1WjopYK1lV50HZZhOjX_nTwtj_ttQ7227TOLppYBeX9fQ_Xca_dfsXIMVYXjs0HoLtwAK1zWeH2KFu2OdUNAELfSI-1CLWH1oWCS6tqWWvUd0b9065WaPLUFg1qsAy2aobecDo5K12qUHiFX8IEDLpFq_DqJo3qb_Yz1mY_gWusPJyNxzTY3Rwlnb85GpbSxfxh6XqmJXP-G68HcgnvApAoo0SnNzJUMffISmGqxtiI82kTLv6GektqJfl2Ebd3wvnysRgNJWKoph8oYQMP0CfKM1vLPK9Qy__khzBtxxzesDVeDiS1FJWKoqI0MUZZFqwVE9hg5Im35i3cqmawmv4YZiAFz0w0wLUa1_Zgjtd2YlgLcU0ogO_1xzOUY0nLzRv8btAI14oOXoyKL9DebTLj1nkNPDvHNW8v8yso3Y1j2C-LOFNLi9R2zwZfy8JgK6mWkbJk-F6wNjgEZSTSGqw3MDOWAdfxgk23uWVByf5G6NTpdKg_HNJgcno-m_ZPTmd2q6GSvN6t7D8_rr2TRuNmLQGjX2AkEVr4WQXFWsibMmMrLdMJPOVZLQS7IOmmpBVE8GDLxs46m-AIs9-WGWiAMQJiy3O0DZ3xlVqjV3RozKUCnSyLbu1LOWHAu0jcqSiPyEClfQzuLMaWgfARA1WO_IBjSYTZCi4_wefy4T8)
