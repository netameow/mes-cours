> [!note]
> **Version simple – l'essentiel en 3 minutes**
> Une image en **niveaux de gris** n'est rien d'autre qu'une **matrice** : chaque case est un pixel, codé sur un octet, de **0 (noir)** à **255 (blanc)**. Transformer l'image, c'est donc faire des opérations sur la matrice.
>
> - **Pillow** (`from PIL import Image`) lit le fichier image ; `np.array(img)` le convertit en tableau NumPy manipulable, et `plt.imshow(tab, cmap='gray', vmin=0, vmax=255)` l'affiche.
> - **Négatif** : chaque pixel $x$ devient $255 - x$. **Seuillage** : au-dessus d'un seuil on met 255, en dessous 0, l'image devient noir et blanc pur.
> - **Le piège central** : un pixel vit entre 0 et 255, donc tout calcul se fait **modulo 256**, dans $\mathbb{Z}/256\mathbb{Z}$. Éclaircir de 50 un pixel blanc donne $(255+50) \bmod 256 = 49$ : il devient sombre !
> - **Dessiner** une image (bandes, damier, dégradé) revient à remplir une matrice avec une formule en $i$ (ligne) et $j$ (colonne), en utilisant `//` et `%`.
>
> **Test rapide** : que vaut `200 + 100` en `uint8` ? Réponse : 44, car $300 - 256 = 44$.

> [!warning]
> **Pièges à éviter**
> - `img.size` donne `(largeur, hauteur)`, mais `tab.shape` donne `(lignes, colonnes)` = `(hauteur, largeur)` : les deux sont inversés.
> - Sans `vmin=0, vmax=255`, `imshow` renormalise l'affichage sur les valeurs présentes : une image toute sombre peut paraître claire.
> - Le type `uint8` boucle silencieusement modulo 256 ; pour saturer au lieu de boucler, convertir en `int` puis `np.minimum(255, ...)`.
> - `n / 2` est un flottant, `n // 2` est le quotient entier : les indices de matrice veulent des entiers.

---

## 1. Une image est une matrice

En niveaux de gris, chaque pixel est un entier entre 0 et 255 : 0 noir, 255 blanc, et entre les deux un gris d'autant plus clair que la valeur est grande. L'image entière est donc une matrice dont le coefficient $(i,j)$ est la luminosité du pixel de la ligne $i$, colonne $j$ — la ligne 0 est en haut.

En couleur, chaque pixel porterait trois valeurs (rouge, vert, bleu) : on manipulerait une matrice de triplets. Tout ce qui suit se généralise, mais on reste en niveaux de gris.

## 2. Lire une image avec Pillow

Pillow lit les fichiers image ; NumPy fait les calculs ; matplotlib affiche.

```python
from PIL import Image
import numpy as np
import matplotlib.pyplot as plt

img = Image.open("photo.jpg")        # ouverture du fichier
print(img.format, img.size, img.mode)  # ex. JPEG (800, 600) L
pix = np.array(img)                   # matrice des niveaux de gris
print(pix.shape)                      # (600, 800) : lignes, colonnes
plt.imshow(pix, cmap='gray', vmin=0, vmax=255)
plt.show()
```

| Attribut | Signification |
| --- | --- |
| `img.format` | format du fichier source (`JPEG`, `PNG`…) |
| `img.size` | `(largeur, hauteur)` en pixels |
| `img.mode` | canaux : `L` niveaux de gris, `RGB` couleur |
| `pix.shape` | `(hauteur, largeur)` = `(lignes, colonnes)` |

> [!warning]
> `size` et `shape` sont inversés l'un par rapport à l'autre. Une image de 800 pixels de large et 600 de haut donne une matrice de 600 lignes et 800 colonnes, comme toute matrice : lignes d'abord.

Pour la suite, on travaille sur une mini-image inventée, assez petite pour tout vérifier à la main :

```python
pix = np.array([[0, 80, 160, 255],
                [30, 120, 200, 90],
                [255, 200, 60, 10]], dtype=np.uint8)
print(pix.shape)   # (3, 4)
```

## 3. Dessiner : remplir une matrice avec une formule

Créer une image de synthèse, c'est définir le pixel $(i,j)$ par une formule. Deux opérateurs reviennent sans cesse, ceux de la division euclidienne : `//` le quotient, `%` le reste. Par exemple $17 = 3 \times 5 + 2$, donc `17 // 3` vaut 5 et `17 % 3` vaut 2.

**Bandes verticales** de largeur 2, alternées noir/blanc : le pixel ne dépend que de la colonne, via `j // 2` (numéro de bande) puis `% 2` (parité de la bande).

