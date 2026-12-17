# Chapitre 4 : Un sprite à l'écran

> **Dans ce chapitre :** ton personnage apparaît ! Tu découvres les **sprites** (les objets qui bougent librement par-dessus le décor), la mémoire des sprites (**OAM**), et le **DMA**, ces 4 lignes mystérieuses de la NMI qu'on a recopiées depuis le chapitre 2. Tu affiches le personnage de ton template, fait de 4 sprites, et une pièce qui flotte.

[⬅ Chapitre 3](03-hello-world.md) | [Sommaire](README.md) | [Chapitre 5 ➡](05-manette.md)

---

## Le résultat

![Le personnage et une pièce qui flotte](images/04-sprite.png)

Le personnage est immobile (la manette, c'est le chapitre 5), mais la pièce monte et descend doucement : elle est **redessinée à chaque image**.

---

## 4.1 Décor et sprites : deux mondes

Au chapitre 3, on a rempli le **décor** : une grille fixe de 32×30 tuiles. Pratique pour un paysage, mais une tuile de décor est **coincée dans sa case**. Impossible de la déplacer d'un pixel.

Pour tout ce qui bouge (le joueur, les ennemis, les pièces, les tirs…), la NES a les **sprites** :

| | Décor | Sprites |
|---|---|---|
| Position | dans une case de la grille (tous les 8 pixels) | **n'importe où**, au pixel près |
| Nombre | 960 cases | **64** au maximum |
| Taille | 8×8 | 8×8 (ou 8×16, on verra plus tard) |
| Couleur 0 | couleur de fond | **transparente** (on voit le décor à travers) |
| Mémoire | la nametable | l'**OAM** (256 octets) |

64 sprites de 8×8, c'est peu. Ton personnage fait 16×16 pixels : il est donc fait de **4 sprites** collés ensemble (2×2). On appelle ça un **métasprite**.

```
     x        x+8
     ┌────────┬────────┐  y
     │sprite 0│sprite 1│
     │ tête G │ tête D │
     ├────────┼────────┤  y+8
     │sprite 2│sprite 3│
     │corps G │corps D │
     └────────┴────────┘
```

> **La limite à connaître :** le PPU ne peut afficher que **8 sprites sur une même ligne horizontale**. Au-delà, les suivants disparaissent sur cette ligne. Ton personnage en utilise déjà 2 par ligne. On en reparlera quand il y aura des ennemis.

---

## 4.2 L'OAM : la liste des sprites

Le PPU a une petite mémoire dédiée aux sprites : l'**OAM** (*Object Attribute Memory*). 256 octets = 64 sprites × 4 octets. Chaque sprite est décrit par 4 octets, **toujours dans cet ordre** :

| Octet | Contenu |
|-------|---------|
| +0 | **Y** : position verticale (moins 1, voir plus bas) |
| +1 | **tuile** : numéro de la tuile à afficher |
| +2 | **attributs** : palette, miroirs, priorité |
| +3 | **X** : position horizontale |

Les **attributs**, bit par bit :

| Bit | Rôle |
|-----|------|
| 7 | miroir **vertical** (tête en bas) |
| 6 | miroir **horizontal** (regarde de l'autre côté) |
| 5 | priorité : 0 = devant le décor, 1 = **derrière** le décor |
| 4-2 | inutilisés |
| 1-0 | numéro de **palette de sprite** (0 à 3) |

Deux détails qui piègent tout le monde :

- **Le Y est décalé d'une ligne.** Le PPU affiche un sprite une ligne **plus bas** que la valeur écrite. Pour afficher un sprite en y = 100, on écrit 99. D'où le `sbc #1` que tu vas voir partout.
- **Pour cacher un sprite**, on met son Y hors de l'écran (240 ou plus). C'est pour ça que le Reset remplit l'OAM avec des `$FF` depuis le chapitre 2.

---

## 4.3 Le tampon OAM et le DMA

On pourrait écrire dans l'OAM du PPU octet par octet (registres `OAMADDR` / `OAMDATA`), mais c'est lent et peu fiable. Tous les jeux NES font autrement :

1. On garde une **copie de l'OAM en RAM**, dans la page `$0200`. C'est notre variable `oam`, déclarée dans `ram.asm` depuis le chapitre 2 (256 octets, segment `OAM`).
2. La boucle principale **écrit dans cette copie**, tranquillement, quand elle veut.
3. Pendant le vblank, la NMI **envoie toute la copie au PPU d'un seul coup** : c'est le **DMA** (*Direct Memory Access*).

Et ce DMA, tu l'as déjà tapé trois fois :

```asm
    lda #0                  ; A = 0
    sta OAMADDR             ; adresse de départ dans l'OAM = 0
    lda #>oam               ; A = $02 (page du tampon oam)
    sta OAMDMA              ; copie $0200-$02FF dans l'OAM du PPU
```

Écrire `$02` dans `OAMDMA` (`$4014`) dit à la console : « copie les 256 octets de `$0200` à `$02FF` dans l'OAM du PPU ». Le CPU est mis en pause pendant la copie (environ 513 cycles, une petite partie du vblank).

> **À retenir :** pour bouger un sprite, **tu écris juste dans `oam`**. La NMI fait le reste, à chaque image.

---

## 4.4 Les dessins des sprites

Dans notre `nes.cfg`, les sprites prennent leurs tuiles dans la table de motifs `$0000` (segment `SPRCHR`), parce que le bit 3 de `PPUCTRL_GAME` vaut 0.

Le personnage et la pièce sont **ceux de ton template**. Ouvre `nes_template/src/chr.asm` et copie les tuiles `$00` à `$09` : tout ce qui suit la ligne `.segment "SPRCHR"`, jusqu'au bloc de commentaire « Table de motifs $1000 : DÉCOR » (non compris). Dans ton `chr.asm`, colle-les juste **sous** ta ligne `.segment "SPRCHR"`, qui était suivie de rien depuis le chapitre 3. La police reste dans `BGCHR`, sans changement.

Pour mémoire, voici le personnage, dessiné avec la macro `TILE` (1 = contour, 2 = corps, 3 = peau) :

```
   ....11111111....      <- $01 | $02  (tête)
   ...1222222221...
   ..122222222221..
   ..122333333331..
   ..123333313131..
   ..123333313131..
   ..123333333331..
   ...1233333331...
   ..112222222211..      <- $03 | $04  (corps au repos)
   .12222222222221.
   .13222222222231.
   .11222222222211.
   ..122222222221..
   ...1111111111...
   ...1221..1221...
   ...1111..1111...
```

Et le plan des tuiles, qu'on range dans des constantes (dans `constants.inc`) :

```asm
; --- Tuiles de sprites (table de motifs $0000), voir chr.asm ---
SPR_HEAD_L     = $01    ; tuile de la tête, moitié gauche
SPR_HEAD_R     = $02    ; tuile de la tête, moitié droite
SPR_LEGS_IDLE  = $03    ; corps au repos, moitié gauche (+ $04 pour la moitié droite)
SPR_LEGS_RUN   = $05    ; corps en course, moitié gauche (+ $06)
SPR_LEGS_JUMP  = $07    ; corps en saut, moitié gauche (+ $08)
SPR_COIN       = $09    ; tuile de la pièce
```

---

## 4.5 Les palettes des sprites

Les 16 derniers octets de la table `palettes` (en `$3F10`) sont les 4 palettes de sprites. Remplace ta table de palettes par celle-ci (dans `data.asm`) :

```asm
palettes:                   ; étiquette : début de la table des 32 couleurs
    ; --- Fond ---
    .byte $21, $30, $10, $0F    ; palette fond 0 : ciel bleu, texte blanc
    .byte $21, $38, $28, $18    ; palette fond 1 : jaune
    .byte $21, $2A, $1A, $0A    ; palette fond 2 : vert
    .byte $21, $0F, $00, $10    ; palette fond 3 : gris
    ; --- Sprites ---
    .byte $21, $0F, $16, $36    ; palette sprite 0 : joueur (contour noir, corps rouge, peau)
    .byte $21, $28, $38, $18    ; palette sprite 1 : pièce (jaune, jaune clair, jaune foncé)
    .byte $21, $0F, $12, $36    ; palette sprite 2 : joueur en bleu (exercices)
    .byte $21, $0F, $1A, $36    ; palette sprite 3 : joueur en vert (exercices)
```

Le fond devient bleu ciel (`$21`). Pour les sprites, la **couleur 0 est toujours transparente** : la valeur qu'on y met n'a aucune importance (on remet `$21` par habitude). Seules les couleurs 1, 2 et 3 comptent.

---

## 4.6 Étape 1 : un seul sprite, à la main

Avant d'écrire des routines, on affiche **un** sprite, la pièce, avec 8 lignes toutes bêtes. Ajoute dans `constants.inc` :

```asm
; --- Index des sprites dans le tampon OAM (4 octets par sprite) ---
OAM_PLAYER = 0 * 4      ; sprites 0 à 3 : le joueur (2x2 tuiles), à partir de l'octet 0
OAM_COIN   = 4 * 4      ; sprite 4      : la pièce, à partir de l'octet 16

; --- Positions de départ (en pixels) ---
PLAYER_START_X = 112    ; position X du joueur (coin haut-gauche du dessin 16x16)
PLAYER_START_Y = 120    ; position Y du joueur
COIN_X         = 144    ; position X de la pièce
COIN_Y         = 124    ; position Y de la pièce (avant le flottement)
```

`OAM_COIN = 4 * 4` : le sprite n°4 commence à l'octet 16 du tampon (chaque sprite fait 4 octets). En nommant ces positions, on sait toujours quel sprite appartient à qui.

Puis, dans le Reset, juste après `PRINT msg_title` (écran encore éteint, mais c'est juste de la RAM, ça marcherait n'importe quand) :

```asm
    ; --- Étape 1 : la pièce, écrite à la main dans le tampon OAM ---
    lda #COIN_Y - 1         ; A = Y de la pièce, moins 1
    sta oam + OAM_COIN + 0  ; octet 0 : Y
    lda #SPR_COIN           ; A = numéro de la tuile pièce
    sta oam + OAM_COIN + 1  ; octet 1 : tuile
    lda #%00000001          ; A = attributs : palette sprite 1, pas de miroir
    sta oam + OAM_COIN + 2  ; octet 2 : attributs
    lda #COIN_X             ; A = X de la pièce
    sta oam + OAM_COIN + 3  ; octet 3 : X
```

`oam + OAM_COIN + 2`, c'est une **adresse calculée par ca65** : l'adresse de `oam`, plus 16, plus 2. Aucun calcul n'est fait pendant le jeu.

Compile : la pièce apparaît. Tu viens d'afficher ton premier sprite !

> **Motif : écrire un sprite**
> ```asm
>     lda #Y - 1
>     sta oam + N*4 + 0
>     lda #TUILE
>     sta oam + N*4 + 1
>     lda #ATTRIBUTS
>     sta oam + N*4 + 2
>     lda #X
>     sta oam + N*4 + 3
> ```

---

## 4.7 Étape 2 : le joueur, 4 sprites

Le joueur va bouger : sa position doit être dans des **variables**. Ajoute dans `ram.asm`, en page zéro :

```asm
; --- Joueur ---
player_x:        .res 1     ; réserve 1 octet : position X du joueur en pixels
player_y:        .res 1     ; réserve 1 octet : position Y du joueur en pixels
```

Puis crée `player.asm`, avec deux routines. La première place le joueur au départ :

```asm
; =============================================================================
;  player.asm - Le joueur : un personnage de 16x16 pixels = 4 sprites (2x2)
; =============================================================================

.segment "CODE"             ; le code qui suit va dans la ROM programme

.proc InitPlayer            ; début de la procédure InitPlayer
    lda #PLAYER_START_X     ; A = position X de départ
    sta player_x            ; place le joueur en X
    lda #PLAYER_START_Y     ; A = position Y de départ
    sta player_y            ; place le joueur en Y
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure InitPlayer
```

La seconde **dessine** le joueur : elle remplit les 16 octets de ses 4 sprites dans le tampon. Voici le plan des 16 octets :

```
 oam + OAM_PLAYER + ...
   sprite 0 (haut-gauche) :  +0 Y    +1 tuile   +2 attr   +3 X
   sprite 1 (haut-droit)  :  +4 Y    +5 tuile   +6 attr   +7 X
   sprite 2 (bas-gauche)  :  +8 Y    +9 tuile  +10 attr  +11 X
   sprite 3 (bas-droit)   : +12 Y   +13 tuile  +14 attr  +15 X
```

L'astuce : les deux sprites du haut ont le **même Y**, les deux de gauche le **même X**. On calcule chaque valeur une fois, et on la range deux fois.

```asm
.proc DrawPlayer            ; début de la procédure DrawPlayer
    ; --- Les Y : ligne du haut et ligne du bas ---
    lda player_y            ; A = y du joueur
    sec                     ; met la retenue à 1 avant la soustraction
    sbc #1                  ; - 1 : le PPU affiche les sprites 1 ligne plus bas
    sta oam + OAM_PLAYER + 0  ; Y du sprite 0 (haut-gauche)
    sta oam + OAM_PLAYER + 4  ; Y du sprite 1 (haut-droit)
    clc                     ; efface la retenue avant l'addition
    adc #8                  ; + 8 pixels : une tuile plus bas
    sta oam + OAM_PLAYER + 8  ; Y du sprite 2 (bas-gauche)
    sta oam + OAM_PLAYER + 12 ; Y du sprite 3 (bas-droit)

    ; --- Les X : colonne de gauche et colonne de droite ---
    lda player_x            ; A = x du joueur
    sta oam + OAM_PLAYER + 3  ; X du sprite 0 (haut-gauche)
    sta oam + OAM_PLAYER + 11 ; X du sprite 2 (bas-gauche)
    clc                     ; efface la retenue avant l'addition
    adc #8                  ; + 8 pixels : une tuile plus à droite
    sta oam + OAM_PLAYER + 7  ; X du sprite 1 (haut-droit)
    sta oam + OAM_PLAYER + 15 ; X du sprite 3 (bas-droit)

    ; --- Les tuiles ---
    lda #SPR_HEAD_L         ; A = tuile tête moitié gauche
    sta oam + OAM_PLAYER + 1  ; tuile du sprite 0
    lda #SPR_HEAD_R         ; A = tuile tête moitié droite
    sta oam + OAM_PLAYER + 5  ; tuile du sprite 1
    lda #SPR_LEGS_IDLE      ; A = tuile corps moitié gauche
    sta oam + OAM_PLAYER + 9  ; tuile du sprite 2
    lda #SPR_LEGS_IDLE + 1  ; A = tuile corps moitié droite (la suivante)
    sta oam + OAM_PLAYER + 13 ; tuile du sprite 3

    ; --- Les attributs : palette sprite 0, pas de miroir ---
    lda #%00000000          ; A = attributs
    sta oam + OAM_PLAYER + 2  ; attributs du sprite 0
    sta oam + OAM_PLAYER + 6  ; attributs du sprite 1
    sta oam + OAM_PLAYER + 10 ; attributs du sprite 2
    sta oam + OAM_PLAYER + 14 ; attributs du sprite 3
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure DrawPlayer
```

Remarque les deux motifs de calcul :

- `sec` puis `sbc #1` : **toujours `sec` avant une soustraction** (sinon le résultat peut être faux de 1).
- `clc` puis `adc #8` : **toujours `clc` avant une addition**.

> **Motif : addition et soustraction 8 bits**
> ```asm
>     clc             ;        sec
>     adc #valeur     ;        sbc #valeur
> ```
> Oublier le `clc` ou le `sec`, c'est le bug n°2 du débutant (après le `#` oublié). Le résultat est parfois faux de 1, et seulement parfois : bonne chance pour le trouver !

---

## 4.8 Étape 3 : redessiner à chaque image

Pour que les sprites suivent les variables, il faut les redessiner **à chaque image**. C'est le rôle de la boucle principale :

```asm
.proc MainLoop              ; début de la procédure MainLoop
    jsr DrawPlayer          ; écrit les 4 sprites du joueur dans le tampon OAM
    jsr DrawCoin            ; écrit le sprite de la pièce dans le tampon OAM

    lda frame_count         ; A = valeur actuelle du compteur d'images
@wait_nmi:                  ; étiquette : boucle d'attente
    cmp frame_count         ; la NMI a-t-elle changé frame_count ?
    beq @wait_nmi           ; pas encore : on attend
    jmp MainLoop            ; nouvelle image : on recommence
.endproc                    ; fin de la procédure MainLoop
```

Et la pièce passe dans une routine, avec un bonus : elle **flotte**. Supprime le code de l'étape 1 dans le Reset, et ajoute à la fin de `player.asm` :

```asm
.proc DrawCoin              ; début de la procédure DrawCoin
    lda frame_count         ; A = compteur d'images
    lsr a                   ; / 2
    lsr a                   ; / 4
    lsr a                   ; / 8 : la valeur change toutes les 8 images
    and #%00000111          ; garde 0 à 7 : position dans la table
    tax                     ; X = position dans la table
    lda #COIN_Y - 1         ; A = Y de base de la pièce (- 1, comme toujours)
    clc                     ; efface la retenue avant l'addition
    adc coin_bob, x         ; + le décalage n°X de la table (0 à 3 pixels)
    sta oam + OAM_COIN + 0  ; octet 0 : Y
    lda #SPR_COIN           ; A = tuile de la pièce
    sta oam + OAM_COIN + 1  ; octet 1 : tuile
    lda #%00000001          ; A = attributs : palette sprite 1
    sta oam + OAM_COIN + 2  ; octet 2 : attributs
    lda #COIN_X             ; A = X de la pièce
    sta oam + OAM_COIN + 3  ; octet 3 : X
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure DrawCoin
```

Avec la table, dans `data.asm` :

```asm
; --- Flottement de la pièce : décalage vertical, en pixels ---
coin_bob:                   ; étiquette : 8 décalages, parcourus en boucle
    .byte 0, 1, 2, 3, 3, 2, 1, 0 ; monte doucement, puis redescend
```

**Nouveau motif : l'animation par table.** `lsr a` décale tous les bits vers la droite, c'est-à-dire **divise par 2**. Trois `lsr`, c'est diviser par 8 : `frame_count / 8` avance d'un cran toutes les 8 images. Le `and #%00000111` le fait tourner en boucle de 0 à 7. On s'en sert comme index dans une table de décalages. Résultat : une animation de 64 images (8 crans × 8 images), un peu plus d'une seconde.

> **Motif : animation par table**
> ```asm
>     lda frame_count
>     lsr a           ; (autant de lsr que nécessaire pour ralentir)
>     lsr a
>     lsr a
>     and #%00000111  ; taille de la table - 1 (puissance de 2)
>     tax
>     lda table, x
> ```

Enfin, dans le Reset, appelle `jsr InitPlayer` juste avant d'allumer l'écran, et ajoute `.include "player.asm"` dans la liste des modules. Mets aussi à jour le titre dans `data.asm` :

```asm
msg_title:                  ; étiquette : titre
    .word NAMETABLE_0 + 4 * 32 + 6      ; ligne 4, colonne 6
    .byte "CHAPITRE 4 : SPRITES", 0     ; 20 caractères
```

---

## 4.9 Récapitulatif des changements

| Fichier | Changement |
|---------|------------|
| `chr.asm` | les tuiles `$00`-`$09` du template dans `SPRCHR` |
| `constants.inc` | `OAM_PLAYER`, `OAM_COIN`, `SPR_*`, positions |
| `ram.asm` | `player_x`, `player_y` |
| `data.asm` | palettes de sprites, `coin_bob`, nouveau titre |
| `player.asm` | **nouveau** : `InitPlayer`, `DrawPlayer`, `DrawCoin` |
| `main.asm` | `jsr InitPlayer` dans le Reset, 2 `jsr` dans `MainLoop`, `.include "player.asm"` |

Le Reset de `main.asm`, après la 2e attente de vblank, ressemble maintenant à ça :

```asm
    ; --- Le PPU est prêt : on remplit la VRAM (écran encore éteint) ---
    jsr LoadPalettes        ; copie les 32 couleurs dans le PPU
    jsr ClearNametable      ; remplit l'écran de tuiles vides
    PRINT msg_title         ; affiche le titre

    ; --- Initialisation du jeu ---
    jsr InitPlayer          ; place le joueur à sa position de départ

    ; --- Allume l'écran ---
    ; (inchangé)
```

Et la fin du fichier :

```asm
.include "player.asm"       ; inclut le joueur et la pièce
.include "text.asm"         ; inclut LoadPalettes, ClearNametable, PrintText
.include "data.asm"         ; inclut les données (palettes, textes, tables)
.include "chr.asm"          ; inclut les graphismes (sprites + police)
```

Le code complet est dans `code/04-sprite/`.

---

## 4.10 Si ça ne marche pas

| Symptôme | Cause probable |
|----------|----------------|
| Aucun sprite | Le bit 4 de `PPUMASK` (sprites) est à 0, ou le DMA manque dans la NMI |
| Des carrés de couleur à la place du personnage | Les tuiles ne sont pas dans `SPRCHR`, ou le bit 3 de `PPUCTRL` vaut 1 (table `$1000`) |
| Le personnage est « découpé », les morceaux décalés | Un `+ 8` oublié, ou un mauvais numéro d'octet (`+7` au lieu de `+11`…) |
| Les couleurs sont fausses | Mauvais numéro de palette dans les attributs, ou palettes de sprites mal remplies |
| Un sprite parasite en haut à gauche | Un sprite resté à Y = 0 : le Reset doit remplir `oam` avec `$FF` |

---

## 4.11 Exercices

1. **Déplace-les.** Change `PLAYER_START_X`, `PLAYER_START_Y`, `COIN_X` et `COIN_Y`. Mets le personnage tout en bas à droite.
2. **Changement de palette.** Mets les attributs de la pièce à `%00000000` (palette 0). Puis mets ceux du personnage à `%00000010` (palette 2), puis `%00000011`.
3. **Regarde à gauche.** Fais regarder le personnage vers la gauche. Attention : activer le miroir (bit 6) retourne **chaque tuile**, mais ne les échange pas de place !
4. **La tête en bas.** Affiche le personnage à l'envers avec le bit 7. Même piège.
5. **Deux pièces.** Ajoute une deuxième pièce (le sprite n°5), qui flotte en décalé.
6. **Derrière le décor.** Place la pièce sur le « 4 » du titre (`COIN_X = 120`, `COIN_Y = 32`) et mets le bit 5 de ses attributs. Elle passe **derrière** les lettres, mais reste visible dans les trous.

### Solutions

<details>
<summary>Exercice 3 : regarder à gauche</summary>

Avec le seul bit 6, chaque moitié est retournée sur place : la moitié gauche de la tête se retrouve… à gauche, mais à l'envers. Le personnage est « coupé en deux ». Il faut **aussi échanger les colonnes** : la tuile de droite va à gauche, et inversement. Dans `DrawPlayer`, remplace les tuiles et les attributs par :

```asm
    ; --- Les tuiles, colonnes échangées ---
    lda #SPR_HEAD_R         ; A = tuile tête moitié DROITE
    sta oam + OAM_PLAYER + 1  ; placée à GAUCHE (sprite 0)
    lda #SPR_HEAD_L         ; A = tuile tête moitié GAUCHE
    sta oam + OAM_PLAYER + 5  ; placée à DROITE (sprite 1)
    lda #SPR_LEGS_IDLE + 1  ; A = tuile corps moitié droite
    sta oam + OAM_PLAYER + 9  ; placée à gauche (sprite 2)
    lda #SPR_LEGS_IDLE      ; A = tuile corps moitié gauche
    sta oam + OAM_PLAYER + 13 ; placée à droite (sprite 3)

    ; --- Les attributs : bit 6 = miroir horizontal ---
    lda #%01000000          ; A = attributs : palette 0 + miroir horizontal
```

Au chapitre 5, on choisira entre les deux versions selon la direction de la manette.
</details>

<details>
<summary>Exercice 4 : la tête en bas</summary>

Cette fois, ce sont les **lignes** qu'il faut échanger : la tête va en bas, le corps en haut.

```asm
    lda #SPR_LEGS_IDLE      ; corps gauche...
    sta oam + OAM_PLAYER + 1  ; ...en haut à gauche (sprite 0)
    lda #SPR_LEGS_IDLE + 1  ; corps droit...
    sta oam + OAM_PLAYER + 5  ; ...en haut à droite (sprite 1)
    lda #SPR_HEAD_L         ; tête gauche...
    sta oam + OAM_PLAYER + 9  ; ...en bas à gauche (sprite 2)
    lda #SPR_HEAD_R         ; tête droite...
    sta oam + OAM_PLAYER + 13 ; ...en bas à droite (sprite 3)

    lda #%10000000          ; A = attributs : palette 0 + miroir vertical
```
</details>

<details>
<summary>Exercice 5 : deux pièces</summary>

Dans `constants.inc` :

```asm
OAM_COIN2  = 5 * 4      ; sprite 5 : la deuxième pièce, à partir de l'octet 20
COIN2_X    = 80         ; position X de la deuxième pièce
```

À la fin de `DrawCoin` (avant le `rts`), on refait la même chose pour le sprite 5, avec un index de table décalé de 4 crans pour qu'elle monte quand l'autre descend :

```asm
    txa                     ; A = position dans la table (X n'a pas changé)
    clc                     ; efface la retenue avant l'addition
    adc #4                  ; décale de 4 crans (une demi-oscillation)
    and #%00000111          ; reste entre 0 et 7
    tax                     ; X = nouvelle position dans la table
    lda #COIN_Y - 1         ; A = Y de base
    clc                     ; efface la retenue avant l'addition
    adc coin_bob, x         ; + le décalage
    sta oam + OAM_COIN2 + 0 ; Y
    lda #SPR_COIN           ; tuile de la pièce
    sta oam + OAM_COIN2 + 1 ; tuile
    lda #%00000001          ; palette sprite 1
    sta oam + OAM_COIN2 + 2 ; attributs
    lda #COIN2_X            ; X de la deuxième pièce
    sta oam + OAM_COIN2 + 3 ; X
```
</details>

<details>
<summary>Exercice 6 : derrière le décor</summary>

```asm
    lda #%00100001          ; A = attributs : derrière le décor (bit 5) + palette 1
```

Le sprite est caché par les pixels **non transparents** du décor (les lettres), mais reste visible là où le décor a la couleur 0. C'est comme ça qu'on fait passer un personnage derrière un buisson ou une grille.
</details>

---

## 4.12 Répète-le

Pars de ton `essai3` (ou d'une copie du chapitre 3). Copie seulement les tuiles du template dans `chr.asm`, et, de mémoire :

- [ ] Les palettes de sprites (couleur 0 transparente)
- [ ] `OAM_PLAYER`, `OAM_COIN` : numéro de sprite × 4
- [ ] Le motif « écrire un sprite » : Y − 1, tuile, attributs, X
- [ ] `DrawPlayer` : Y − 1 ×2, Y + 7 ×2, X ×2, X + 8 ×2, 4 tuiles, 4 attributs
- [ ] `DrawCoin` avec le motif « animation par table »
- [ ] `MainLoop` : les `jsr Draw…`, puis l'attente de la NMI
- [ ] Le DMA dans la NMI : `OAMADDR` = 0, `>oam` → `OAMDMA`

---

## Pour creuser *(facultatif)*

- [L'OAM](https://www.nesdev.org/wiki/PPU_OAM) : le détail des 4 octets, et les sprites 8×16.
- [L'évaluation des sprites](https://www.nesdev.org/wiki/PPU_sprite_evaluation) : pourquoi 8 sprites par ligne, et comment les jeux font « clignoter » les sprites pour contourner la limite.
- [Le DMA](https://www.nesdev.org/wiki/PPU_registers#OAMDMA) : `$4014` en détail.

---

[⬅ Chapitre 3](03-hello-world.md) | [Sommaire](README.md) | [Chapitre 5 : La manette ➡](05-manette.md)
