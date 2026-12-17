# Chapitre 6 : Dessiner un niveau

> **Dans ce chapitre :** fini l'écran bleu avec du texte, place à un vrai décor : murs de briques, plateformes, herbe, terre et nuages. Tu découvres les **métatuiles** (des blocs de 16×16 pixels), tu écris la carte du niveau sous forme de **tableau lisible**, et la routine `LoadLevel` la dessine à l'écran, couleurs comprises.

[⬅ Chapitre 5](05-manette.md) | [Sommaire](README.md) | [Chapitre 7 ➡](07-gravite.md)

---

## Le résultat

![Le niveau du template, avec le joueur et la pièce](images/06-niveau.png)

C'est le niveau de ton template. Le joueur se déplace toujours comme au chapitre 5 : il **traverse les murs**, car il ne sait pas encore ce qu'est un mur. Ça viendra au chapitre 8. Mais pour que ce soit possible, il faut une carte du niveau que le programme sait **lire**. C'est ce qu'on construit ici.

---

## 6.1 Le problème : 960 cases

Au chapitre 3, on a vu que l'écran est une grille de **32 × 30 = 960 tuiles** de 8×8. Pour dessiner un niveau, on pourrait écrire 960 numéros de tuiles. Mais :

- **C'est énorme.** 960 octets par écran. Ta ROM fait 16 Ko : à peine 17 écrans, sans le code.
- **C'est illisible.** Une brique, c'est 4 tuiles. Un nuage aussi. Impossible de « voir » le niveau dans le code.
- **Les couleurs ne suivent pas.** La table d'attributs (la fin de la nametable) choisit la palette par **zones de 16×16 pixels**, pas tuile par tuile.

La solution de presque tous les jeux NES : la **métatuile**. Un bloc de **2×2 tuiles** (16×16 pixels), qu'on utilise comme une seule brique de LEGO.

```
 une métatuile "BRIQUE" =  ┌──────┬──────┐
                           │ $03  │ $03  │   4 tuiles,
                           ├──────┼──────┤   1 seule palette (2)
                           │ $03  │ $03  │
                           └──────┴──────┘
```

L'écran fait 256×240 pixels, donc **16 × 15 métatuiles = 240 octets**. Quatre fois moins. Et chaque métatuile tombe pile sur une zone de couleur de 16×16 : chaque bloc a sa palette, sans prise de tête.

---

## 6.2 Les tuiles du décor

Le décor a besoin de ses propres tuiles. Ouvre `nes_template/src/chr.asm` et copie les 8 tuiles du début de `BGCHR` (de `$00` le ciel à `$07` le nuage bas-droit) **au début** de la section `BGCHR` de ton `chr.asm`, avant la police :

| Tuile | Dessin | Palette prévue |
|-------|--------|----------------|
| `$00` | ciel (vide) | 0 |
| `$01` | herbe (haut du sol) | 1 |
| `$02` | terre | 1 |
| `$03` | brique | 2 |
| `$04`-`$07` | nuage (4 quarts) | 0 |

La police, elle, ne bouge pas : grâce à `TILE_AT`, chaque lettre reste à son code ASCII (`A` en `$41`…). Les tuiles `$08` à `$20` restent vides.

Un seul changement : l'étiquette `font_start` marque maintenant le début de **toute** la table du décor, plus seulement de la police. Renomme-la `bg_start`, dans `BGCHR` **et** dans la macro `TILE_AT` :

```asm
.macro TILE_AT n            ; début de la macro TILE_AT
    .res (n) * 16 - (* - bg_start), $00 ; remplit de zéros jusqu'à la tuile n
.endmacro                   ; fin de la macro TILE_AT
```

```asm
.segment "BGCHR"            ; table de motifs du fond ($1000)
bg_start:                   ; étiquette : tuile $00 (sert de repère à TILE_AT)

; $00 : ciel (vide => couleur de fond)
TILE "........", \
     ...
```

