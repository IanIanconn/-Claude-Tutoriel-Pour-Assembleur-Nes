# Chapitre 5 : La manette

> **Dans ce chapitre :** tu lis la manette, et ton personnage se déplace avec la croix, court avec B, et change de couleur avec A. Tu découvres la différence entre un bouton **maintenu** et un bouton **qui vient d'être enfoncé**, et le personnage se retourne quand il va à gauche.

[⬅ Chapitre 4](04-sprite.md) | [Sommaire](README.md) | [Chapitre 6 ➡](06-niveau.md)

---

## Le résultat

![Le personnage, en bleu, regarde à gauche](images/05-manette.png)

Ici, le personnage a couru vers la droite, puis il est remonté vers la gauche (il s'est retourné), et on a appuyé sur A pour le passer en bleu.

---

## 5.1 Comment on lit une manette NES

La manette NES est d'une simplicité désarmante : 8 boutons, et une puce qui les envoie **un par un**, sur un seul fil. Pour la lire :

1. On écrit **1** puis **0** à l'adresse `$4016` (`JOY1`). C'est le « *strobe* » : la manette prend une photo de ses 8 boutons.
2. On lit `$4016` **8 fois**. À chaque lecture, le **bit 0** donne l'état d'un bouton (1 = appuyé), toujours dans cet ordre :

```
 lecture n°   1    2     3        4      5      6     7       8
 bouton       A    B   Select   Start   Haut   Bas  Gauche  Droite
```

On range ces 8 bits dans **un seul octet**, `buttons`, un bit par bouton. Comme A arrive en premier et qu'on le fait glisser vers la gauche à chaque lecture, il finit dans le bit 7 :

```
 buttons :  bit 7   6     5       4     3     2     1      0
            A       B   Select  Start  Haut  Bas  Gauche Droite
```

C'est exactement l'ordre des constantes `BTN_*` de ton `nes.inc` :

```asm
BTN_A      = %10000000   ; bit 7 : bouton A
BTN_B      = %01000000   ; bit 6 : bouton B
BTN_SELECT = %00100000   ; bit 5 : bouton Select
BTN_START  = %00010000   ; bit 4 : bouton Start
BTN_UP     = %00001000   ; bit 3 : croix Haut
BTN_DOWN   = %00000100   ; bit 2 : croix Bas
BTN_LEFT   = %00000010   ; bit 1 : croix Gauche
BTN_RIGHT  = %00000001   ; bit 0 : croix Droite
```

---

## 5.2 Lire la manette : `ReadJoypad`

### Version simple

Voici la version la plus lisible, pour comprendre :

```asm
    lda #1                  ; A = 1
    sta JOY1                ; strobe : la manette prend la photo
    lda #0                  ; A = 0
    sta JOY1                ; fin du strobe : elle va envoyer les boutons un par un
    ldx #8                  ; X = 8 : 8 boutons à lire
@loop:                      ; étiquette : boucle de lecture
    lda JOY1                ; lit un bouton : son état est dans le bit 0
    lsr a                   ; décale A à droite : le bit 0 tombe dans la retenue C
    rol buttons             ; décale buttons à gauche, et fait entrer C dans le bit 0
    dex                     ; un bouton de moins
    bne @loop               ; tant qu'il en reste, on continue
```

Le cœur, c'est le duo `lsr a` / `rol buttons` : 

- `lsr a` décale A d'un cran vers la droite. Le bit 0 « tombe » dans la **retenue** (le drapeau C).
- `rol buttons` décale `buttons` d'un cran vers la gauche, et fait **entrer la retenue** par la droite, dans le bit 0.

Après 8 tours, les 8 boutons sont rangés dans `buttons`, le premier lu (A) tout à gauche.

### La version du template

Ton template utilise une version un peu plus maline, qui n'a pas besoin de X. Crée `input.asm` :

```asm
; =============================================================================
;  input.asm - Lecture de la manette 1
; =============================================================================

.segment "CODE"             ; le code qui suit va dans la ROM programme

; -----------------------------------------------------------------------------
;  ReadJoypad
;  Sortie : buttons         = boutons maintenus
;           buttons_pressed = boutons enfoncés CETTE image (front montant)
;  Bit 7..0 : A B Select Start Haut Bas Gauche Droite (voir BTN_* dans nes.inc)
; -----------------------------------------------------------------------------
.proc ReadJoypad            ; début de la procédure ReadJoypad
    lda buttons             ; A = boutons de l'image précédente
    sta buttons_prev        ; les mémorise dans buttons_prev

    ; "Strobe" : la manette mémorise l'état de ses 8 boutons
    lda #1                  ; A = 1
    sta JOY1                ; écrit 1 dans $4016 : la manette enregistre l'état des boutons
    sta buttons             ; buttons = 1 : bit sentinelle qui sortira dans la retenue après 8 tours
    lsr a                   ; décale A à droite : A = 0
    sta JOY1                ; écrit 0 dans $4016 : la manette commence à envoyer les boutons un par un

@loop:                      ; étiquette : boucle de lecture des 8 boutons
    lda JOY1                ; lit $4016 : le bit 0 contient l'état du bouton courant
    lsr a                   ; décale A à droite : le bit 0 part dans la retenue (C)
    rol buttons             ; décale buttons à gauche : la retenue entre en bit 0, le bit 7 sort dans C
    bcc @loop               ; tant que la sentinelle n'est pas ressortie (C = 0), bouton suivant

    ; pressed = maintenant ET (PAS avant)
    lda buttons_prev        ; A = boutons de l'image précédente
    eor #$FF                ; inverse tous les bits : A = boutons NON maintenus avant
    and buttons             ; garde ceux qui sont maintenus maintenant
    sta buttons_pressed     ; résultat = boutons qui viennent d'être enfoncés
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure ReadJoypad
```

**L'astuce de la sentinelle :** au lieu de compter jusqu'à 8, on met `buttons = 1` au départ. À chaque `rol`, ce 1 avance d'un cran vers la gauche. Au 8e tour, il **sort** par le bit 7… et tombe dans la retenue ! Tant que C vaut 0, on continue (`bcc`). Quand C vaut 1, la sentinelle est sortie : on a lu exactement 8 boutons.

### Maintenu ou enfoncé ?

La fin de la routine calcule `buttons_pressed` : les boutons qui viennent **tout juste** d'être enfoncés, cette image-ci.

- `buttons` : « est-ce que A est **tenu** ? ». Vrai à chaque image tant qu'on garde le doigt dessus. Parfait pour **marcher**.
- `buttons_pressed` : « est-ce que A vient **d'être enfoncé** ? ». Vrai pendant **une seule image**, au moment de l'appui. Parfait pour **sauter**, **tirer**, **valider un menu**.

Le calcul : « enfoncé maintenant » ET « pas enfoncé avant ». `eor #$FF` inverse tous les bits de `buttons_prev` (le « PAS »), puis `and buttons` garde ce qui est vrai des deux côtés (le « ET »).

Ajoute les 3 variables dans `ram.asm` :

```asm
; --- Manette ---
buttons:         .res 1     ; réserve 1 octet : boutons maintenus cette image (1 bit par bouton)
buttons_prev:    .res 1     ; réserve 1 octet : boutons maintenus l'image précédente
buttons_pressed: .res 1     ; réserve 1 octet : boutons qui viennent tout juste d'être enfoncés
```

---

## 5.3 Tester un bouton

Pour savoir si un bouton est appuyé, on isole son bit avec `and` :

```asm
    lda buttons             ; A = boutons maintenus
    and #BTN_RIGHT          ; garde seulement le bit "Droite" (tous les autres passent à 0)
    beq @not_right          ; résultat 0 : Droite n'est pas appuyé
    ; ... ici, Droite est appuyé ...
@not_right:
```

`and #BTN_RIGHT` met à 0 tous les bits sauf celui de Droite. S'il reste 0, le bouton n'est pas appuyé, et `beq` saute par-dessus le code.

> **Motif : tester un bouton**
> ```asm
>     lda buttons             ; (ou buttons_pressed)
>     and #BTN_xxx
>     beq @pas_appuye
>     ; ... action ...
> @pas_appuye:
> ```

---

## 5.4 Faire bouger le joueur

Ajoute dans `constants.inc` :

```asm
; --- Vitesses du joueur (en pixels par image) ---
WALK_SPEED     = 1      ; vitesse normale
RUN_SPEED      = 2      ; vitesse quand B est maintenu
```

Et dans `ram.asm`, une variable temporaire et deux variables pour le joueur :

```asm
tmp0:            .res 1     ; réserve 1 octet : variable temporaire (ne pas garder entre 2 jsr)
```
```asm
player_facing:   .res 1     ; réserve 1 octet : direction du regard (0 = droite, 1 = gauche)
player_pal:      .res 1     ; réserve 1 octet : palette du joueur (0 = rouge, 2 = bleu)
```

Une **variable temporaire** (`tmp0`), c'est un brouillon : une routine s'en sert pour un calcul, puis l'oublie. On ne compte jamais sur sa valeur après un `jsr`, puisque la routine appelée a pu s'en servir aussi.

Dans `InitPlayer`, initialise les deux nouvelles variables :

```asm
    lda #0                  ; A = 0
    sta player_facing       ; regarde vers la droite
    sta player_pal          ; palette 0 (rouge)
```

Puis la routine principale du joueur, dans `player.asm` :

```asm
; -----------------------------------------------------------------------------
;  UpdatePlayer - appelée une fois par image, juste après ReadJoypad
; -----------------------------------------------------------------------------
.proc UpdatePlayer          ; début de la procédure UpdatePlayer
    ; --- Vitesse : WALK_SPEED, ou RUN_SPEED si B est maintenu ---
    lda #WALK_SPEED         ; A = vitesse normale
    sta tmp0                ; tmp0 = vitesse de cette image
    lda buttons             ; A = boutons maintenus
    and #BTN_B              ; garde seulement le bit du bouton B
    beq @speed_ok           ; B pas maintenu : on garde la vitesse normale
    lda #RUN_SPEED          ; B maintenu : A = vitesse de course
    sta tmp0                ; tmp0 = vitesse de course
@speed_ok:                  ; étiquette : la vitesse est dans tmp0

    ; --- Droite : x = x + vitesse ---
    lda buttons             ; A = boutons maintenus
    and #BTN_RIGHT          ; garde seulement le bit "Droite"
    beq @not_right          ; pas appuyé : on passe à la suite
    lda player_x            ; A = x du joueur
    clc                     ; efface la retenue avant l'addition
    adc tmp0                ; A = x + vitesse
    sta player_x            ; enregistre le nouveau x
    lda #0                  ; A = 0
    sta player_facing       ; le joueur regarde à droite
@not_right:                 ; étiquette : Droite traité

    ; --- Gauche : x = x - vitesse ---
    lda buttons             ; A = boutons maintenus
    and #BTN_LEFT           ; garde seulement le bit "Gauche"
    beq @not_left           ; pas appuyé : on passe à la suite
    lda player_x            ; A = x du joueur
    sec                     ; met la retenue à 1 avant la soustraction
    sbc tmp0                ; A = x - vitesse
    sta player_x            ; enregistre le nouveau x
    lda #1                  ; A = 1
    sta player_facing       ; le joueur regarde à gauche
@not_left:                  ; étiquette : Gauche traité

    ; --- Bas : y = y + vitesse ---
    lda buttons             ; A = boutons maintenus
    and #BTN_DOWN           ; garde seulement le bit "Bas"
    beq @not_down           ; pas appuyé : on passe à la suite
    lda player_y            ; A = y du joueur
    clc                     ; efface la retenue avant l'addition
    adc tmp0                ; A = y + vitesse
    sta player_y            ; enregistre le nouveau y
@not_down:                  ; étiquette : Bas traité

    ; --- Haut : y = y - vitesse ---
    lda buttons             ; A = boutons maintenus
    and #BTN_UP             ; garde seulement le bit "Haut"
    beq @not_up             ; pas appuyé : on passe à la suite
    lda player_y            ; A = y du joueur
    sec                     ; met la retenue à 1 avant la soustraction
    sbc tmp0                ; A = y - vitesse
    sta player_y            ; enregistre le nouveau y
@not_up:                    ; étiquette : Haut traité

    ; --- A : change de couleur, UNE fois par appui ---
    lda buttons_pressed     ; A = boutons qui viennent d'être enfoncés
    and #BTN_A              ; garde seulement le bit du bouton A
    beq @done               ; A pas enfoncé à l'instant : terminé
    lda player_pal          ; A = palette actuelle (0 ou 2)
    eor #%00000010          ; inverse le bit 1 : 0 devient 2, 2 devient 0
    sta player_pal          ; enregistre la nouvelle palette
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure UpdatePlayer
```

C'est **quatre fois le même bloc**. Tape-les tous les quatre, sans copier-coller : c'est exactement le genre de répétition qui fait rentrer `lda` / `and` / `beq` / `clc` / `adc` / `sta`.

Deux remarques :

- **Les coordonnées Y grandissent vers le bas.** Haut = `y - vitesse`, Bas = `y + vitesse`. Comme sur tout écran d'ordinateur.
- **`eor` comme interrupteur.** `eor #%00000010` inverse le bit 1 et ne touche pas aux autres. Appliqué deux fois, on revient au départ. C'est l'outil parfait pour un **va-et-vient** : 0 → 2 → 0 → 2…

> **Motif : bascule (va-et-vient)**
> ```asm
>     lda variable
>     eor #%000000X0      ; le ou les bits à inverser
>     sta variable
> ```

Essaie de remplacer `buttons_pressed` par `buttons` pour le bouton A : la couleur change à **chaque image** tant que tu appuies, c'est-à-dire 60 fois par seconde. Impossible à contrôler. D'où l'intérêt de `buttons_pressed`.

---

## 5.5 Se retourner

Dans l'exercice 3 du chapitre 4, on a vu que pour regarder à gauche, il faut **deux choses** : échanger les colonnes, et activer le miroir horizontal (bit 6). Maintenant, `DrawPlayer` choisit selon `player_facing`, et ajoute la palette du joueur. Remplace la partie « tuiles » et « attributs » de `DrawPlayer` par :

```asm
    ; --- Tuiles et attributs, selon la direction ---
    lda player_facing       ; A = direction du regard
    bne @face_left          ; 1 : le joueur regarde à gauche

    lda #SPR_HEAD_L         ; A = tuile tête moitié gauche
    sta oam + OAM_PLAYER + 1  ; à gauche (sprite 0)
    lda #SPR_HEAD_R         ; A = tuile tête moitié droite
    sta oam + OAM_PLAYER + 5  ; à droite (sprite 1)
    lda #SPR_LEGS_IDLE      ; A = tuile corps moitié gauche
    sta oam + OAM_PLAYER + 9  ; à gauche (sprite 2)
    lda #SPR_LEGS_IDLE + 1  ; A = tuile corps moitié droite
    sta oam + OAM_PLAYER + 13 ; à droite (sprite 3)
    lda player_pal          ; A = attributs : la palette, pas de miroir
    jmp @set_attr           ; va écrire les attributs

@face_left:                 ; étiquette : le joueur regarde à gauche
    lda #SPR_HEAD_R         ; A = tuile tête moitié DROITE
    sta oam + OAM_PLAYER + 1  ; placée à GAUCHE (sprite 0)
    lda #SPR_HEAD_L         ; A = tuile tête moitié GAUCHE
    sta oam + OAM_PLAYER + 5  ; placée à DROITE (sprite 1)
    lda #SPR_LEGS_IDLE + 1  ; A = tuile corps moitié droite
    sta oam + OAM_PLAYER + 9  ; placée à gauche (sprite 2)
    lda #SPR_LEGS_IDLE      ; A = tuile corps moitié gauche
    sta oam + OAM_PLAYER + 13 ; placée à droite (sprite 3)
    lda player_pal          ; A = la palette...
    ora #%01000000          ; ...+ le bit 6 : miroir horizontal

@set_attr:                  ; étiquette : écriture des attributs (valeur dans A)
    sta oam + OAM_PLAYER + 2  ; attributs du sprite 0
    sta oam + OAM_PLAYER + 6  ; attributs du sprite 1
    sta oam + OAM_PLAYER + 10 ; attributs du sprite 2
    sta oam + OAM_PLAYER + 14 ; attributs du sprite 3
    rts                     ; retour à l'appelant
```

**Nouveau motif : `if / else` en assembleur.** Il n'y a pas de `else` : on saute vers le cas 2 (`bne @face_left`), et à la fin du cas 1, on **saute par-dessus** le cas 2 (`jmp @set_attr`). Les deux chemins se rejoignent à `@set_attr`, avec la bonne valeur dans A.

> **Motif : si / sinon**
> ```asm
>     lda condition
>     bne @cas_2
>     ; ... cas 1 ...
>     jmp @suite
> @cas_2:
>     ; ... cas 2 ...
> @suite:
> ```

Et `ora #%01000000` **allume** le bit 6 sans toucher aux autres : la palette (bits 0-1) est conservée.

> **Les 3 outils pour les bits :** `and` pour **garder** (ou tester) des bits, `ora` pour en **allumer**, `eor` pour en **inverser**.

---

## 5.6 Brancher le tout

Dans `main.asm`, la boucle principale suit maintenant l'ordre de tous les jeux vidéo :

```asm
.proc MainLoop              ; début de la procédure MainLoop
    jsr ReadJoypad          ; lit l'état de la manette
    jsr UpdatePlayer        ; déplace le joueur selon les boutons

    jsr DrawPlayer          ; écrit les 4 sprites du joueur dans le tampon OAM
    jsr DrawCoin            ; écrit le sprite de la pièce dans le tampon OAM

    lda frame_count         ; A = valeur actuelle du compteur d'images
@wait_nmi:                  ; étiquette : boucle d'attente
    cmp frame_count         ; la NMI a-t-elle changé frame_count ?
    beq @wait_nmi           ; pas encore : on attend
    jmp MainLoop            ; nouvelle image : on recommence
.endproc                    ; fin de la procédure MainLoop
```

> **Lire → mettre à jour → dessiner → attendre.** Toujours dans cet ordre. C'est la boucle de jeu universelle, de la NES à la PS5.

Ajoute `.include "input.asm"` avant `.include "player.asm"`. Et pour le confort, un petit mode d'emploi à l'écran, dans `data.asm` :

```asm
msg_title:                  ; étiquette : titre
    .word NAMETABLE_0 + 4 * 32 + 6      ; ligne 4, colonne 6
    .byte "CHAPITRE 5 : MANETTE", 0     ; 20 caractères

msg_help1:                  ; étiquette : aide, ligne 1
    .word NAMETABLE_0 + 22 * 32 + 9     ; ligne 22, colonne 9
    .byte "CROIX : BOUGER", 0           ; 14 caractères

msg_help2:                  ; étiquette : aide, ligne 2
    .word NAMETABLE_0 + 24 * 32 + 9     ; ligne 24, colonne 9
    .byte "B : COURIR", 0               ; 10 caractères

msg_help3:                  ; étiquette : aide, ligne 3
    .word NAMETABLE_0 + 26 * 32 + 9     ; ligne 26, colonne 9
    .byte "A : COULEUR", 0              ; 11 caractères
```

…avec trois `PRINT msg_help1` / `2` / `3` dans le Reset, après `PRINT msg_title`.

Compile, lance, joue ! Si les touches ne répondent pas, va dans les réglages d'entrée de Mesen (*Settings → Input*) et associe des touches du clavier à la manette 1.

Le code complet est dans `code/05-manette/`.

---

## 5.7 Exercices

1. **Les bords de l'écran.** Fais sortir le personnage par la gauche : il réapparaît à droite ! (x passe de 0 à 255.) Empêche-le de sortir à gauche et à droite.
2. **Retour au départ.** Quand on appuie sur Start, le personnage revient à sa position de départ.
3. **Super course.** Ajoute une 3e vitesse : avec B **et** Select maintenus, le personnage va à 4 pixels par image.
4. **La pièce te poursuit.** La pièce se rapproche du joueur d'un pixel par image, en X et en Y. (Il faut lui donner des variables `coin_x` / `coin_y`.)

### Solutions

<details>
<summary>Exercice 1 : les bords de l'écran</summary>

Ajoute dans `constants.inc` :

```asm
MAX_X          = 256 - 16 ; x maximum : le dessin fait 16 pixels de large
```

**À droite**, on compare le résultat à la limite :

```asm
    lda player_x            ; A = x du joueur
    clc                     ; efface la retenue avant l'addition
    adc tmp0                ; A = x + vitesse
    cmp #MAX_X + 1          ; a-t-on dépassé la limite droite ?
    bcc @right_ok           ; non (A < MAX_X + 1) : c'est bon
    lda #MAX_X              ; oui : on se colle à la limite
@right_ok:                  ; étiquette : x est valide
    sta player_x            ; enregistre le nouveau x
```

**À gauche**, astuce : la soustraction nous dit elle-même si on est passé sous 0 ! Après `sec` / `sbc`, la retenue C reste à 1 si tout va bien, et passe à 0 s'il a fallu « emprunter » (le résultat serait négatif) :

```asm
    lda player_x            ; A = x du joueur
    sec                     ; met la retenue à 1 avant la soustraction
    sbc tmp0                ; A = x - vitesse
    bcs @left_ok            ; C = 1 : pas d'emprunt, x est resté >= 0
    lda #0                  ; C = 0 : on est passé sous 0, on se colle au bord
@left_ok:                   ; étiquette : x est valide
    sta player_x            ; enregistre le nouveau x
```

> **Motif : comparer** — après `cmp #N` : `bcc` saute si A **<** N, `bcs` saute si A **≥** N, `beq` si A **=** N.

Pour le haut et le bas, c'est la même chose avec Y (le bas de l'écran utile est vers 224).
</details>

