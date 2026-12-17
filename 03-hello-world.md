# Chapitre 3 : Hello World, écrire du texte

> **Dans ce chapitre :** tu dessines ta propre police de caractères, tu comprends comment la NES affiche son décor (tuiles, nametable, palettes), et tu écris du texte à l'écran de deux façons : avec une boucle simple, puis avec une vraie routine réutilisable et un **pointeur**.

[⬅ Chapitre 2](02-squelette.md) | [Sommaire](README.md) | [Chapitre 4 : Un sprite à l'écran ➡](04-sprite.md)

---

## Le résultat

![HELLO WORLD! à l'écran](images/03-hello-world.png)

---

## 3.1 Comment la NES dessine le décor

La NES n'a pas de « pixels » que tu pourrais allumer un par un. Elle fonctionne comme une **mosaïque** : l'écran est une grille de petits carreaux de 8x8 pixels, les **tuiles**. Pour afficher un « H », tu ne dessines pas un H : tu dis « dans cette case de la grille, mets le carreau n°`$48` ». Et le carreau n°`$48`, tu l'as dessiné à l'avance en forme de H.

Il y a trois ingrédients :

```
 1. LES DESSINS (CHR-ROM)            2. LA GRILLE (nametable, en $2000)
    256 tuiles de 8x8 pixels            32 x 30 cases = tout l'écran
    ┌────┬────┬────┬────┬───           ┌───┬───┬───┬───┬───┬───┬──
    │$41 │$42 │... │$48 │...           │$00│$00│$48│$45│$4C│$4C│...   <- "HELL"
    │ A  │ B  │    │ H  │              ├───┼───┼───┼───┼───┼───┼──
    └────┴────┴────┴────┴───           │$00│$00│$00│$00│$00│$00│...
                                        └───┴───┴───┴───┴───┴───┴──
                                        chaque case = 1 octet = un numéro de tuile

 3. LES COULEURS (palettes, en $3F00)
    chaque pixel d'une tuile vaut 0, 1, 2 ou 3 : c'est un numéro de couleur
    dans une palette de 4 couleurs.  Palette 0 = noir, blanc, gris, gris foncé
```

1. **Les tuiles** sont dans la CHR-ROM de ta cartouche. Dans notre `nes.cfg`, il y a deux « tables de motifs » de 256 tuiles chacune : une pour les sprites (segment `SPRCHR`), une pour le décor (segment `BGCHR`). C'est le bit 4 de `PPUCTRL_GAME` qui dit au PPU de prendre le décor dans la deuxième.
2. **La nametable** est dans la mémoire du PPU, à l'adresse `$2000`. 32 colonnes × 30 lignes = 960 octets. Chaque octet est un numéro de tuile.
3. **Les palettes** sont en `$3F00` : 4 palettes de 4 couleurs pour le décor, puis 4 pour les sprites. La couleur 0 de chaque palette est commune : c'est la couleur de fond (celle du chapitre 1).

Pour écrire du texte, le plan est donc :

1. dessiner une tuile pour chaque lettre ;
2. charger les palettes ;
3. vider la nametable ;
4. écrire les numéros des lettres au bon endroit de la nametable.

Tout ça **écran éteint**, dans le Reset (c'est un gros chargement, cf. règle d'or n°1).

---

## 3.2 Dessiner une police : `chr.asm`

### La macro `TILE`

Dans ton `nes_template`, tu as déjà une macro géniale : `TILE`. Elle te permet de **dessiner une tuile en texte**. Chaque tuile = 8 lignes de 8 caractères :

- `.` = couleur 0 (le fond)
- `1`, `2`, `3` = couleurs 1, 2, 3 de la palette

Voici le « H » :

```asm
TILE "11...11.", \
     "11...11.", \
     "11...11.", \
     "1111111.", \
     "11...11.", \
     "11...11.", \
     "11...11.", \
     "........"             ; fin de 'H'
```

Tu le vois, le H ? La dernière colonne et la dernière ligne sont vides : c'est l'espace entre les lettres.

Le `\` en fin de ligne veut dire « l'instruction continue à la ligne suivante ». **Attention :** sur une ligne qui finit par `\`, on ne peut pas mettre de commentaire (le `\` doit être le tout dernier caractère).

> **Une macro**, c'est un bout de code auquel on donne un nom. Quand ca65 voit `TILE …`, il le remplace par le code de la macro. Ici, la macro transforme tes 8 lignes de texte en 16 octets au format de la NES. Tu n'as pas besoin de savoir comment : utilise-la.

### L'astuce : ranger chaque lettre à son code ASCII

Quand tu écris `.byte "HELLO"`, ca65 produit les codes ASCII des lettres : `$48 $45 $4C $4C $4F`. Si la tuile n°`$48` est un H, la n°`$45` un E, etc., alors **le texte s'affiche directement**, sans aucune conversion !

Il faut donc ranger chaque lettre à la bonne position. Les codes ASCII à connaître :

| Caractères | Codes |
|------------|-------|
| espace | `$20` |
| `!` | `$21` |
| `-` `.` | `$2D` `$2E` |
| `0` à `9` | `$30` à `$39` |
| `:` | `$3A` |
| `A` à `Z` | `$41` à `$5A` |

Pour sauter directement à la bonne tuile, on ajoute une petite macro maison, `TILE_AT` :

```asm
; Saute (avec des tuiles vides) jusqu'à la tuile numéro n.
; Exemple : TILE_AT 'A' -> la prochaine tuile sera la n°$41.
.macro TILE_AT n            ; début de la macro TILE_AT
    .res (n) * 16 - (* - font_start), $00 ; remplit de zéros jusqu'à la tuile n
.endmacro                   ; fin de la macro TILE_AT
```

Chaque tuile fait 16 octets. `.res` réserve des octets (ici remplis de `$00`, donc des tuiles vides) jusqu'à atteindre la tuile n°`n`. Et en ca65, `'A'` vaut `$41` : on peut donc écrire `TILE_AT 'A'`, c'est lisible.

La police se range dans le segment du décor :

```asm
.segment "BGCHR"            ; table de motifs du fond ($1000)
font_start:                 ; étiquette : tuile $00 (sert de repère à TILE_AT)

; Les tuiles $00 à $20 (dont l'espace, $20) restent vides.

TILE_AT '!'                 ; $21 : point d'exclamation
TILE "..11....", \
     "..11....", \
     "..11....", \
     "..11....", \
     "..11....", \
     "........", \
     "..11....", \
     "........"             ; fin de '!'

; ... (le tiret, le point, les chiffres, les deux-points) ...

TILE_AT 'A'                 ; $41 à $5A : les lettres
TILE "..111...", \
     ".11.11..", \
     "11...11.", \
     "11...11.", \
     "1111111.", \
     "11...11.", \
     "11...11.", \
     "........"             ; fin de 'A'

; ... (B à Z, à la suite) ...
```

Après `TILE_AT 'A'`, les lettres s'enchaînent : A, B, C… Chaque `TILE` occupe la tuile suivante.

**Pour ce fichier, tu as le droit de copier.** La police complète fait plus de 400 lignes de dessins, et ce n'est pas de l'assembleur à apprendre. Prends `code/03-hello-world/src/chr.asm`. Mais **dessine au moins une ou deux lettres toi-même** pour comprendre le principe (et tu peux redessiner celles qui ne te plaisent pas !).

---

## 3.3 Les fichiers du projet

Pars d'une copie de ton projet du chapitre 2 :

```
mon_jeu/src/
├── main.asm        <- modifié
├── nes.inc         <- inchangé
├── constants.inc   <- + HELLO_POS
├── macros.inc      <- NOUVEAU : la macro PRINT
├── ram.asm         <- - les variables de couleur, + ptr
├── text.asm        <- NOUVEAU : LoadPalettes, ClearNametable, PrintText
├── data.asm        <- NOUVEAU : palettes et textes
└── chr.asm         <- NOUVEAU : la police
```

### `constants.inc`

On garde les réglages PPU, on retire `COLOR_DELAY`, et on ajoute la position du texte :

```asm
; =============================================================================
;  constants.inc - Constantes du jeu (réglages faciles à modifier)
; =============================================================================

; --- Réglages PPU utilisés par le jeu ---
;   bit 7 : NMI activée à chaque vblank
;   bit 4 : le fond utilise la table de motifs $1000 (les sprites : $0000)
PPUCTRL_GAME = %10010000   ; valeur écrite dans PPUCTRL : NMI activée + fond en $1000
;   bits 4/3 : afficher sprites + fond ; bits 2/1 : aussi dans les 8 px de gauche
PPUMASK_GAME = %00011110   ; valeur écrite dans PPUMASK : fond et sprites visibles partout

; --- Position d'une case de l'écran dans la nametable ---
;     adresse = $2000 + ligne * 32 + colonne
;     (32 colonnes numérotées 0 à 31, 30 lignes numérotées 0 à 29)
HELLO_POS = NAMETABLE_0 + 12 * 32 + 10  ; ligne 12, colonne 10 : où écrire "HELLO WORLD!"
```

**La formule à retenir** pour trouver une case de l'écran :

> **adresse = `$2000` + ligne × 32 + colonne**

La nametable est rangée ligne par ligne : les 32 cases de la ligne 0, puis les 32 de la ligne 1, etc. ca65 fait le calcul pour toi : tu écris `NAMETABLE_0 + 12 * 32 + 10` et il trouve `$218A`.

Pour **centrer** un texte de *n* lettres : colonne = (32 − *n*) ÷ 2. « HELLO WORLD! » fait 12 lettres : (32 − 12) ÷ 2 = 10.

### `ram.asm`

```asm
; =============================================================================
;  ram.asm - Toutes les variables du jeu
; =============================================================================

.segment "ZEROPAGE"         ; place les variables suivantes en page zéro ($0000-$00FF)

; --- Système ---
frame_count:     .res 1     ; réserve 1 octet : compteur incrémenté par la NMI à chaque image
ptr:             .res 2     ; réserve 2 octets : un pointeur (adresse 16 bits), pour lda (ptr), y

.segment "OAM"              ; page $0200 de la RAM
oam:             .res 256   ; réserve 256 octets : copie des 64 sprites (servira au chapitre 4)

.segment "BSS"              ; le reste de la RAM ($0300-$07FF)
; (rien pour l'instant)
```

`ptr` est notre premier **pointeur** : 2 octets qui contiennent une adresse. On s'en sert en 3.7.

### `data.asm`

```asm
; =============================================================================
;  data.asm - Données (en ROM) : palettes et textes
; =============================================================================

.segment "RODATA"           ; les données qui suivent vont en ROM (lecture seule)

palettes:                   ; étiquette : début de la table des 32 couleurs
    ; --- Fond ---
    .byte $0F, $30, $10, $00    ; palette fond 0 : texte blanc sur noir
    .byte $0F, $38, $28, $18    ; palette fond 1 : jaune (pour les exercices)
    .byte $0F, $2A, $1A, $0A    ; palette fond 2 : vert
    .byte $0F, $21, $11, $01    ; palette fond 3 : bleu
    ; --- Sprites (pas encore utilisés) ---
    .byte $0F, $30, $10, $00    ; palette sprite 0
    .byte $0F, $30, $10, $00    ; palette sprite 1
    .byte $0F, $30, $10, $00    ; palette sprite 2
    .byte $0F, $30, $10, $00    ; palette sprite 3

; --- Texte de la version 1 : juste les lettres, puis 0 (position : HELLO_POS) ---
hello_text:                 ; étiquette : début du texte
    .byte "HELLO WORLD!", 0 ; 12 lettres (le code d'une lettre = son numéro de tuile)

; --- Messages de la version 2 : adresse PPU, puis texte, puis 0 ---
msg_line2:                  ; étiquette : 2e ligne
    .word NAMETABLE_0 + 15 * 32 + 6     ; ligne 15, colonne 6
    .byte "MA PREMIERE ROM NES", 0      ; 19 lettres

msg_line3:                  ; étiquette : 3e ligne
    .word NAMETABLE_0 + 17 * 32 + 8     ; ligne 17, colonne 8
    .byte "ASSEMBLEUR 6502", 0          ; 15 lettres

msg_footer:                 ; étiquette : bas de l'écran
    .word NAMETABLE_0 + 26 * 32 + 14    ; ligne 26, colonne 14
    .byte "2026", 0                     ; 4 chiffres
```

Les palettes : 32 octets, 8 palettes de 4 couleurs. Notre texte est dessiné avec la couleur `1`, donc dans la palette 0, il sera blanc (`$30`) sur fond noir (`$0F`).

Les textes finissent tous par un `0` : c'est le signal « fin du texte » (la tuile n°0 n'est jamais une lettre).

---

## 3.4 Charger les palettes

Crée `text.asm`. La première routine copie les 32 couleurs dans le PPU :

```asm
; =============================================================================
;  text.asm - Palettes, effacement de l'écran et affichage de texte
;  Toutes ces routines écrivent dans le PPU : à appeler écran ÉTEINT.
; =============================================================================

.segment "CODE"             ; le code qui suit va dans la ROM programme

.proc LoadPalettes          ; début de la procédure LoadPalettes
    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    lda #>PALETTE_RAM       ; A = $3F
    sta PPUADDR             ; octet haut de l'adresse
    lda #<PALETTE_RAM       ; A = $00
    sta PPUADDR             ; octet bas : le PPU pointe sur $3F00
    ldx #0                  ; X = 0 (compteur de couleurs)
@loop:                      ; étiquette : boucle de copie
    lda palettes, x         ; A = couleur n°X de la table
    sta PPUDATA             ; l'écrit dans le PPU (l'adresse avance toute seule)
    inx                     ; X = X + 1
    cpx #32                 ; a-t-on copié les 32 couleurs ?
    bne @loop               ; non : on continue
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure LoadPalettes
```

Rien de neuf ! C'est le motif « écrire au PPU », combiné au motif « lire la case X d'une table », dans une boucle. Comme `PPUDATA` avance tout seul après chaque écriture, il suffit d'enchaîner les `sta PPUDATA`.

**Nouveau motif : la boucle avec compteur.** `cpx #32` compare X à 32. Tant qu'il est différent, `bne` reboucle.

> **Motif : copier N octets d'une table**
> ```asm
>     ldx #0
> @loop:
>     lda table, x
>     sta destination
>     inx
>     cpx #N
>     bne @loop
> ```

C'est **exactement** la routine `LoadPalettes` de ton template. Tu la retrouveras dans tous tes jeux.

---

## 3.5 Vider l'écran

```asm
.proc ClearNametable        ; début de la procédure ClearNametable
    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    lda #>NAMETABLE_0       ; A = $20
    sta PPUADDR             ; octet haut de l'adresse
    lda #<NAMETABLE_0       ; A = $00
    sta PPUADDR             ; octet bas : le PPU pointe sur $2000
    lda #0                  ; A = 0 : tuile vide (et palette 0 pour les attributs)
    ldx #0                  ; X = 0 : compteur de 256
    ldy #4                  ; Y = 4 : nombre de paquets de 256 octets
@loop:                      ; étiquette : boucle d'effacement
    sta PPUDATA             ; écrit un 0
    inx                     ; X = X + 1
    bne @loop               ; tant que X n'est pas revenu à 0 : 256 écritures
    dey                     ; un paquet de moins
    bne @loop               ; tant qu'il reste des paquets, on continue
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure ClearNametable
```

À l'allumage, la mémoire du PPU contient **n'importe quoi**. Si on ne la vide pas, l'écran sera couvert de lettres au hasard. (Mesen la met souvent à zéro pour toi, mais une vraie console non : prends l'habitude.)

On écrit des 0 sur 1024 octets : les 960 cases de la grille, plus les 64 octets d'attributs qui suivent (on en parle dans l'exercice 2). 1024 = 4 × 256 : on imbrique deux boucles. X compte jusqu'à 256 (motif « boucle de 256 »), et Y compte les paquets : 4, 3, 2, 1, 0.

---

## 3.6 Version 1 : afficher « HELLO WORLD! »

Dans `main.asm`, après la 2e attente de vblank du Reset :

```asm
    ; --- Le PPU est prêt : on remplit la VRAM (écran encore éteint) ---
    jsr LoadPalettes        ; copie les 32 couleurs dans le PPU
    jsr ClearNametable      ; remplit l'écran de tuiles vides

    ; --- Version 1 : une boucle écrite à la main ---
    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    lda #>HELLO_POS         ; A = octet haut de l'adresse où écrire
    sta PPUADDR             ; envoie l'octet haut
    lda #<HELLO_POS         ; A = octet bas de l'adresse où écrire
    sta PPUADDR             ; envoie l'octet bas : le PPU pointe sur la bonne case
    ldx #0                  ; X = 0 : on commence à la 1re lettre
@print_loop:                ; étiquette : boucle d'écriture
    lda hello_text, x       ; A = lettre n°X du texte
    beq @print_done         ; 0 = fin du texte : on sort
    sta PPUDATA             ; écrit la lettre (le PPU passe tout seul à la case suivante)
    inx                     ; lettre suivante
    jmp @print_loop         ; on recommence
@print_done:                ; étiquette : texte terminé
```

On pointe le PPU sur la case de départ, puis on copie les lettres une par une. Et comme `PPUDATA` avance d'une case à chaque écriture, les lettres se placent côte à côte.

**Nouveau motif : la chaîne terminée par 0.** On ne sait pas combien de lettres il y a, alors on s'arrête quand on lit un 0. L'astuce : `lda` met à jour le drapeau Z. Donc juste après `lda hello_text, x`, `beq` sait déjà si on vient de lire un 0. Pas besoin de `cmp #0` !

> **Motif : parcourir une chaîne terminée par 0**
> ```asm
>     ldx #0
> @loop:
>     lda texte, x
>     beq @fin
>     ; ... utiliser A ...
>     inx
>     jmp @loop
> @fin:
> ```

---

## 3.7 Version 2 : une routine réutilisable avec un pointeur

La version 1 marche, mais pour afficher 5 textes, il faudrait recopier ces 14 lignes 5 fois. On veut une **routine** : `PrintText`, à qui on dit « affiche CE message ».

Le problème : en assembleur, une routine ne prend pas de paramètres. Il faut lui passer **l'adresse du message** dans une variable. C'est le rôle de `ptr`.

### Le format des messages

Chaque message contient tout ce qu'il faut : **où** l'écrire, puis **quoi** écrire.

```asm
msg_line2:                  ; étiquette : 2e ligne
    .word NAMETABLE_0 + 15 * 32 + 6     ; 2 octets : l'adresse PPU (octet bas, puis haut)
    .byte "MA PREMIERE ROM NES", 0      ; le texte, puis 0
```

En mémoire, ça donne :

```
 msg_line2 + 0 : $E6   <- octet BAS de l'adresse PPU ($21E6)
 msg_line2 + 1 : $21   <- octet HAUT
 msg_line2 + 2 : 'M'   <- début du texte
 msg_line2 + 3 : 'A'
 ...
```

> `.word` range toujours l'**octet bas en premier**. C'est la règle du 6502 (on dit « little endian »).

### L'adressage indirect : `lda (ptr), y`

C'est **la** nouveauté du chapitre :

> `lda (ptr), y` = « va lire l'adresse rangée dans `ptr`, ajoute-lui Y, et charge l'octet qui s'y trouve ».

Si `ptr` contient l'adresse de `msg_line2`, alors :

- `lda (ptr), y` avec Y = 0 → l'octet bas de l'adresse PPU
- avec Y = 1 → l'octet haut
- avec Y = 2 → la lettre 'M'
- etc.

C'est comme `lda table, x`, sauf que la table **n'est pas fixée dans le code** : elle est désignée par une variable. Le même code peut donc lire n'importe quel message.

Deux contraintes : `ptr` doit être en **page zéro**, et l'index doit être **Y** (pas X).

### La routine `PrintText`

À la fin de `text.asm` :

```asm
; -----------------------------------------------------------------------------
;  PrintText - affiche un message
;  Entrée : ptr = adresse d'un message au format :
;              .word adresse_ppu        (2 octets : où écrire)
;              .byte "TEXTE", 0         (les lettres, puis 0 = fin)
;  Détruit : A, Y
; -----------------------------------------------------------------------------
.proc PrintText             ; début de la procédure PrintText
    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    ldy #1                  ; Y = 1 : 2e octet du message
    lda (ptr), y            ; A = octet haut de l'adresse PPU
    sta PPUADDR             ; envoie l'octet haut
    dey                     ; Y = 0 : 1er octet du message
    lda (ptr), y            ; A = octet bas de l'adresse PPU
    sta PPUADDR             ; envoie l'octet bas : le PPU pointe au bon endroit
    ldy #2                  ; Y = 2 : le texte commence au 3e octet
@loop:                      ; étiquette : boucle d'écriture
    lda (ptr), y            ; A = lettre n°Y du message
    beq @done               ; 0 = fin du texte
    sta PPUDATA             ; écrit la lettre
    iny                     ; lettre suivante
    bne @loop               ; on continue (Y ne revient à 0 qu'après 256 lettres)
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure PrintText
```

Remarque l'ordre : `PPUADDR` veut l'octet **haut** d'abord, mais il est rangé en **deuxième** position. Donc on lit Y = 1, puis Y = 0.

Le commentaire d'en-tête (« Entrée », « Détruit ») est une habitude à prendre : il dit ce que la routine attend et quels registres elle abîme. Dans 3 semaines, tu seras content de l'avoir écrit.

### L'appeler : mettre une adresse dans `ptr`

```asm
    lda #<msg_line2         ; A = octet bas de l'adresse du message
    sta ptr                 ; ptr (octet bas) = cet octet
    lda #>msg_line2         ; A = octet haut de l'adresse du message
    sta ptr + 1             ; ptr (octet haut) = cet octet
    jsr PrintText           ; affiche le message pointé par ptr
```

`ptr` fait 2 octets : `ptr` est le premier (l'octet bas), `ptr + 1` le second (l'octet haut).

> **Motif : charger un pointeur**
> ```asm
>     lda #<etiquette
>     sta ptr
>     lda #>etiquette
>     sta ptr + 1
> ```

### La macro `PRINT`

Ces 5 lignes vont revenir pour chaque message. C'est le moment idéal pour **écrire ta première macro**. Crée `macros.inc` :

```asm
; =============================================================================
;  macros.inc - Raccourcis d'écriture (une macro = du code recopié par ca65)
; =============================================================================

; -----------------------------------------------------------------------------
;  PRINT message
;  Affiche un message défini avec une adresse PPU (.word) + un texte fini par 0.
;  À utiliser écran ÉTEINT (dans Reset), comme PrintText.
; -----------------------------------------------------------------------------
.macro PRINT message        ; début de la macro PRINT (paramètre : l'étiquette du message)
    lda #<message           ; A = octet bas de l'adresse du message
    sta ptr                 ; ptr (octet bas) = cet octet
    lda #>message           ; A = octet haut de l'adresse du message
    sta ptr + 1             ; ptr (octet haut) = cet octet
    jsr PrintText           ; affiche le message pointé par ptr
.endmacro                   ; fin de la macro PRINT
```

Maintenant, dans le Reset, afficher un message tient en une ligne :

```asm
    ; --- Version 2 : la routine PrintText, via la macro PRINT ---
    PRINT msg_line2         ; affiche "MA PREMIERE ROM NES"
    PRINT msg_line3         ; affiche "ASSEMBLEUR 6502"
    PRINT msg_footer        ; affiche "2026"
```

> **Macro ou routine ?** Une **routine** (`jsr`) existe une seule fois dans la ROM, et on y saute. Une **macro** est **recopiée** à chaque utilisation. Ici, `PRINT` recopie 5 petites lignes, et le gros du travail reste dans la routine `PrintText`. C'est le bon équilibre.

---

## 3.8 Le fichier `main.asm` complet

Par rapport au chapitre 2 : on inclut `macros.inc`, on affiche le texte dans le Reset, la NMI n'écrit plus de couleur, et on inclut les nouveaux modules à la fin.

```asm
; =============================================================================
;  Chapitre 3 - Hello World : écrire du texte à l'écran
; =============================================================================

.include "nes.inc"          ; inclut les adresses des registres matériels (PPU, APU, manettes)
.include "constants.inc"    ; inclut les constantes du jeu
.include "macros.inc"       ; inclut les macros (PRINT)
.include "ram.asm"          ; inclut les variables (en premier : elles doivent être connues avant usage)

.segment "HEADER"           ; les octets suivants vont dans l'en-tête du fichier .nes
    .byte "NES", $1A        ; signature magique "NES" + caractère $1A
    .byte 1                 ; nombre de banques PRG (code) de 16 Ko
    .byte 1                 ; nombre de banques CHR (graphismes) de 8 Ko
    .byte %00000001         ; flags 6 : mapper 0, mirroring vertical
    .byte %00000000         ; flags 7 : mapper 0, rien de spécial
    .byte 0, 0, 0, 0, 0, 0, 0, 0 ; 8 octets de remplissage

.segment "VECTORS"          ; les 6 derniers octets de la ROM
    .word Nmi               ; $FFFA : routine appelée à chaque début de vblank
    .word Reset             ; $FFFC : routine appelée à l'allumage / au bouton reset
    .word Irq               ; $FFFE : routine IRQ (non utilisée)

.segment "CODE"             ; le code qui suit va dans la ROM programme

.proc Reset                 ; début de la procédure Reset
    sei                     ; interdit les interruptions IRQ
    cld                     ; désactive le mode décimal
    ldx #$40                ; X = $40 (bit 6 = coupe l'IRQ du compteur de trames)
    stx JOY2_FRAMECTR       ; écrit dans $4017 : plus d'IRQ de l'APU
    ldx #$FF                ; X = $FF
    txs                     ; pointeur de pile = $FF : la pile commence en $01FF
    inx                     ; X = $FF + 1 = 0
    stx PPUCTRL             ; PPUCTRL = 0 : NMI désactivée
    stx PPUMASK             ; PPUMASK = 0 : écran éteint
    stx APU_DMC_FREQ        ; $4010 = 0 : IRQ du DMC désactivée

    bit PPUSTATUS           ; efface un éventuel vblank en attente
@vblank1:                   ; étiquette : 1re boucle d'attente
    bit PPUSTATUS           ; bit 7 de PPUSTATUS -> drapeau N
    bpl @vblank1            ; pas encore en vblank : on reboucle

    lda #0                  ; A = 0 (X vaut déjà 0)
@clear_ram:                 ; étiquette : boucle d'effacement de la RAM
    sta $0000, x            ; page zéro
    sta $0300, x            ; $0300-$03FF
    sta $0400, x            ; $0400-$04FF
    sta $0500, x            ; $0500-$05FF
    sta $0600, x            ; $0600-$06FF
    sta $0700, x            ; $0700-$07FF
    inx                     ; X = X + 1
    bne @clear_ram          ; 256 tours

    lda #$FF                ; A = $FF
@clear_oam:                 ; étiquette : boucle d'effacement de l'OAM
    sta oam, x              ; oam + X = $FF (sprite caché)
    inx                     ; X = X + 1
    bne @clear_oam          ; 256 tours

@vblank2:                   ; étiquette : 2e boucle d'attente
    bit PPUSTATUS           ; bit 7 de PPUSTATUS -> drapeau N
    bpl @vblank2            ; pas encore en vblank : on reboucle

    ; --- Le PPU est prêt : on remplit la VRAM (écran encore éteint) ---
    jsr LoadPalettes        ; copie les 32 couleurs dans le PPU
    jsr ClearNametable      ; remplit l'écran de tuiles vides

    ; --- Version 1 : une boucle écrite à la main ---
    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    lda #>HELLO_POS         ; A = octet haut de l'adresse où écrire
    sta PPUADDR             ; envoie l'octet haut
    lda #<HELLO_POS         ; A = octet bas de l'adresse où écrire
    sta PPUADDR             ; envoie l'octet bas : le PPU pointe sur la bonne case
    ldx #0                  ; X = 0 : on commence à la 1re lettre
@print_loop:                ; étiquette : boucle d'écriture
    lda hello_text, x       ; A = lettre n°X du texte
    beq @print_done         ; 0 = fin du texte : on sort
    sta PPUDATA             ; écrit la lettre (le PPU passe tout seul à la case suivante)
    inx                     ; lettre suivante
    jmp @print_loop         ; on recommence
@print_done:                ; étiquette : texte terminé

    ; --- Version 2 : la routine PrintText, via la macro PRINT ---
    PRINT msg_line2         ; affiche "MA PREMIERE ROM NES"
    PRINT msg_line3         ; affiche "ASSEMBLEUR 6502"
    PRINT msg_footer        ; affiche "2026"

    ; --- Allume l'écran ---
    bit PPUSTATUS           ; remet à zéro le verrou d'écriture double
    lda #0                  ; A = 0
    sta PPUSCROLL           ; scroll horizontal = 0
    sta PPUSCROLL           ; scroll vertical = 0
    lda #PPUCTRL_GAME       ; A = configuration du PPU (NMI activée, fond en $1000)
    sta PPUCTRL             ; écrit la configuration
    lda #PPUMASK_GAME       ; A = configuration d'affichage
    sta PPUMASK             ; l'écran s'allume
.endproc                    ; fin de la procédure Reset (on continue sur MainLoop)

.proc MainLoop              ; début de la procédure MainLoop
    ; (pas encore de logique de jeu : l'écran est fixe)

    lda frame_count         ; A = valeur actuelle du compteur d'images
@wait_nmi:                  ; étiquette : boucle d'attente
    cmp frame_count         ; la NMI a-t-elle changé frame_count ?
    beq @wait_nmi           ; pas encore : on attend
    jmp MainLoop            ; nouvelle image : on recommence
.endproc                    ; fin de la procédure MainLoop

.proc Nmi                   ; début de la procédure Nmi
    pha                     ; sauvegarde A sur la pile
    txa                     ; A = X
    pha                     ; sauvegarde X
    tya                     ; A = Y
    pha                     ; sauvegarde Y

    lda #0                  ; A = 0
    sta OAMADDR             ; adresse de départ dans l'OAM = 0
    lda #>oam               ; A = $02 (page du tampon oam)
    sta OAMDMA              ; copie $0200-$02FF dans l'OAM du PPU

    bit PPUSTATUS           ; remet à zéro le verrou d'écriture double
    lda #0                  ; A = 0
    sta PPUSCROLL           ; scroll horizontal = 0
    sta PPUSCROLL           ; scroll vertical = 0
    lda #PPUCTRL_GAME       ; A = configuration du PPU
    sta PPUCTRL             ; réécrit PPUCTRL (sélectionne la nametable 0)

    inc frame_count         ; signale à la boucle principale qu'une image est passée

    pla                     ; récupère Y
    tay                     ; Y restauré
    pla                     ; récupère X
    tax                     ; X restauré
    pla                     ; A restauré
    rti                     ; retour d'interruption
.endproc                    ; fin de la procédure Nmi

.proc Irq                   ; début de la procédure Irq (inutilisée)
    rti                     ; retourne immédiatement
.endproc                    ; fin de la procédure Irq

; -----------------------------------------------------------------------------
;  Modules
; -----------------------------------------------------------------------------
.include "text.asm"         ; inclut LoadPalettes, ClearNametable, PrintText
.include "data.asm"         ; inclut les données (palettes, textes)
.include "chr.asm"          ; inclut les graphismes (la police de caractères)
```

Cette NMI est **exactement** celle de ton template. Tu as maintenant le squelette définitif.

Compile avec `.\build.bat run`, et admire.

---

## 3.9 Les pièges du texte

| Problème | Explication |
|----------|-------------|
| Les minuscules n'apparaissent pas | Notre police n'a que des majuscules. `"hello"` donne des codes `$68`… qui sont des tuiles vides. |
| Les accents donnent des trous | `É` n'existe pas en ASCII. ca65 l'accepte, mais il le range sur 2 octets (format UTF-8) qui tombent sur des tuiles vides : `"ÉTÉ"` s'affiche comme `"  T  "`. Écris sans accents, ou dessine une tuile spéciale (exercice 5). |
| Le texte déborde sur la ligne d'en dessous | Une ligne fait 32 cases. Après la colonne 31, `PPUDATA` continue au début de la ligne suivante. |
| Une lettre manque ou est remplacée | Vérifie l'ordre des tuiles dans `chr.asm` : chaque `TILE` prend la place suivante. |
| L'écran est plein de lettres au hasard | Tu as oublié `jsr ClearNametable`. |

---

## 3.10 Exercices

1. **À toi.** Change les textes. Écris ton pseudo, centré, sur la ligne 20.
2. **HELLO WORLD! en jaune.** La palette 1 est jaune, mais tout l'écran utilise la palette 0. Fais passer la ligne 12 en palette 1. Il faut écrire dans la **table d'attributs** (voir l'encadré ci-dessous).
3. **Faire clignoter « 2026 ».** Le texte doit disparaître et réapparaître toutes les 32 images. Attention à la règle d'or n°1 : l'écran est allumé, donc ça se passe **dans la NMI**. (Indice : chapitre 2, exercice 4.)
4. **Le bug du scroll.** Dans ta solution de l'exercice 3, supprime les deux `sta PPUSCROLL` de la NMI. Regarde le résultat, puis remets-les.
5. **Un cœur.** Dessine un cœur, range-le sur le caractère `#` (code `$23`), et affiche `"I # NES"`.

> **La table d'attributs, juste ce qu'il faut pour l'exercice 2**
>
> Juste après la grille (en `$23C0`), il y a 64 octets qui choisissent **la palette** de chaque zone de l'écran. Chaque octet couvre un carré de 4×4 tuiles, découpé en 4 quarts de 2×2 tuiles :
> ```
>     ┌──────────┬──────────┐
>     │ bits 1-0 │ bits 3-2 │   chaque paire de bits = un numéro de palette (0 à 3)
>     ├──────────┼──────────┤
>     │ bits 5-4 │ bits 7-6 │
>     └──────────┴──────────┘
> ```
> Une ligne de 8 octets d'attributs couvre 4 lignes de tuiles, sur toute la largeur. L'adresse de l'octet qui couvre une case est :
>
> **`$23C0` + (ligne ÷ 4) × 8 + (colonne ÷ 4)**
>
> C'est pour ça qu'on ne peut pas colorier une seule lettre : la plus petite zone de couleur fait 2×2 tuiles (16×16 pixels). Ça explique aussi pourquoi les blocs de ton jeu de plateforme font 16×16 !

### Solutions

<details>
<summary>Exercice 1</summary>

Par exemple, pour un texte de 8 caractères : colonne = (32 − 8) ÷ 2 = 12.

```asm
msg_pseudo:                 ; étiquette : mon pseudo
    .word NAMETABLE_0 + 20 * 32 + 12    ; ligne 20, colonne 12
    .byte "JOUEUR 1", 0                 ; 8 caractères (adapte la colonne à ta longueur)
```

Et dans le Reset : `PRINT msg_pseudo`.
</details>

<details>
<summary>Exercice 2</summary>

La ligne 12 est dans la ligne d'attributs 12 ÷ 4 = 3, donc à l'adresse `$23C0 + 3 × 8` = `$23D8`. Et 12 est un multiple de 4 : c'est la **moitié haute** du carré (bits 1-0 et 3-2). On met la palette 1 (`%01`) dans ces deux quarts : `%00000101`. On écrit cet octet 8 fois, pour couvrir toute la largeur.

À ajouter dans le Reset, après les `PRINT` (écran encore éteint) :

```asm
    ; --- HELLO WORLD! en jaune ---
    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    lda #>(ATTRTABLE_0 + 3 * 8) ; ligne d'attributs n°3 (lignes de tuiles 12 à 15)
    sta PPUADDR             ; octet haut
    lda #<(ATTRTABLE_0 + 3 * 8) ; octet bas
    sta PPUADDR             ; le PPU pointe sur $23D8
    lda #%00000101          ; moitié haute (lignes 12-13) = palette 1, moitié basse = palette 0
    ldx #8                  ; 8 octets = toute la largeur de l'écran
@attr_loop:                 ; étiquette : boucle
    sta PPUDATA             ; écrit l'octet d'attribut
    dex                     ; un de moins
    bne @attr_loop          ; on continue tant qu'il en reste
```

Résultat :

![HELLO WORLD! en jaune](images/03-exercice-jaune.png)

Remarque la boucle qui **descend** (`ldx #8` … `dex` / `bne`) : quand on n'a pas besoin de X comme index, compter à rebours évite le `cpx`.
</details>

<details>
<summary>Exercice 3</summary>

Ajoute une constante dans `constants.inc` :

```asm
FOOTER_POS = NAMETABLE_0 + 26 * 32 + 14 ; ligne 26, colonne 14 : où est écrit "2026"
```

Puis, dans la NMI, **après le DMA et avant la remise du scroll** :

```asm
    ; --- "2026" clignote ---
    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    lda #>FOOTER_POS        ; octet haut de la position du texte
    sta PPUADDR             ; envoie l'octet haut
    lda #<FOOTER_POS        ; octet bas
    sta PPUADDR             ; le PPU pointe sur le "2" de "2026"
    ldx #0                  ; X = 0 : 1re lettre
    lda frame_count         ; A = compteur d'images
    and #%00100000          ; bit 5 : change toutes les 32 images
    beq @blink_show         ; 0 : on affiche le texte
@blink_hide:                ; étiquette : on efface avec des espaces
    lda #' '                ; A = tuile espace
    sta PPUDATA             ; écrit un espace
    inx                     ; X = X + 1
    cpx #4                  ; 4 espaces écrits ?
    bne @blink_hide         ; non : on continue
    beq @blink_done         ; (toujours pris) terminé
@blink_show:                ; étiquette : on réécrit le texte
    lda msg_footer + 2, x   ; A = lettre n°X (le texte commence 2 octets après l'étiquette)
    sta PPUDATA             ; écrit la lettre
    inx                     ; X = X + 1
    cpx #4                  ; 4 lettres écrites ?
    bne @blink_show         ; non : on continue
@blink_done:                ; étiquette : fin du clignotement
```

Trois astuces :

- `lda #' '` : ca65 comprend les caractères entre apostrophes. `' '` vaut `$20`, la tuile espace.
- `msg_footer + 2` : le texte commence 2 octets après l'étiquette (après le `.word`). On peut faire des calculs sur les étiquettes !
- `beq @blink_done` juste après `bne` : si on arrive là, c'est forcément que Z = 1, donc le saut est toujours pris. C'est un `jmp` déguisé, un octet plus court.

On écrit 4 octets au PPU par image : c'est très court, ça tient largement dans le vblank.
</details>

<details>
<summary>Exercice 4</summary>

Sans la remise du scroll, voici ce que ça donne :

![Le bug du scroll oublié](images/03-bug-scroll.png)

Tout l'écran est décalé ! Ton `PPUADDR` (qui pointait sur « 2026 ») a écrasé la position de scroll, et le PPU dessine l'image à partir de là. C'est la règle d'or n°2 en action. Retiens bien cette image : le jour où ton écran « saute » bizarrement, tu sauras quoi chercher.
</details>

<details>
<summary>Exercice 5</summary>

Dans `chr.asm`, juste après le `!` (les tuiles doivent rester dans l'ordre croissant) :

```asm
TILE_AT '#'                 ; $23 : un cœur
TILE ".11.11..", \
     "1111111.", \
     "1111111.", \
     "1111111.", \
     ".11111..", \
     "..111...", \
     "...1....", \
     "........"             ; fin du cœur
```

Puis un message `.byte "I # NES", 0`. Pour le mettre en rouge, ajoute une palette avec du rouge (`$16`), et utilise l'exercice 2.
</details>

---

## 3.11 Répète-le

Crée un dossier `essai3`. Copie `nes.cfg`, `build.bat`, `nes.inc` et `chr.asm` (la police). **Tout le reste, de mémoire :**

- [ ] Le squelette complet (Reset, MainLoop, Nmi, Irq) : checklist du chapitre 2
- [ ] `LoadPalettes` : motif « écrire au PPU » + motif « copier N octets d'une table »
- [ ] `ClearNametable` : 4 × 256 zéros en `$2000`, avec X et Y
- [ ] `PrintText` : `(ptr), y` avec Y = 1, puis 0, puis à partir de 2
- [ ] La macro `PRINT` : motif « charger un pointeur » + `jsr PrintText`
- [ ] Un message : `.word` adresse, `.byte` texte, `0`
- [ ] La formule : `$2000` + ligne × 32 + colonne

Affiche un écran titre pour ton futur jeu : le nom du jeu en haut, « APPUIE SUR START » au milieu, ton pseudo en bas. Il resservira au chapitre 13 !

---

## Pour creuser *(facultatif)*

- [Les tables de motifs](https://www.nesdev.org/wiki/PPU_pattern_tables) : le format des tuiles (les 2 « plans » de bits que fabrique la macro `TILE`).
- [Les nametables](https://www.nesdev.org/wiki/PPU_nametables) : la grille, et les 4 nametables (on en reparlera pour le scrolling).
- [Les tables d'attributs](https://www.nesdev.org/wiki/PPU_attribute_tables) : le détail des couleurs par zone.
- [Les macros de ca65](https://cc65.github.io/doc/ca65.html#macros) : tout ce qu'on peut faire avec `.macro`.
- [Les modes d'adressage du 6502](https://www.nesdev.org/wiki/CPU_addressing_modes) : `(ptr), y` et tous les autres.

---

## La suite

Tu as maintenant toutes les bases : le squelette, la NMI, le décor, les palettes, les tables, les pointeurs. Dans la **partie 2**, on attaque le jeu de plateforme : au chapitre 4, un **sprite** (ton personnage) apparaît à l'écran, par-dessus le décor.

[⬅ Chapitre 2](02-squelette.md) | [Sommaire](README.md) | [Chapitre 4 : Un sprite à l'écran ➡](04-sprite.md)