---

## 6.3 Les palettes du décor

Les 4 palettes de fond changent (dans `data.asm`) :

```asm
palettes:                   ; étiquette : début de la table des 32 couleurs
    ; --- Fond ---
    .byte $21, $30, $31, $0F    ; palette fond 0 : ciel / nuages (fond bleu, blanc, bleu clair, noir)
    .byte $21, $1A, $17, $07    ; palette fond 1 : herbe / terre (vert, brun, brun foncé)
    .byte $21, $16, $27, $0F    ; palette fond 2 : briques (rouge, orange, joints noirs)
    .byte $21, $0F, $00, $10    ; palette fond 3 : libre
    ; --- Sprites ---
    .byte $21, $0F, $16, $36    ; palette sprite 0 : joueur (contour noir, corps rouge, peau)
    .byte $21, $28, $38, $18    ; palette sprite 1 : pièce (jaune, jaune clair, jaune foncé)
    .byte $21, $0F, $12, $36    ; palette sprite 2 : joueur en bleu (bouton A)
    .byte $21, $0F, $1A, $36    ; palette sprite 3 : joueur en vert
```

La palette 0 garde du blanc en couleur 1 : le texte (dessiné en couleur 1) reste blanc sur le ciel.

---

## 6.4 Définir les métatuiles

Une métatuile, c'est 6 informations : ses 4 tuiles, sa palette, et ses propriétés (solide ou pas). On pourrait les ranger « par métatuile » (6 octets pour le ciel, puis 6 pour l'herbe…). Mais en 6502, il y a bien plus simple : **une table par information**, et le numéro de la métatuile sert d'index.

Dans `data.asm` :

```asm
; -----------------------------------------------------------------------------
;  Métatuiles - rangées "en colonnes" (une table par propriété).
;  C'est l'organisation la plus efficace en 6502 : lda table, y
;  L'ordre doit correspondre à l'.enum Metatile de constants.inc.
;
;               SKY   GRASS DIRT  BRICK CLOUD
; -----------------------------------------------------------------------------
mt_tl:    .byte $00,  $01,  $02,  $03,  $04     ; tuile haut-gauche de chaque métatuile
mt_tr:    .byte $00,  $01,  $02,  $03,  $05     ; tuile haut-droite de chaque métatuile
mt_bl:    .byte $00,  $02,  $02,  $03,  $06     ; tuile bas-gauche de chaque métatuile
mt_br:    .byte $00,  $02,  $02,  $03,  $07     ; tuile bas-droite de chaque métatuile
mt_pal:   .byte 0,    1,    1,    2,    0       ; palette de fond (0-3) de chaque métatuile
mt_flags: .byte 0,    MT_FLAG_SOLID, MT_FLAG_SOLID, MT_FLAG_SOLID, 0 ; solide ? (servira au chapitre 8)
```

Lis-le **en colonnes** : la colonne GRASS dit « herbe en haut (`$01 $01`), terre en bas (`$02 $02`), palette 1, solide ». Pour obtenir la tuile haut-gauche de la métatuile n°Y, une seule instruction : `lda mt_tl, y`. Pas de multiplication, pas de calcul d'adresse.

> **Motif : tables en colonnes**
> ```asm
>     ldy numero          ; numéro de l'objet
>     lda table_info1, y  ; son information n°1
>     lda table_info2, y  ; son information n°2
> ```
> Tu reverras ce motif partout : ennemis, objets, animations…

Les numéros des métatuiles, eux, vont dans `constants.inc`, avec une **énumération** :

```asm
; --- Métatuiles (blocs 16x16 du niveau), voir data.asm ---
.enum Metatile          ; début de l'énumération des métatuiles (numéros à partir de 0)
    SKY                 ; Metatile::SKY   = 0 : ciel (traversable)
    GRASS               ; Metatile::GRASS = 1 : herbe (solide)
    DIRT                ; Metatile::DIRT  = 2 : terre (solide)
    BRICK               ; Metatile::BRICK = 3 : brique (solide)
    CLOUD               ; Metatile::CLOUD = 4 : nuage décoratif (traversable)
.endenum                ; fin de l'énumération Metatile

MT_FLAG_SOLID = %00000001   ; bit 0 des drapeaux d'une métatuile : 1 = bloc solide
```