<details>
<summary>Exercice 2 : retour au départ</summary>

Juste avant le test du bouton A, dans `UpdatePlayer` :

```asm
    lda buttons_pressed     ; A = boutons qui viennent d'être enfoncés
    and #BTN_START          ; Start vient d'être enfoncé ?
    beq @no_start           ; non : on passe
    jsr InitPlayer          ; oui : retour à la position de départ
@no_start:                  ; étiquette : Start traité
```

On réutilise `InitPlayer` : une routine peut en appeler une autre.
</details>

<details>
<summary>Exercice 3 : super course</summary>

Il faut tester **deux** bits à la fois. `and` garde les deux, puis on compare au masque complet avec `cmp` :

```asm
SUPER_SPEED    = 4      ; vitesse avec B + Select
```

```asm
@speed_ok:                  ; (juste après le choix B / pas B)
    lda buttons             ; A = boutons maintenus
    and #BTN_B | BTN_SELECT ; garde les bits de B et de Select
    cmp #BTN_B | BTN_SELECT ; les DEUX sont-ils appuyés ?
    bne @speed_final        ; non : on garde la vitesse choisie
    lda #SUPER_SPEED        ; oui : A = super vitesse
    sta tmp0                ; tmp0 = super vitesse
@speed_final:               ; étiquette : vitesse définitive dans tmp0
```