```python
bandes = np.array([[255 * ((j // 2) % 2) for j in range(8)]
                   for i in range(4)], dtype=np.uint8)
print(bandes[0])   # [  0   0 255 255   0   0 255 255]
```

**Damier** de cases $2\times2$ : on additionne les numéros de bande ligne et colonne, et la parité décide.

```python
damier = np.array([[255 * ((i // 2 + j // 2) % 2) for j in range(6)]
                   for i in range(6)], dtype=np.uint8)
print(damier)
# [[  0   0 255 255   0   0]
#  [  0   0 255 255   0   0]
#  [255 255   0   0 255 255]
#  ...
```

**Dégradé** : le pixel vaut `j % 256`, il monte de 0 à 255 puis reboucle à 0 — c'est déjà le modulo 256 qui pointe le bout de son nez (section 5).

> [!tip]
> Le paramètre se généralise : des bandes de largeur `L` avec `(j // L) % 2`, un damier de `nb` cases par côté avec une taille de case `n // nb`, des bandes horizontales en échangeant les rôles de `i` et `j`.

## 4. Transformer une image existante

### 4.1 Négatif

Chaque pixel $x$ devient $255 - x$ : le noir devient blanc et réciproquement.

```python
neg = 255 - pix
print(neg)
# [[255 175  95   0]
#  [225 135  55 165]
#  [  0  55 195 245]]
```

### 4.2 Seuillage : du gris au noir et blanc

On choisit un seuil, par exemple 128 : au-dessus blanc, en dessous noir. `np.where(condition, valeur_si_vrai, valeur_si_faux)` applique le choix à toute la matrice d'un coup.

```python
nb = np.where(pix >= 128, 255, 0)
print(nb)
# [[  0   0 255 255]
#  [  0   0 255   0]
#  [255 255   0   0]]
```

> [!warning]
> La borne doit être précisée : avec `>= 128`, un pixel valant exactement 128 devient blanc ; avec `> 128`, il deviendrait noir. Les deux conventions existent, il faut savoir laquelle on a écrite.

### 4.3 Éclaircir, assombrir : modulo ou saturation ?

Ajouter 50 à chaque pixel semble éclaircir l'image. Mais un pixel à 255 donnerait 305, hors de la plage : le calcul en `uint8` boucle modulo 256 et donne 49, un gris sombre. Deux philosophies :

| Méthode | Code | Pixel 255 + 50 | Effet |
| --- | --- | --- | --- |
| Modulo 256 | `(pix.astype(int) + 50) % 256` | 49 | les zones claires « bouclent » vers le sombre : effet psychédélique |
| Saturation | `np.minimum(255, pix.astype(int) + 50)` | 255 | éclaircissement naturel, les blancs restent blancs |

```python
print((pix.astype(int) + 50) % 256)
# [[ 50 130 210  49]
#  [ 80 170 250 140]
#  [ 49 250 110  60]]
print(np.minimum(255, pix.astype(int) + 50))
# [[ 50 130 210 255]
#  [ 80 170 250 140]
#  [ 49 250 110  60]]
```

## 5. Pourquoi $\mathbb{Z}/256\mathbb{Z}$ ?

Un octet prend 256 valeurs : les pixels vivent dans $\mathbb{Z}/256\mathbb{Z}$, l'ensemble des restes modulo 256. Toute opération doit y rester : après un calcul, on prend le reste de la division euclidienne par 256, c'est-à-dire `% 256` en Python. Le reste est toujours entre 0 et 255, même pour les négatifs : `(-30) % 256` vaut 226, car $-30 = 256 \times (-1) + 226$.

Le type `uint8` de NumPy fait ce modulo tout seul, silencieusement : `np.uint8(200) + np.uint8(100)` vaut 44. C'est pratique pour les effets modulo, dangereux quand on voulait saturer : d'où la conversion en `int` avant de calculer, puis le choix explicite entre `% 256` et `np.minimum`.

Additionner deux images pixel à pixel suit la même règle : `(a.astype(int) + b.astype(int)) % 256` superpose les luminosités avec bouclage, là où une moyenne `(a + b) // 2` fusionne en douceur sans jamais sortir de la plage.

## 6. Exercices corrigés

### 6.1 Prédire avant d'exécuter

Avec la mini-image `pix` de la section 2 : que vaut le négatif du pixel $(1,2)$ ? Et son seuillage à 128 ?

**Correction.** `pix[1,2]` vaut 200, négatif $255-200 = 55$, seuillage : $200 \ge 128$ donc 255.

### 6.2 Bandes horizontales

Écrire la formule d'une image de bandes horizontales de hauteur 3.

**Correction.** Le pixel ne dépend que de la ligne : `255 * ((i // 3) % 2)`, en compréhension sur `i` et `j`. C'est la formule des bandes verticales avec `i` et `j` échangés.