`.enum` numérote automatiquement : 0, 1, 2… On écrit `Metatile::BRICK` au lieu de `3`. Si tu ajoutes une métatuile, ajoute-la **à la fin** de l'enum **et** à la fin de chaque table : l'ordre doit être le même partout.

---

## 6.5 La carte du niveau

Et voici le moment agréable : on **dessine** le niveau dans le code. Pour que la carte soit lisible, on crée des alias de 2 caractères :

```asm
; -----------------------------------------------------------------------------
;  Carte du niveau : 16 blocs de large x 15 de haut (= l'écran 256x240)
; -----------------------------------------------------------------------------
__ = Metatile::SKY          ; alias court "__" = métatuile ciel
GR = Metatile::GRASS        ; alias court "GR" = métatuile herbe
DT = Metatile::DIRT         ; alias court "DT" = métatuile terre
BR = Metatile::BRICK        ; alias court "BR" = métatuile brique
CL = Metatile::CLOUD        ; alias court "CL" = métatuile nuage

level_map:                  ; étiquette : début de la carte (1 octet = 1 bloc 16x16)
    ;     0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15
    .byte BR,__,__,__,__,__,__,__,__,__,__,__,__,__,__,BR   ; ligne 0 : murs de briques sur les côtés
    .byte BR,__,__,CL,__,__,__,__,__,__,CL,__,__,__,__,BR   ; ligne 1 : deux nuages
    .byte BR,__,__,__,__,__,__,CL,__,__,__,__,__,__,__,BR   ; ligne 2 : un nuage
    .byte BR,__,__,__,__,__,__,__,__,__,__,__,__,__,__,BR   ; ligne 3 : ciel
    .byte BR,__,__,__,__,__,__,__,__,__,__,__,__,__,__,BR   ; ligne 4 : ciel
    .byte BR,__,__,__,__,__,__,__,__,BR,BR,BR,__,__,__,BR   ; ligne 5 : plateforme de 3 briques
    .byte BR,__,__,__,__,__,__,__,__,__,__,__,__,__,__,BR   ; ligne 6 : ciel
    .byte BR,__,__,__,__,BR,BR,BR,__,__,__,__,__,__,__,BR   ; ligne 7 : plateforme de 3 briques
    .byte BR,__,__,__,__,__,__,__,__,__,__,__,__,__,__,BR   ; ligne 8 : ciel
    .byte BR,__,BR,BR,BR,__,__,__,__,__,__,BR,BR,__,__,BR   ; ligne 9 : deux plateformes
    .byte BR,__,__,__,__,__,__,__,__,__,__,__,__,__,__,BR   ; ligne 10 : ciel
    .byte BR,__,__,__,__,__,__,BR,BR,__,__,__,__,__,__,BR   ; ligne 11 : plateforme de 2 briques
    .byte BR,__,__,__,__,__,__,__,__,__,__,__,__,__,__,BR   ; ligne 12 : ciel
    .byte BR,GR,GR,GR,GR,GR,GR,GR,GR,GR,GR,GR,GR,GR,GR,BR   ; ligne 13 : sol en herbe
    .byte BR,DT,DT,DT,DT,DT,DT,DT,DT,DT,DT,DT,DT,DT,DT,BR   ; ligne 14 : terre sous l'herbe
    ; Ligne 15 "fantôme" : lue par le calcul des attributs (dernière rangée).
    ; Doit rester présente.
    .byte __,__,__,__,__,__,__,__,__,__,__,__,__,__,__,__   ; ligne 15 : fantôme (hors écran)
```