`BTN_B | BTN_SELECT` est calculé par ca65 : `|` est le « OU » de l'assembleur, il donne `%01100000`.
</details>

<details>
<summary>Exercice 4 : la pièce te poursuit</summary>

Dans `ram.asm` :

```asm
; --- Pièce ---
coin_x:          .res 1     ; réserve 1 octet : position X de la pièce
coin_y:          .res 1     ; réserve 1 octet : position Y de la pièce
```

Dans `player.asm`, deux nouvelles routines :

```asm
.proc InitCoin              ; début de la procédure InitCoin
    lda #COIN_X             ; A = X de départ de la pièce
    sta coin_x              ; coin_x = COIN_X
    lda #COIN_Y             ; A = Y de départ de la pièce
    sta coin_y              ; coin_y = COIN_Y
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure InitCoin

.proc UpdateCoin            ; début de la procédure UpdateCoin
    ; --- En X : un pas vers le joueur ---
    lda coin_x              ; A = x de la pièce
    cmp player_x            ; compare avec x du joueur
    beq @move_y             ; égal : pas de déplacement horizontal
    bcc @go_right           ; coin_x < player_x : la pièce va à droite
    dec coin_x              ; sinon (coin_x > player_x) : elle va à gauche
    jmp @move_y             ; passe à l'axe Y
@go_right:                  ; étiquette : vers la droite
    inc coin_x              ; x de la pièce + 1
@move_y:                    ; étiquette : axe Y
    ; --- En Y : un pas vers le joueur ---
    lda coin_y              ; A = y de la pièce
    cmp player_y            ; compare avec y du joueur
    beq @done               ; égal : pas de déplacement vertical
    bcc @go_down            ; coin_y < player_y : la pièce descend
    dec coin_y              ; sinon : elle monte
    rts                     ; retour à l'appelant
@go_down:                   ; étiquette : vers le bas
    inc coin_y              ; y de la pièce + 1
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure UpdateCoin
```