### 6.3 Fusion de deux images

Deux pixels valent 200 et 180. Que donnent la superposition modulo et la moyenne ?

**Correction.** Modulo : $(200+180) \bmod 256 = 380 - 256 = 124$, plus sombre que les deux départs. Moyenne : $(200+180)//2 = 190$, entre les deux. Pour fusionner deux photos, la moyenne est le bon choix ; le modulo est un effet.

> [!tip]
> **À toi de jouer** : 9 questions vrai/faux, QCM et code à compléter sur les niveaux de gris, le seuillage et le modulo 256, avec correction expliquée après chaque réponse : [quiz interactif](https://netameow.github.io/mes-cours/test?data=jVbLbuREFP2VK0tR3MTpZzrJNAoIDewGNCDBJopUFbu6U8Eud2xXT0LUEgs2rFmwZcFiGj6B3fhP5ks4t8p2N3mJTbperrrn3HPPzX2wCmajKKiCWfDdqD88oY8__0Zfy6rQsSpJVaQzueCRobd31VVugijQOPyNXilpbylRtCh0SUMKTa6LHtV_0Hg6pfAylSbuRfRWp2n-bmBstryLqFQWc9zIV8cyjW1aUpYnNs3x2XGfvjeKD6WKLnODcVFvlrkpsSjtnDJlKp0binNTFVIXqo9wkmB2fh_IYFYVVkWBQnQ_YJNmtExtSamklUyVLUiVFdWbVK3qjYqaTUVLfatStxenuDJiSM-g4dcY_M0Igx8xqOYY3GDwpTQlWcTr6GK2zAOC4jzBs1QiDmsojytVRXgnzotClYCYkLTEjzIz_Cam7lV-tABEn5_gYh05sEgaIxU6W_RL_ZMSlDjCwlQWC6CN6EraCoMenVEY5ynvlhGleoFfJEameVHSjVUkyiu53LnAnYgQmv_GXXA8HEZ0Ohz2-vRGccbw2RtBZl_iin0giqWRKcjLTUxLWTLuqsh1qev3maJEI3UlUtdROG4ozGIMcsYnQtwfEV7qCayJ7Zv_nUY0aVba837lwqeCFeSz4KXHyejildQRRmeAtX2xT9-CihU4I2GWfVkU8i7E2V6_Yefzp_PwSHSQlBc2dExzqasdfUec3MlwSIc8A69HR316vc_iw2eQ9ErqlBIW08df_hzgDH46yiYPVfeVIWG1qU5FRGKMaw9oNBwKjwJXPx3x2IeLNEJ5FXKjuEYSvUKyUFvKxqlOtGItLGXhAuUAq9xe5xaSQQ0WXCKNTmd0OOGXPaDx-LiL9-hxinHUpa75wWn_O8Fvk79tGkKc7tEe3yy2BvRcIs7PA4QTXOCaBp6pNwtZ6TmKPr6SBopo68sVFiLHMheAtwCu1RVwe1iHdNunLzREC6i7GwwbVLdL02mHd9rgnUN3TYZe59kyrd-DZeS3iyfhgqnkZQqHYPrd-yUJ_ApEJYxagMr7-9F6jTh49eVMSjbERDtr5FSJz85oNGZVuHLE0LlgvSn0XDvr3QEElCsV45vmExag202g5wrgIWkJNy6ghyTHSv0X538JZ451CU_r8B8_ynfro5hzEKE2LhH1hld2jBUzLlsFL7RFKwQXFmjb9gwuzHdXqlAhOCEPMmIMcNIeQudctsjAsE8rzF9irm4lPJcbiOPj_1ZzyFEe0LQVIvIyGU678dGr1g-5wl21f_gbZKGGVEEf_kH8ZdN-0AK4v_BcYcLA8uwSTH5KS9QVRLrSFT6KVSojQiZLWVlsS5cdIM-00ZnNOCJ0LxDgwhId_ScP7aH-1b0YQ_NcyMKxtoNFwADQdzqmfFXw_T3fHX2AEXdBAH1Rg5oGAxqDkRHL67qdwV2dBMMRHvbv8hnEb9ETmdv6d3wC33iiy54-1pMXkhcP_2210vRfWGemwSFa7Rxsedh89ScUhk2IB010LphWNc5wun8G2BG5CaJZcGg40_RCEtcM6tlmAA-CA0Vwos6HRicsGYbJOhr7BnFj88qplKsVwMVgIHpMHPa8KfPGGBt7YsvHqxf95RkLBxaEwERM2FowBvhJ0yO8xeBdXt_bWR6v14_yfbH-Fw)