Plisse les yeux : tu **vois** le niveau. Modifier le niveau, c'est modifier ce tableau, rien d'autre.

La **ligne 15 « fantôme »** n'est jamais affichée (l'écran s'arrête à la ligne 14). On verra en 6.7 pourquoi elle doit exister quand même.

> **À retenir :** le bloc en colonne `c`, ligne `l` est à l'index **`l × 16 + c`** dans `level_map`. Ce calcul servira beaucoup au chapitre 8, pour savoir sur quel bloc marche le joueur.

---

## 6.6 `LoadLevel`, partie 1 : les tuiles

Il faut maintenant transformer ces 240 octets en 960 tuiles dans la nametable. La difficulté : la nametable se remplit **ligne de tuiles par ligne de tuiles** (32 tuiles de large), alors qu'une ligne de métatuiles fait **2** lignes de tuiles de haut.

```
 ligne de métatuiles :   [BR ] [__ ] [__ ] [CL ] ...
                          │      │     │     │
 ligne de tuiles n°1 :   TL TR  TL TR TL TR TL TR ...   ← moitiés hautes des 16 blocs
 ligne de tuiles n°2 :   BL BR  BL BR BL BR BL BR ...   ← moitiés basses des 16 blocs
```

On parcourt donc chaque ligne de métatuiles **deux fois** : une fois pour écrire les moitiés hautes (`mt_tl`, `mt_tr`), une fois pour les moitiés basses (`mt_bl`, `mt_br`). Et comme `PPUDATA` avance tout seul d'une case après chaque écriture, il suffit d'écrire les tuiles **dans l'ordre**, sans jamais recalculer l'adresse.

Crée `level.asm` :

```asm
; =============================================================================
;  level.asm - Affichage du décor (à appeler écran éteint, dans RESET)
;
;  Le niveau est une carte de 16 x 15 MÉTATUILES (blocs de 16x16 pixels =
;  2x2 tuiles). Avantages sur NES :
;    - 240 octets au lieu de 960 pour une nametable complète
;    - un bloc 16x16 correspond exactement à une case d'attribut (palette)
;    - la même carte servira pour l'affichage ET pour les collisions
; =============================================================================

.segment "CODE"             ; le code qui suit va dans la ROM programme

; -----------------------------------------------------------------------------
;  LoadLevel - dessine level_map dans la nametable 0 + sa table d'attributs
;  Détruit : A, X, Y, tmp0, tmp1
; -----------------------------------------------------------------------------
.proc LoadLevel             ; début de la procédure LoadLevel
    bit PPUSTATUS           ; lit PPUSTATUS : remet à zéro le verrou d'adresse du PPU
    lda #>NAMETABLE_0       ; A = octet haut de l'adresse de la nametable 0 ($20)
    sta PPUADDR             ; envoie l'octet haut au PPU
    lda #<NAMETABLE_0       ; A = octet bas de l'adresse de la nametable 0 ($00)
    sta PPUADDR             ; envoie l'octet bas : le PPU pointe sur $2000

    ; --- Tuiles : chaque ligne de métatuiles = 2 lignes de 32 tuiles ---
    ldx #0                  ; X = index du premier bloc de la ligne
@row_loop:                  ; étiquette : boucle sur les lignes de blocs
    stx tmp0                ; mémorise l'index du début de la ligne
@top_loop:                  ; moitié haute des 16 blocs
    ldy level_map, x        ; Y = numéro de métatuile du bloc X
    lda mt_tl, y            ; A = tuile haut-gauche de cette métatuile
    sta PPUDATA             ; l'écrit dans la nametable
    lda mt_tr, y            ; A = tuile haut-droite de cette métatuile
    sta PPUDATA             ; l'écrit dans la nametable
    inx                     ; bloc suivant
    txa                     ; A = X
    and #$0F                ; garde la colonne (0-15)
    bne @top_loop           ; tant qu'on n'est pas revenu en colonne 0, on continue

    ldx tmp0                ; revient au début de la même ligne de blocs
@bottom_loop:               ; moitié basse des 16 blocs
    ldy level_map, x        ; Y = numéro de métatuile du bloc X
    lda mt_bl, y            ; A = tuile bas-gauche de cette métatuile
    sta PPUDATA             ; l'écrit dans la nametable
    lda mt_br, y            ; A = tuile bas-droite de cette métatuile
    sta PPUDATA             ; l'écrit dans la nametable
    inx                     ; bloc suivant
    txa                     ; A = X
    and #$0F                ; garde la colonne (0-15)
    bne @bottom_loop        ; tant qu'on n'est pas revenu en colonne 0, on continue

    cpx #240                ; a-t-on fait les 15 lignes x 16 blocs ?
    bne @row_loop           ; non : ligne de blocs suivante
```