Dans `DrawCoin`, remplace `#COIN_X` par `coin_x`, et le calcul du Y de base par :

```asm
    lda coin_y              ; A = Y de la pièce
    sec                     ; met la retenue à 1 avant la soustraction
    sbc #1                  ; - 1, comme toujours
```

Enfin, `jsr InitCoin` dans le Reset (après `jsr InitPlayer`) et `jsr UpdateCoin` dans `MainLoop` (après `jsr UpdatePlayer`). Remarque que `cmp` marche aussi avec une **variable** : `cmp player_x` compare A au contenu de `player_x`.
</details>

---

## 5.8 Répète-le

Sur une copie du chapitre 4, de mémoire :

- [ ] `ReadJoypad` : strobe (1 puis 0 dans `JOY1`), sentinelle, `lsr a` / `rol buttons` / `bcc`
- [ ] `buttons_pressed` = `buttons_prev` inversé (`eor #$FF`) ET `buttons`
- [ ] Le motif « tester un bouton » pour les 4 directions
- [ ] `clc`/`adc` pour droite et bas, `sec`/`sbc` pour gauche et haut
- [ ] La bascule de couleur avec `buttons_pressed` et `eor`
- [ ] `DrawPlayer` avec le « si / sinon » de la direction
- [ ] `MainLoop` : lire → mettre à jour → dessiner → attendre

---

## Pour creuser *(facultatif)*

- [La manette standard](https://www.nesdev.org/wiki/Standard_controller) : le protocole en détail.
- [Lire la manette](https://www.nesdev.org/wiki/Controller_reading_code) : d'autres façons de faire, dont la lecture de 2 manettes.
- [Les opérations sur les bits](https://www.nesdev.org/wiki/Bit_operations) *(en anglais)* : `and`, `ora`, `eor`, décalages.

---

[⬅ Chapitre 4](04-sprite.md) | [Sommaire](README.md) | [Chapitre 6 : Dessiner un niveau ➡](06-niveau.md)