Les nouveautés :

- **`ldy level_map, x` puis `lda mt_tl, y`** : une **double indirection**. X dit *quel bloc* de la carte, la carte donne *quelle métatuile* (dans Y), et Y donne *quelle tuile*. C'est le cœur du système.
- **`txa` / `and #$0F` / `bne`** : « tant que la colonne n'est pas revenue à 0 ». Les 4 bits du bas de X, c'est la colonne (0 à 15), parce qu'une ligne fait 16 blocs. Quand X passe de 15 à 16, de 31 à 32…, ces 4 bits retombent à 0 : fin de ligne.
- **`stx tmp0` / `ldx tmp0`** : on mémorise le début de la ligne pour la reparcourir une 2e fois.

> **Motif : sauvegarder un registre dans une variable temporaire**
> ```asm
>     stx tmp0        ; met X de côté
>     ; ... X est modifié ...
>     ldx tmp0        ; récupère X
> ```

---

## 6.7 `LoadLevel`, partie 2 : les couleurs

Après 30 lignes de 32 tuiles, on a écrit 960 octets : le PPU pointe maintenant sur `$2000 + 960 = $23C0`… le début de la **table d'attributs** ! On enchaîne donc directement.

Rappel du chapitre 3 : la table d'attributs fait 64 octets. **1 octet = une zone de 32×32 pixels = 2×2 métatuiles**, et chaque paire de bits donne la palette d'une métatuile :

```
 un octet d'attribut :   bits  7 6   5 4   3 2   1 0
                               ───   ───   ───   ───
                               BD    BG    HD    HG

 la zone de 32x32 :      ┌──────┬──────┐
                         │  HG  │  HD  │   HG = haut-gauche (bloc X)
                         ├──────┼──────┤   HD = haut-droit  (bloc X+1)
                         │  BG  │  BD  │   BG = bas-gauche  (bloc X+16, une ligne plus bas)
                         └──────┴──────┘   BD = bas-droit   (bloc X+17)
```

On construit l'octet en partant du bloc **bas-droit** (bits 7-6) : on prend sa palette, on décale de 2 bits vers la gauche, on ajoute la palette du bloc suivant, on décale encore… Après 4 blocs, chaque palette est à sa place. La suite de `LoadLevel` :

```asm
    ; --- Attributs : 64 octets, 1 octet = zone 32x32 = 2x2 blocs ---
    ; bits : 76 = bas-droit, 54 = bas-gauche, 32 = haut-droit, 10 = haut-gauche
    ; (l'adresse PPU suit directement : $2000 + 960 = $23C0)
    ldx #0                  ; X = index du bloc haut-gauche de la zone
@attr_loop:                 ; étiquette : boucle sur les zones d'attributs
    ldy level_map + 17, x   ; Y = métatuile du bloc bas-droit (1 ligne + 1 colonne plus loin)
    lda mt_pal, y           ; A = sa palette (0-3)
    asl a                   ; décale de 1 bit à gauche
    asl a                   ; décale encore : laisse la place pour le bloc suivant
    sta tmp1                ; mémorise le résultat partiel
    ldy level_map + 16, x   ; Y = métatuile du bloc bas-gauche (1 ligne plus loin)
    lda mt_pal, y           ; A = sa palette
    ora tmp1                ; ajoute les bits déjà calculés
    asl a                   ; décale de 1 bit à gauche
    asl a                   ; décale encore
    sta tmp1                ; mémorise le résultat partiel
    ldy level_map + 1, x    ; Y = métatuile du bloc haut-droit (1 colonne plus loin)
    lda mt_pal, y           ; A = sa palette
    ora tmp1                ; ajoute les bits déjà calculés
    asl a                   ; décale de 1 bit à gauche
    asl a                   ; décale encore
    sta tmp1                ; mémorise le résultat partiel
    ldy level_map, x        ; Y = métatuile du bloc haut-gauche
    lda mt_pal, y           ; A = sa palette
    ora tmp1                ; ajoute les bits déjà calculés : octet d'attribut complet
    sta PPUDATA             ; l'écrit dans la table d'attributs

    inx                     ; zone suivante = 2 blocs plus loin (1er bloc)
    inx                     ; (2e bloc)
    txa                     ; A = X
    and #$0F                ; garde la colonne
    bne @attr_loop          ; tant qu'on n'est pas en fin de ligne, zone suivante
    txa                     ; fin de ligne : on saute la ligne de blocs suivante
    clc                     ; efface la retenue avant l'addition
    adc #16                 ; A = X + 16 (saute une ligne de blocs)
    tax                     ; X = nouvel index
    bcc @attr_loop          ; retenue = on a dépassé 255 : terminé (sinon on continue)
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure LoadLevel
```

Les nouveautés :

- **`asl a`** : décale A d'un bit vers la **gauche** (le contraire de `lsr`), c'est-à-dire **multiplie par 2**. Deux `asl`, c'est « pousser de 2 bits » pour faire de la place.
- **`ora tmp1`** : « colle » les bits déjà calculés avec la nouvelle palette (elle occupe les bits 0-1, qui viennent d'être libérés par les `asl`).
- **`level_map + 17, x`** : ca65 calcule l'adresse `level_map + 17`, puis le 6502 ajoute X. On lit donc le bloc « une ligne plus bas (+16), une colonne plus loin (+1) ».
- **La fin de boucle** : une zone couvre 2 lignes de blocs, donc en fin de ligne, on saute la ligne suivante (`+16`). Quand X dépasse 255, la retenue passe à 1 : on a traité les 8 rangées de zones.

> **Motif : assembler un octet morceau par morceau**
> ```asm
>     lda morceau_haut
>     asl a           ; (autant de asl que de bits à libérer)
>     asl a
>     ora morceau_bas
> ```

**Et la ligne fantôme ?** Les zones de couleur font 2 lignes de blocs. Mais l'écran a **15** lignes de blocs, un nombre impair ! La dernière rangée de zones couvre la ligne 14… et une ligne 15 qui n'existe pas. Pour ces zones-là, `level_map + 16, x` et `level_map + 17, x` lisent la ligne 15. Sans la ligne fantôme, on lirait les octets qui suivent la carte en mémoire (`coin_bob`, par exemple), et on calculerait des palettes au hasard. Elles ne s'afficheraient pas (hors écran), mais autant lire des données propres.

---

## 6.8 Brancher le tout

**`ram.asm`** : une 2e variable temporaire, juste après `tmp0` :

```asm
tmp1:            .res 1     ; réserve 1 octet : variable temporaire n°1
```

**`constants.inc`** : on place le joueur et la pièce dans le niveau.

```asm
; --- Positions de départ (en pixels) ---
PLAYER_START_X = 40     ; position X du joueur
PLAYER_START_Y = 192    ; position Y du joueur (pieds posés sur l'herbe, en y = 208)
COIN_X         = 124    ; position X de la pièce
COIN_Y         = 164    ; position Y de la pièce (au-dessus de la plateforme du bas)
```

Le joueur fait 16 pixels de haut : en y = 192, ses pieds touchent y = 208, le haut de l'herbe (ligne 13 × 16 = 208).

**`main.asm`** : dans le Reset, `LoadLevel` remplace `ClearNametable` et les `PRINT` (le niveau recouvre tout l'écran) :

```asm
    ; --- Le PPU est prêt : on remplit la VRAM (écran encore éteint) ---
    jsr LoadPalettes        ; copie les 32 couleurs dans le PPU
    jsr LoadLevel           ; dessine le niveau (tuiles + attributs : tout l'écran)
```

Et dans la liste des modules :

```asm
.include "input.asm"        ; inclut la lecture de la manette
.include "player.asm"       ; inclut le joueur et la pièce
.include "level.asm"        ; inclut LoadLevel
.include "text.asm"         ; inclut LoadPalettes, ClearNametable, PrintText
.include "data.asm"         ; inclut les données (palettes, métatuiles, carte, tables)
.include "chr.asm"          ; inclut les graphismes (sprites, décor, police)
```

Enfin, dans `data.asm`, les textes du chapitre 5 (`msg_title`, `msg_help…`) ne servent plus : tu peux les supprimer.

Compile, lance : ton niveau apparaît ! Le code complet est dans `code/06-niveau/`.

> **Pourquoi c'est rapide à afficher ?** `LoadLevel` écrit 1024 octets dans le PPU. C'est **beaucoup trop** pour un vblank (on peut en écrire environ 150 à 200 par vblank, au mieux). Ça marche ici parce qu'on l'appelle **écran éteint**, dans le Reset (règle d'or n°1 du chapitre 2). Pour changer de niveau en cours de jeu, il faudra éteindre l'écran, appeler `LoadLevel`, puis le rallumer.

---

## 6.9 Si ça ne marche pas

| Symptôme | Cause probable |
|----------|----------------|
| Le décor est fait de lettres ou de symboles | Les tuiles du décor ne sont pas au début de `BGCHR` (ou décalées) |
| `chr.asm:314: Error: Constant expression expected`, avec une `Note: Expanded from macro` | Tu as renommé l'étiquette dans `BGCHR`, mais pas dans `TILE_AT` (ou l'inverse) |
| Le niveau est décalé, « en escalier » | Une ligne de `level_map` n'a pas exactement 16 valeurs |
| Les formes sont bonnes, mais les couleurs fausses | Les tables `mt_*` ne sont pas dans l'ordre de l'enum, ou erreur dans le calcul d'attributs |
| Le bas de l'écran est coupé / écran bizarre | La boucle des tuiles ne s'arrête pas à 240 (`cpx #240`) |

---

## 6.10 Exercices

1. **Du texte dans le ciel.** Affiche « NIVEAU 1 » dans le ciel, juste sous les nuages.
2. **Ton niveau.** Redessine `level_map` : un escalier, une tour, un trou dans le sol… Seule règle : chaque ligne fait 16 blocs.
3. **Une nouvelle métatuile.** Ajoute un bloc de **pierre** grise, avec sa propre tuile et la palette 3, et pose quelques pierres sur l'herbe (ligne 12).

### Solutions

![Exercices 1 et 3 : le texte et les pierres](images/06-exercices.png)

<details>
<summary>Exercice 1 : du texte dans le ciel</summary>

`PRINT` marche toujours, tant qu'on l'appelle **après** `LoadLevel` (sinon le niveau écrase le texte). Dans `data.asm` :

```asm
msg_level:                  ; étiquette : nom du niveau
    .word NAMETABLE_0 + 7 * 32 + 12     ; ligne de tuiles 7, colonne 12
    .byte "NIVEAU 1", 0                 ; 8 caractères
```

Dans le Reset :

```asm
    jsr LoadLevel           ; dessine le niveau (tuiles + attributs : tout l'écran)
    PRINT msg_level         ; écrit le nom du niveau par-dessus
```

Le texte est blanc parce qu'il est dans une zone de ciel, donc en palette 0, dont la couleur 1 est `$30` (blanc). Écris-le sur une plateforme de briques : il devient rouge (palette 2) !
</details>

<details>
<summary>Exercice 3 : une nouvelle métatuile</summary>

**1. La tuile** : dans `chr.asm`, juste après la tuile `$07` (et avant la police), une tuile `$08` :

```asm
; $08 : pierre (palette 3 : 1 = noir, 2 = gris, 3 = gris clair)
TILE "33333332", \
     "32222221", \
     "32222221", \
     "32222221", \
     "32222221", \
     "32222221", \
     "32222221", \
     "21111111"             ; rangée 7 : ombre -> fin de la tuile $08
```

**2. Le numéro** : à la fin de l'enum, dans `constants.inc` :

```asm
    CLOUD               ; Metatile::CLOUD = 4 : nuage décoratif (traversable)
    STONE               ; Metatile::STONE = 5 : pierre (solide)
.endenum                ; fin de l'énumération Metatile
```

**3. Les propriétés** : une colonne de plus à **chaque** table, dans `data.asm` :

```asm
;               SKY   GRASS DIRT  BRICK CLOUD STONE
mt_tl:    .byte $00,  $01,  $02,  $03,  $04,  $08
mt_tr:    .byte $00,  $01,  $02,  $03,  $05,  $08
mt_bl:    .byte $00,  $02,  $02,  $03,  $06,  $08
mt_br:    .byte $00,  $02,  $02,  $03,  $07,  $08
mt_pal:   .byte 0,    1,    1,    2,    0,    3
mt_flags: .byte 0,    MT_FLAG_SOLID, MT_FLAG_SOLID, MT_FLAG_SOLID, 0, MT_FLAG_SOLID
```

**4. Un alias et la carte** :

```asm
ST = Metatile::STONE        ; alias court "ST" = métatuile pierre
```

```asm
    .byte BR,__,__,__,ST,__,__,__,__,__,__,__,__,ST,ST,BR   ; ligne 12 : des pierres
```

La palette 3 (`$0F, $00, $10` : noir, gris, gris clair) attendait son heure depuis le chapitre 3 !
</details>

---

## 6.11 Répète-le

Sur une copie du chapitre 5, avec seulement les tuiles du décor copiées du template, de mémoire :

- [ ] L'enum `Metatile` et les 6 tables `mt_*`, en colonnes
- [ ] Les alias `__`, `GR`, `DT`, `BR`, `CL` et une carte (même simple) + la ligne fantôme
- [ ] `LoadLevel` partie 1 : `ldy level_map, x` / `lda mt_tl, y` / `sta PPUDATA`, deux passes par ligne
- [ ] La fin de ligne avec `txa` / `and #$0F` / `bne`
- [ ] `LoadLevel` partie 2 : les 4 blocs, de bas-droit (`+17`) à haut-gauche, avec `asl` / `asl` / `ora`
- [ ] L'avance de 2 blocs, et le saut d'une ligne (`+16`) avec la retenue comme fin de boucle

---

## Pour creuser *(facultatif)*

- [Les tables d'attributs](https://www.nesdev.org/wiki/PPU_attribute_tables) : le schéma officiel des 2×2 zones.
- [Les nametables](https://www.nesdev.org/wiki/PPU_nametables) : la disposition des 960 tuiles et des 64 attributs.
- [La doc de ca65](https://cc65.github.io/doc/ca65.html) : cherche `.ENUM` dans la page, pour la directive en détail.
- Les vrais jeux vont plus loin : métatuiles de 32×32 (des blocs de blocs), cartes compressées… Le principe reste celui-ci.

---

[⬅ Chapitre 5](05-manette.md) | [Sommaire](README.md) | [Chapitre 7 : La gravité ➡](07-gravite.md)
