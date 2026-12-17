# Chapitre 7 : La gravité et le saut

> **Dans ce chapitre :** ton personnage devient un vrai personnage de jeu de plateforme. Il **accélère** et **freine** en douceur, **tombe**, et **saute** avec A (plus tu gardes A enfoncé, plus il saute haut). Pour ça, tu apprends à manipuler des **nombres à virgule** et des **nombres négatifs** sur 16 bits, avec un processeur qui ne connaît que des entiers de 0 à 255.

[⬅ Chapitre 6](06-niveau.md) | [Sommaire](README.md) | Chapitre 8 *(à venir)*

---

## Le résultat

![Le personnage en plein saut, jambes repliées](images/07-saut.png)

Et voici un saut en courant, décomposé (une image sur quatre) : une belle parabole, comme dans les vrais jeux.

![La trajectoire d'un saut](images/07-trajectoire.png)

Le sol et les murs sont encore **provisoires** : le personnage retombe toujours à la hauteur de l'herbe, et traverse les plateformes. Les vraies collisions avec la carte du niveau, c'est le chapitre 8.

---

## 7.1 Le problème : des pixels entiers

Au chapitre 5, la vitesse était un nombre entier de pixels par image : 1 ou 2. À 60 images par seconde, ça fait 60 ou 120 pixels par seconde. Rien entre les deux, et surtout :

- **Pas d'accélération douce.** Pour accélérer progressivement, il faudrait des vitesses comme 0,2 → 0,4 → 0,6…
- **Pas de gravité.** La gravité ajoute un tout petit peu de vitesse vers le bas à chaque image : 0,25 pixel par image, par exemple.

Il nous faut des **nombres à virgule**. Le 6502 n'en a pas. On va les fabriquer.

---

## 7.2 La virgule fixe 8.8

L'idée est toute bête : on utilise **2 octets** pour un nombre. L'octet haut compte les **pixels**, l'octet bas compte les **256es de pixel**.

```
   octet haut   octet bas
  ┌──────────┬──────────┐
  │  pixels  │ fraction │      valeur = haut + bas / 256
  └──────────┴──────────┘
```

C'est la **virgule fixe 8.8** (8 bits avant la virgule, 8 après). En hexadécimal, c'est très lisible : les 2 premiers chiffres sont les pixels.

| Hexa | Calcul | Valeur |
|------|--------|--------|
| `$0100` | 1 + 0/256 | **1** pixel |
| `$0080` | 0 + 128/256 | **0,5** pixel |
| `$0040` | 0 + 64/256 | **0,25** pixel |
| `$0180` | 1 + 128/256 | **1,5** pixel |
| `$0480` | 4 + 128/256 | **4,5** pixels |
| `$0030` | 0 + 48/256 | **0,1875** pixel |

La position du joueur devient aussi un nombre 8.8 : `player_x` (les pixels, comme avant) et `player_x_sub` (la fraction). Le **sprite** n'utilise que `player_x`, l'écran n'ayant pas de demi-pixels. Mais la fraction s'accumule en coulisse : à 0,5 pixel par image, `player_x` avance d'un pixel toutes les 2 images.

---

## 7.3 Les nombres négatifs

Une vitesse a un **sens** : vers la gauche, vers le haut, c'est négatif. Le 6502 n'a pas de signe moins. On utilise le **complément à 2** : sur 16 bits, `-X` s'écrit `$10000 - X`.

| Valeur | Calcul | Hexa |
|--------|--------|------|
| −1 | $10000 − $0100 | `$FF00` |
| −1,5 | $10000 − $0180 | `$FE80` |
| −4,5 | $10000 − $0480 | `$FB80` |

Deux propriétés magiques :

1. **Le signe est le bit 7 de l'octet haut.** `$FF`, `$FE`, `$FB` : bit 7 à 1, négatif. `$00`, `$01`, `$04` : bit 7 à 0, positif. Et le 6502 a deux branchements pour ça : **`bmi`** (*branch if minus*, saute si le bit 7 du dernier résultat vaut 1) et **`bpl`** (*branch if plus*, saute s'il vaut 0).
2. **L'addition marche toute seule.** Ajouter −1,5, c'est simplement ajouter `$FE80` :

```
     $2800   (40,0 : position x)
   + $FE80   (−1,5 : vitesse vers la gauche)
   ───────
    $12680   → on garde 16 bits : $2680 = 38,5   ✓
```

Le « 1 » qui déborde à gauche est perdu, et c'est exactement ce qu'on veut. **Pas besoin d'une routine pour la soustraction** : on additionne toujours `position + vitesse`, que la vitesse soit positive ou négative.

Pour ne pas calculer ces valeurs à la main, ca65 le fera pour nous :

```asm
MAX_SPEED_NEG  = $10000 - MAX_SPEED   ; -1.5 px/image ($FE80) : vitesse max vers la gauche
```

---

## 7.4 Les motifs 16 bits

Le 6502 calcule sur 8 bits. Pour 16 bits, on fait l'opération **en deux fois** : d'abord les octets bas, puis les octets hauts. La **retenue** (C) fait le lien : si l'addition des octets bas déborde, C passe à 1, et le `adc` des octets hauts l'ajoute automatiquement. Exactement comme une addition posée à l'école.

> **Motif : addition 16 bits** (`a = a + b`)
> ```asm
>     clc             ; retenue à 0, une seule fois au début
>     lda a_lo
>     adc b_lo        ; octets bas (peut mettre C à 1)
>     sta a_lo
>     lda a_hi
>     adc b_hi        ; octets hauts + la retenue
>     sta a_hi
> ```

> **Motif : soustraction 16 bits** (`a = a - b`)
> ```asm
>     sec             ; retenue à 1, une seule fois au début
>     lda a_lo
>     sbc b_lo
>     sta a_lo
>     lda a_hi
>     sbc b_hi        ; octets hauts - l'emprunt éventuel
>     sta a_hi
> ```

Avec une **constante**, `<` et `>` donnent ses octets bas et haut : `<$0180` = `$80`, `>$0180` = `$01`. Donc `adc #<ACCEL` puis `adc #>ACCEL`.

Pour **comparer** deux nombres 16 bits, on fait une soustraction… sans garder le résultat. Seule la retenue nous intéresse :

> **Motif : comparaison 16 bits** (`a ≥ N ?`)
> ```asm
>     lda a_lo
>     cmp #<N         ; comme une soustraction des octets bas : prépare la retenue
>     lda a_hi
>     sbc #>N         ; octets hauts - l'emprunt
>     bcc @plus_petit ; C = 0 : a < N
>     ; ici, a >= N
> ```

Attention : cette comparaison ne connaît pas les signes. Elle marche quand les deux nombres sont **du même signe** (tous les deux positifs, ou tous les deux négatifs). C'est pour ça que dans le code, on teste toujours le signe avec `bmi` / `bpl` avant de comparer.

---

## 7.5 Les nouvelles variables et constantes

Le joueur a maintenant une **position** et une **vitesse**, en 8.8, sur les deux axes. Remplace la partie « Joueur » de `ram.asm` :

```asm
; --- Joueur (positions en virgule fixe 8.8 : octet "sub" = fraction) ---
player_x_sub:    .res 1     ; réserve 1 octet : partie fractionnaire (1/256 de pixel) de la position X
player_x:        .res 1     ; réserve 1 octet : position X en pixels
player_y_sub:    .res 1     ; réserve 1 octet : partie fractionnaire (1/256 de pixel) de la position Y
player_y:        .res 1     ; réserve 1 octet : position Y en pixels
player_vx_lo:    .res 1     ; réserve 1 octet : octet bas (fraction) de la vitesse X signée 8.8
player_vx_hi:    .res 1     ; réserve 1 octet : octet haut (pixels + signe) de la vitesse X
player_vy_lo:    .res 1     ; réserve 1 octet : octet bas (fraction) de la vitesse Y signée 8.8 (positif = vers le bas)
player_vy_hi:    .res 1     ; réserve 1 octet : octet haut (pixels + signe) de la vitesse Y
player_on_ground:.res 1     ; réserve 1 octet : vaut 1 si le joueur est posé sur le sol, 0 sinon
player_facing:   .res 1     ; réserve 1 octet : direction du regard (0 = droite, 1 = gauche)
```

`player_pal` disparaît : le bouton A sert maintenant à sauter.

Dans `constants.inc`, `WALK_SPEED` et `RUN_SPEED` sont remplacées par les **réglages de la physique**. Ce sont les constantes de ton template :

```asm
; -----------------------------------------------------------------------------
;  Physique du joueur - toutes les vitesses sont en virgule fixe 8.8
;  ($0100 = 1 pixel par image, $0080 = 0.5 pixel par image, etc.)
; -----------------------------------------------------------------------------
ACCEL       = $0030     ; accélération horizontale par image (~0.19 px/image en plus)
FRICTION    = $0020     ; décélération quand aucune direction n'est appuyée (0.125 px/image)
MAX_SPEED   = $0180     ; vitesse horizontale max (1.5 px/image)
GRAVITY     = $0040     ; gravité ajoutée à vy à chaque image (0.25 px/image)
MAX_FALL    = $0400     ; vitesse de chute max (4 px/image) - octet bas = 0 !
JUMP_SPEED  = $0480     ; impulsion de saut (4.5 px/image, hauteur ~40 px)
JUMP_CUT    = $0100     ; vitesse montante max si on relâche A (saut variable)

; Versions négatives (complément à 2 sur 16 bits), plus lisibles que -X
MAX_SPEED_NEG  = $10000 - MAX_SPEED   ; -1.5 px/image ($FE80) : vitesse max vers la gauche
JUMP_SPEED_NEG = $10000 - JUMP_SPEED  ; -4.5 px/image ($FB80) : impulsion vers le haut
JUMP_CUT_NEG   = $10000 - JUMP_CUT    ; -1 px/image ($FF00) : montée max quand A est relâché

; --- Sol et murs PROVISOIRES (remplacés par de vraies collisions au chapitre 8) ---
GROUND_Y    = 192       ; y du joueur quand il est posé sur l'herbe (208 - 16)
LEFT_LIMIT  = 16        ; x minimum : juste à droite du mur de briques de gauche
RIGHT_LIMIT = 240 - 16  ; x maximum : le dessin (16 px) touche le mur de droite
```

Ces 7 nombres **sont** le « feeling » de ton jeu. Tu vas les modifier dans les exercices, et c'est le meilleur moyen de sentir ce que fait chacun.

---

## 7.6 Le plan de `UpdatePlayer`

On réécrit entièrement `player.asm`. La routine principale ne fait plus qu'appeler 5 étapes, **toujours dans cet ordre** :

```asm
; -----------------------------------------------------------------------------
;  UpdatePlayer - appelée une fois par image
; -----------------------------------------------------------------------------
.proc UpdatePlayer          ; début de la procédure UpdatePlayer
    jsr PlayerHorizontalInput ; gère gauche/droite (accélération, friction)
    jsr PlayerJumpInput     ; gère le saut
    jsr PlayerApplyGravity  ; applique la gravité à la vitesse verticale
    jsr PlayerMoveX         ; bouge en X (et bute sur les murs provisoires)
    jsr PlayerMoveY         ; bouge en Y (et se pose sur le sol provisoire)
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure UpdatePlayer
```

> **Les manettes changent la vitesse. La vitesse change la position.** Les boutons ne touchent **jamais** directement à `player_x` ou `player_y`. C'est ce qui donne de l'inertie au personnage.

Et `InitPlayer` remet tout à zéro :

```asm
; -----------------------------------------------------------------------------
;  InitPlayer - position de départ, vitesses à zéro
; -----------------------------------------------------------------------------
.proc InitPlayer            ; début de la procédure InitPlayer
    lda #PLAYER_START_X     ; A = position X de départ
    sta player_x            ; place le joueur en X
    lda #PLAYER_START_Y     ; A = position Y de départ
    sta player_y            ; place le joueur en Y
    lda #0                  ; A = 0
    sta player_x_sub        ; fraction de X = 0
    sta player_y_sub        ; fraction de Y = 0
    sta player_vx_lo        ; vitesse X (octet bas) = 0
    sta player_vx_hi        ; vitesse X (octet haut) = 0
    sta player_vy_lo        ; vitesse Y (octet bas) = 0
    sta player_vy_hi        ; vitesse Y (octet haut) = 0
    sta player_on_ground    ; pas encore au sol (la gravité va l'y poser)
    sta player_facing       ; regarde vers la droite
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure InitPlayer
```

Un seul `lda #0`, et 8 `sta` : A garde sa valeur tant qu'on ne la change pas.

---

## 7.7 Étape 1 : marcher, avec de l'élan

Trois cas : Droite appuyé (on accélère vers la droite), Gauche appuyé (vers la gauche), ou rien (la **friction** ramène la vitesse vers 0).

```asm
; -----------------------------------------------------------------------------
;  Gauche / droite : accélération jusqu'à MAX_SPEED, sinon friction
; -----------------------------------------------------------------------------
.proc PlayerHorizontalInput ; début de la procédure PlayerHorizontalInput
    lda buttons             ; A = boutons maintenus
    and #BTN_RIGHT          ; garde seulement le bit "Droite"
    beq @not_right          ; si Droite n'est pas appuyé, on va tester Gauche

    ; --- Droite : vx += ACCEL ---
    lda #0                  ; A = 0
    sta player_facing       ; le joueur regarde à droite
    clc                     ; efface la retenue avant l'addition 16 bits
    lda player_vx_lo        ; A = octet bas de vx
    adc #<ACCEL             ; ajoute l'octet bas de l'accélération
    sta player_vx_lo        ; enregistre le nouvel octet bas
    lda player_vx_hi        ; A = octet haut de vx
    adc #>ACCEL             ; ajoute l'octet haut de l'accélération + la retenue
    sta player_vx_hi        ; enregistre le nouvel octet haut
    bmi @done               ; encore négatif (demi-tour en cours) : pas de limite
    ; si vx >= MAX_SPEED -> vx = MAX_SPEED (comparaison 16 bits)
    lda player_vx_lo        ; A = octet bas de vx
    cmp #<MAX_SPEED         ; compare avec l'octet bas de MAX_SPEED (prépare la retenue)
    lda player_vx_hi        ; A = octet haut de vx
    sbc #>MAX_SPEED         ; soustrait l'octet haut avec retenue : C = 1 si vx >= MAX_SPEED
    bcc @done               ; vx < MAX_SPEED : rien à limiter
    lda #<MAX_SPEED         ; A = octet bas de MAX_SPEED
    sta player_vx_lo        ; vx (bas) = MAX_SPEED (bas)
    lda #>MAX_SPEED         ; A = octet haut de MAX_SPEED
    sta player_vx_hi        ; vx (haut) = MAX_SPEED (haut)
    rts                     ; retour à l'appelant
```

C'est le motif « addition 16 bits » (avec une constante), puis le motif « comparaison 16 bits ». Le `bmi @done` juste après l'addition : si on allait vite vers la gauche et qu'on appuie sur Droite, la vitesse est encore négative pendant quelques images (le personnage **dérape** avant de repartir). Pas la peine de la limiter, et la comparaison ne marcherait pas avec un nombre négatif.

Gauche, c'est le **miroir** : soustraction au lieu d'addition, `bpl` au lieu de `bmi`, et on compare à `MAX_SPEED_NEG` (avec `bcs` : on limite si vx est **plus petit** que −1,5, c'est-à-dire plus rapide vers la gauche) :

```asm
@not_right:                 ; étiquette : Droite n'est pas appuyé
    lda buttons             ; A = boutons maintenus
    and #BTN_LEFT           ; garde seulement le bit "Gauche"
    beq @friction           ; si Gauche n'est pas appuyé non plus : friction

    ; --- Gauche : vx -= ACCEL ---
    lda #1                  ; A = 1
    sta player_facing       ; le joueur regarde à gauche
    sec                     ; met la retenue à 1 avant la soustraction 16 bits
    lda player_vx_lo        ; A = octet bas de vx
    sbc #<ACCEL             ; soustrait l'octet bas de l'accélération
    sta player_vx_lo        ; enregistre le nouvel octet bas
    lda player_vx_hi        ; A = octet haut de vx
    sbc #>ACCEL             ; soustrait l'octet haut + l'emprunt
    sta player_vx_hi        ; enregistre le nouvel octet haut
    bpl @done               ; encore positif : pas de limite
    ; si vx < -MAX_SPEED -> vx = -MAX_SPEED
    lda player_vx_lo        ; A = octet bas de vx
    cmp #<MAX_SPEED_NEG     ; compare avec l'octet bas de -MAX_SPEED (prépare la retenue)
    lda player_vx_hi        ; A = octet haut de vx
    sbc #>MAX_SPEED_NEG     ; soustrait l'octet haut avec retenue : C = 0 si vx < -MAX_SPEED
    bcs @done               ; vx >= -MAX_SPEED : rien à limiter
    lda #<MAX_SPEED_NEG     ; A = octet bas de -MAX_SPEED
    sta player_vx_lo        ; vx (bas) = -MAX_SPEED (bas)
    lda #>MAX_SPEED_NEG     ; A = octet haut de -MAX_SPEED
    sta player_vx_hi        ; vx (haut) = -MAX_SPEED (haut)
    rts                     ; retour à l'appelant
```

Enfin la friction : on rapproche vx de 0, sans **jamais** le dépasser (sinon le personnage repartirait dans l'autre sens).

```asm
@friction:                  ; étiquette : aucune direction appuyée
    ; --- Aucune direction : on ramène vx vers 0 ---
    lda player_vx_hi        ; A = octet haut de vx (bit 7 = signe)
    bmi @friction_neg       ; si vx est négatif, on va au cas "vitesse vers la gauche"
    ora player_vx_lo        ; combine avec l'octet bas : A = 0 seulement si vx = 0
    beq @done               ; déjà à 0 : rien à faire
    sec                     ; met la retenue à 1 avant la soustraction
    lda player_vx_lo        ; A = octet bas de vx
    sbc #<FRICTION          ; soustrait l'octet bas de la friction
    sta player_vx_lo        ; enregistre le nouvel octet bas
    lda player_vx_hi        ; A = octet haut de vx
    sbc #>FRICTION          ; soustrait l'octet haut + l'emprunt
    sta player_vx_hi        ; enregistre le nouvel octet haut
    bpl @done               ; toujours >= 0 : ok
    bmi @stop               ; on a dépassé 0 : on s'arrête net
@friction_neg:              ; étiquette : vx est négatif (le joueur va à gauche)
    clc                     ; efface la retenue avant l'addition
    lda player_vx_lo        ; A = octet bas de vx
    adc #<FRICTION          ; ajoute l'octet bas de la friction
    sta player_vx_lo        ; enregistre le nouvel octet bas
    lda player_vx_hi        ; A = octet haut de vx
    adc #>FRICTION          ; ajoute l'octet haut + la retenue
    sta player_vx_hi        ; enregistre le nouvel octet haut
    bmi @done               ; toujours < 0 : ok
@stop:                      ; étiquette : arrêt complet
    lda #0                  ; A = 0
    sta player_vx_lo        ; vx (bas) = 0
    sta player_vx_hi        ; vx (haut) = 0
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure PlayerHorizontalInput
```

Deux astuces à retenir :

- **`ora` pour tester un 16 bits à zéro.** `lda hi` / `ora lo` donne 0 seulement si les deux octets sont nuls.
- **Le changement de signe.** Une vitesse positive qui devient négative après la soustraction, c'est qu'on est **passé par 0** : on force alors 0 (`@stop`). Même chose dans l'autre sens.

> **Motif : un 16 bits vaut-il zéro ?**
> ```asm
>     lda valeur_hi
>     ora valeur_lo
>     beq @zero
> ```

---

## 7.8 Étape 2 : sauter

Le saut est **une impulsion** : au moment où on appuie sur A, et seulement si on est au sol, la vitesse verticale devient −4,5 (vers le haut). La gravité fera le reste.

```asm
; -----------------------------------------------------------------------------
;  Saut : A enfoncé au sol -> impulsion. A relâché en montée -> saut coupé
;  (plus on maintient A, plus on saute haut).
; -----------------------------------------------------------------------------
.proc PlayerJumpInput       ; début de la procédure PlayerJumpInput
    lda buttons_pressed     ; A = boutons qui viennent d'être enfoncés
    and #BTN_A              ; garde seulement le bouton A
    beq @no_jump            ; A n'a pas été enfoncé cette image : pas de nouveau saut
    lda player_on_ground    ; A = 1 si le joueur est au sol
    beq @no_jump            ; en l'air : on ne peut pas sauter
    lda #<JUMP_SPEED_NEG    ; A = octet bas de la vitesse de saut (négative = vers le haut)
    sta player_vy_lo        ; vy (bas) = impulsion de saut
    lda #>JUMP_SPEED_NEG    ; A = octet haut de la vitesse de saut
    sta player_vy_hi        ; vy (haut) = impulsion de saut
    lda #0                  ; A = 0
    sta player_on_ground    ; le joueur quitte le sol
    rts                     ; retour à l'appelant
```

`buttons_pressed`, et pas `buttons` : sinon, en gardant A enfoncé, le personnage resauterait à chaque atterrissage, comme un lapin.

**Le saut à hauteur variable**, la marque des bons jeux de plateforme : si on **relâche** A pendant la montée, on réduit la vitesse de montée à −1 pixel par image maximum. La gravité la ramène alors très vite à 0, et le saut s'arrête tôt.

```asm
@no_jump:                   ; étiquette : pas de nouveau saut cette image
    lda buttons             ; A = boutons maintenus
    and #BTN_A              ; garde seulement le bouton A
    bne @done               ; A maintenu : on laisse le saut monter
    lda player_vy_hi        ; A = octet haut de vy (bit 7 = signe)
    bpl @done               ; on descend déjà
    ; si vy < JUMP_CUT_NEG (monte plus vite que la limite) -> on la limite
    lda player_vy_lo        ; A = octet bas de vy
    cmp #<JUMP_CUT_NEG      ; compare avec l'octet bas de la limite (prépare la retenue)
    lda player_vy_hi        ; A = octet haut de vy
    sbc #>JUMP_CUT_NEG      ; soustrait l'octet haut avec retenue : C = 0 si vy < limite
    bcs @done               ; vy >= limite : on monte déjà assez lentement
    lda #<JUMP_CUT_NEG      ; A = octet bas de la limite
    sta player_vy_lo        ; vy (bas) = limite
    lda #>JUMP_CUT_NEG      ; A = octet haut de la limite
    sta player_vy_hi        ; vy (haut) = limite
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure PlayerJumpInput
```

Mesuré dans l'émulateur : A maintenu, le personnage monte de **38 pixels** (plus de 2 blocs) ; A tapoté une seule image, il ne monte que de **6 pixels**. Entre les deux, tout est possible.

---

## 7.9 Étape 3 : la gravité

À chaque image, on ajoute un peu de vitesse vers le bas. Sans limite, la vitesse de chute augmenterait sans fin : on la plafonne à `MAX_FALL` (4 pixels par image).

```asm
; -----------------------------------------------------------------------------
;  Gravité : vy += GRAVITY, limitée à MAX_FALL
; -----------------------------------------------------------------------------
.proc PlayerApplyGravity    ; début de la procédure PlayerApplyGravity
    clc                     ; efface la retenue avant l'addition 16 bits
    lda player_vy_lo        ; A = octet bas de vy
    adc #<GRAVITY           ; ajoute l'octet bas de la gravité
    sta player_vy_lo        ; enregistre le nouvel octet bas
    lda player_vy_hi        ; A = octet haut de vy
    adc #>GRAVITY           ; ajoute l'octet haut de la gravité + la retenue
    sta player_vy_hi        ; enregistre le nouvel octet haut
    bmi @done               ; en montée : pas de limite
    cmp #>MAX_FALL          ; compare l'octet haut de vy avec celui de la vitesse de chute max
    bcc @done               ; plus petit : pas encore la vitesse max
    lda #<MAX_FALL          ; A = octet bas de la vitesse de chute max
    sta player_vy_lo        ; vy (bas) = MAX_FALL (bas)
    lda #>MAX_FALL          ; A = octet haut de la vitesse de chute max
    sta player_vy_hi        ; vy (haut) = MAX_FALL (haut)
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure PlayerApplyGravity
```

Un raccourci ici : comme l'octet bas de `MAX_FALL` vaut 0 (`$0400`), il suffit de comparer les **octets hauts** (A contient encore `player_vy_hi` après le `sta`). Si tu changes `MAX_FALL` pour une valeur comme `$0380`, il faudra la vraie comparaison 16 bits.

**Pourquoi la gravité fait une parabole ?** Chaque image, la vitesse change d'une petite quantité fixe. Au début du saut, on monte vite (4,5 px), puis de moins en moins (4,25, 4, 3,75…), on s'arrête un instant au sommet, puis on redescend de plus en plus vite. C'est la physique du lancer de balle, en 4 lignes d'addition.

---

## 7.10 Étapes 4 et 5 : bouger, et s'arrêter

On ajoute enfin la vitesse à la position (motif « addition 16 bits » : la fraction d'abord, puis les pixels). Puis on vérifie les limites **provisoires** : les murs de gauche et de droite, et le sol.

```asm
; -----------------------------------------------------------------------------
;  Déplacement horizontal : x += vx, puis murs provisoires
; -----------------------------------------------------------------------------
.proc PlayerMoveX           ; début de la procédure PlayerMoveX
    ; x += vx (16 bits)
    clc                     ; efface la retenue avant l'addition 16 bits
    lda player_x_sub        ; A = fraction de x
    adc player_vx_lo        ; ajoute la fraction de vx
    sta player_x_sub        ; enregistre la nouvelle fraction
    lda player_x            ; A = x en pixels
    adc player_vx_hi        ; ajoute les pixels de vx + la retenue
    sta player_x            ; enregistre le nouveau x

    ; --- Murs provisoires : LEFT_LIMIT <= x <= RIGHT_LIMIT ---
    cmp #LEFT_LIMIT         ; x < LEFT_LIMIT ?
    bcc @hit_left           ; oui : on bute sur le mur de gauche
    cmp #RIGHT_LIMIT + 1    ; x > RIGHT_LIMIT ?
    bcc @done               ; non : x est dans les limites, terminé
    lda #RIGHT_LIMIT        ; oui : A = limite droite
    sta player_x            ; on se colle au mur de droite
    jmp @stop               ; va annuler la vitesse X
@hit_left:                  ; étiquette : mur de gauche
    lda #LEFT_LIMIT         ; A = limite gauche
    sta player_x            ; on se colle au mur de gauche
@stop:                      ; étiquette : arrêt horizontal
    lda #0                  ; A = 0
    sta player_x_sub        ; fraction de x = 0
    sta player_vx_lo        ; vx (bas) = 0
    sta player_vx_hi        ; vx (haut) = 0
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure PlayerMoveX
```

Quand on touche un mur, on **annule la vitesse**. Sinon elle resterait au maximum, et le personnage « collerait » au mur un moment après avoir relâché la croix.

Pour Y, c'est la même chose, avec le sol. Remarque la première ligne : on suppose que le joueur **n'est pas au sol**, et on ne remet `player_on_ground` à 1 que s'il touche le sol **cette image-ci**.

```asm
; -----------------------------------------------------------------------------
;  Déplacement vertical : y += vy, puis sol provisoire
; -----------------------------------------------------------------------------
.proc PlayerMoveY           ; début de la procédure PlayerMoveY
    lda #0                  ; A = 0
    sta player_on_ground    ; on suppose d'abord que le joueur n'est pas au sol

    ; y += vy (16 bits)
    clc                     ; efface la retenue avant l'addition 16 bits
    lda player_y_sub        ; A = fraction de y
    adc player_vy_lo        ; ajoute la fraction de vy
    sta player_y_sub        ; enregistre la nouvelle fraction
    lda player_y            ; A = y en pixels
    adc player_vy_hi        ; ajoute les pixels de vy + la retenue
    sta player_y            ; enregistre le nouveau y

    ; --- Sol provisoire : si on descend et que y >= GROUND_Y, on se pose ---
    lda player_vy_hi        ; A = octet haut de vy (bit 7 = signe)
    bmi @done               ; en montée : pas de sol à tester
    lda player_y            ; A = y du joueur
    cmp #GROUND_Y           ; y >= GROUND_Y ?
    bcc @done               ; non (y < GROUND_Y) : toujours en l'air
    lda #GROUND_Y           ; oui : A = hauteur du sol
    sta player_y            ; le joueur est posé pile sur le sol
    lda #1                  ; A = 1
    sta player_on_ground    ; le joueur est au sol
    lda #0                  ; A = 0
    sta player_y_sub        ; fraction de y = 0
    sta player_vy_lo        ; vy (bas) = 0
    sta player_vy_hi        ; vy (haut) = 0
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure PlayerMoveY
```

**Un détail qui compte :** même posé au sol, le joueur subit la gravité à **chaque image**. Elle le pousse d'un quart de pixel vers le bas, `PlayerMoveY` voit qu'il est « dans » le sol et le remet dessus, avec `player_on_ground = 1`. C'est ce petit va-et-vient invisible qui maintient `player_on_ground` à jour. Au chapitre 8, quand le joueur marchera dans le vide au bout d'une plateforme, c'est grâce à ça qu'il tombera tout seul.

---

## 7.11 Les jambes de saut

Dernière touche : en l'air, le personnage replie les jambes (tuiles `SPR_LEGS_JUMP`, déjà dans ton `chr.asm`). Au début de `DrawPlayer`, on choisit la tuile du corps et on la range dans `tmp0` :

```asm
.proc DrawPlayer            ; début de la procédure DrawPlayer
    ; --- Choix de la tuile du corps ---
    lda #SPR_LEGS_IDLE      ; A = tuile corps "repos" (gauche)
    ldx player_on_ground    ; X = 1 si au sol (ldx met à jour le drapeau Z)
    bne @have_legs          ; au sol : on garde "repos"
    lda #SPR_LEGS_JUMP      ; en l'air : A = tuile corps "saut" (gauche)
@have_legs:                 ; étiquette : la tuile du corps est dans A
    sta tmp0                ; tmp0 = tuile corps gauche (corps droit = tmp0 + 1)

    ; (les Y et les X : inchangés)
```

L'astuce du `ldx` : on veut tester `player_on_ground` **sans perdre A**. `ldx` charge dans X et met à jour le drapeau Z, comme `lda` l'aurait fait.

Puis, dans la partie tuiles, `tmp0` remplace `#SPR_LEGS_IDLE`, et `tmp0` + 1 remplace `#SPR_LEGS_IDLE + 1` :

```asm
    ; --- Tuiles et attributs, selon la direction ---
    lda player_facing       ; A = direction du regard
    bne @face_left          ; 1 : le joueur regarde à gauche

    lda #SPR_HEAD_L         ; A = tuile tête moitié gauche
    sta oam + OAM_PLAYER + 1  ; à gauche (sprite 0)
    lda #SPR_HEAD_R         ; A = tuile tête moitié droite
    sta oam + OAM_PLAYER + 5  ; à droite (sprite 1)
    lda tmp0                ; A = tuile corps gauche
    sta oam + OAM_PLAYER + 9  ; à gauche (sprite 2)
    clc                     ; efface la retenue avant l'addition
    adc #1                  ; A = tuile corps droite (la suivante)
    sta oam + OAM_PLAYER + 13 ; à droite (sprite 3)
    lda #%00000000          ; A = attributs : palette 0, pas de miroir
    jmp @set_attr           ; va écrire les attributs

@face_left:                 ; étiquette : le joueur regarde à gauche
    lda #SPR_HEAD_R         ; A = tuile tête moitié DROITE
    sta oam + OAM_PLAYER + 1  ; placée à GAUCHE (sprite 0)
    lda #SPR_HEAD_L         ; A = tuile tête moitié GAUCHE
    sta oam + OAM_PLAYER + 5  ; placée à DROITE (sprite 1)
    lda tmp0                ; A = tuile corps gauche
    sta oam + OAM_PLAYER + 13 ; placée à droite (sprite 3)
    clc                     ; efface la retenue avant l'addition
    adc #1                  ; A = tuile corps droite
    sta oam + OAM_PLAYER + 9  ; placée à gauche (sprite 2)
    lda #%01000000          ; A = attributs : palette 0, miroir horizontal
```

`player_pal` n'existant plus, les attributs redeviennent des constantes (`%00000000` et `%01000000`).

`MainLoop` ne change pas : `ReadJoypad`, `UpdatePlayer`, `DrawPlayer`, `DrawCoin`, attente. Le code complet est dans `code/07-gravite/`.

---

## 7.12 Les chiffres de ton personnage

Mesurés dans l'émulateur, avec les constantes du template :

| Quoi | Valeur |
|------|--------|
| Temps pour atteindre la vitesse max | 8 images (0,13 s) |
| Vitesse max | 1,5 px/image = 90 px/s |
| Glissade à l'arrêt | 8 pixels |
| Hauteur d'un saut complet (A maintenu) | 38 pixels (un peu plus de 2 blocs) |
| Hauteur d'un saut minimal (A tapoté) | 6 pixels |
| Durée d'un saut complet | environ 38 images (0,6 s) |

Retiens surtout la hauteur : **38 pixels**. Les plateformes de ton niveau sont espacées de 2 blocs (32 pixels). Avec les collisions du chapitre 8, le personnage pourra donc grimper de plateforme en plateforme. Ce n'est pas un hasard !

---

## 7.13 Si ça ne marche pas

| Symptôme | Cause probable |
|----------|----------------|
| Le personnage s'envole et ne redescend jamais | `PlayerApplyGravity` n'est pas appelée, ou `adc #>GRAVITY` est devenu `adc #<GRAVITY` |
| Il traverse le sol et réapparaît en haut | Le test du sol manque, ou `bcc` à la place de `bcs` (et inversement) |
| Il ne saute pas | Le saut teste `buttons` au lieu de `buttons_pressed`… ou `player_on_ground` n'est jamais mis à 1 |
| Il saute toujours très bas | Le test « A maintenu » de `@no_jump` teste `buttons_pressed` au lieu de `buttons` |
| Il dérive tout seul, ou va parfois 1 pixel trop vite | Un `clc` / `sec` manquant dans une opération 16 bits : une vieille retenue s'ajoute aux octets bas |
| Il vibre de gauche à droite à l'arrêt | La friction dépasse 0 sans passer par `@stop` |

---

## 7.14 Exercices

1. **Sur la Lune.** Divise la gravité par 2. Que devient la hauteur du saut ?
2. **Patinoire.** Rends le sol glissant : le personnage doit mettre longtemps à s'arrêter.
3. **Double saut.** Le personnage peut sauter une 2e fois en l'air (une seule fois, jusqu'à ce qu'il retouche le sol).
4. **Il court !** Au sol et en mouvement, le personnage alterne entre les jambes « repos » et « course » (`SPR_LEGS_RUN`) toutes les 8 images.

### Solutions

<details>
<summary>Exercice 1 : sur la Lune</summary>

```asm
GRAVITY     = $0020     ; gravité lunaire : 0.125 px/image
```

Le saut monte à **79 pixels** au lieu de 38 : la hauteur **double** quand la gravité est divisée par 2 (la vitesse met deux fois plus de temps à s'annuler). Le saut dure aussi deux fois plus longtemps : le personnage « flotte ». Pour un saut haut mais nerveux, augmente plutôt `JUMP_SPEED`.
</details>

<details>
<summary>Exercice 2 : patinoire</summary>

```asm
FRICTION    = $0004     ; presque pas de friction : 0.016 px/image
```

Le personnage glisse **71 pixels** après avoir relâché la croix, au lieu de 8. Pour que le démarrage aussi soit difficile, baisse `ACCEL` (par exemple `$0010`). Dans un vrai jeu, on utiliserait une friction différente selon la métatuile sous les pieds : une nouvelle table `mt_friction`, par exemple !
</details>

<details>
<summary>Exercice 3 : double saut</summary>

Une nouvelle variable dans `ram.asm` :

```asm
jumps_left:      .res 1     ; réserve 1 octet : nombre de sauts encore possibles en l'air
```

Dans `PlayerJumpInput`, au lieu de refuser le saut en l'air, on regarde s'il reste un saut en réserve :

```asm
    lda buttons_pressed     ; A = boutons qui viennent d'être enfoncés
    and #BTN_A              ; garde seulement le bouton A
    beq @no_jump            ; A n'a pas été enfoncé cette image : pas de nouveau saut
    lda player_on_ground    ; A = 1 si le joueur est au sol
    bne @jump               ; au sol : saut normal
    lda jumps_left          ; en l'air : reste-t-il un saut en réserve ?
    beq @no_jump            ; non : pas de saut
    dec jumps_left          ; oui : on le consomme
@jump:                      ; étiquette : on saute
    lda #<JUMP_SPEED_NEG    ; (la suite ne change pas)
```

Et dans `PlayerMoveY`, à l'atterrissage, on recharge la réserve (A vaut 1 à ce moment-là) :

```asm
    lda #1                  ; A = 1
    sta player_on_ground    ; le joueur est au sol
    sta jumps_left          ; au sol, on récupère son double saut
```

Testé : un premier saut, puis un second au sommet du premier, et le personnage monte à 73 pixels du sol. Pour un triple saut, mets 2 dans `jumps_left` (avec `lda #2` / `sta jumps_left` juste après le `sta player_on_ground`).
</details>

<details>
<summary>Exercice 4 : il court !</summary>

On remplace le choix de la tuile au début de `DrawPlayer`. On réutilise le motif « animation » du chapitre 4, en plus simple : `and #%00001000` isole le bit 3 de `frame_count`, qui vaut 0 pendant 8 images, puis 8 pendant 8 images.

```asm
    ; --- Choix de la tuile du corps ---
    lda player_on_ground    ; A = 1 si le joueur est au sol
    bne @on_ground          ; au sol : repos ou course
    lda #SPR_LEGS_JUMP      ; en l'air : A = tuile corps "saut"
    jmp @have_legs          ; tuile choisie
@on_ground:                 ; étiquette : le joueur est au sol
    lda player_vx_hi        ; A = octet haut de vx
    ora player_vx_lo        ; combine avec l'octet bas : 0 seulement si vx = 0
    beq @idle               ; immobile : repos
    lda frame_count         ; A = compteur d'images
    and #%00001000          ; bit 3 : vaut 0 pendant 8 images, puis 8 pendant 8 images
    beq @idle               ; 1re moitié : jambes "repos"
    lda #SPR_LEGS_RUN       ; 2e moitié : jambes "course"
    jmp @have_legs          ; tuile choisie
@idle:                      ; étiquette : jambes au repos
    lda #SPR_LEGS_IDLE      ; A = tuile corps "repos"
@have_legs:                 ; étiquette : la tuile du corps est dans A
    sta tmp0                ; tmp0 = tuile corps gauche (corps droit = tmp0 + 1)
```

Le motif « un 16 bits vaut-il zéro ? » sert déjà ! Pour une course plus rapide, `and #%00000100` (toutes les 4 images).
</details>

---

## 7.15 Répète-le

C'est le chapitre le plus dense. Ne cherche pas à tout retenir d'un coup : retape `player.asm` **en entier** au moins une fois, en regardant le code, puis une deuxième fois en ne regardant que les commentaires. De mémoire, vise au moins :

- [ ] Le motif « addition 16 bits » : `clc`, octets bas, octets hauts
- [ ] Le motif « comparaison 16 bits » : `lda lo` / `cmp #<N` / `lda hi` / `sbc #>N` / `bcc`
- [ ] `bmi` / `bpl` pour tester le signe d'une vitesse
- [ ] Les valeurs négatives avec `$10000 - X`
- [ ] L'ordre de `UpdatePlayer` : entrées → gravité → bouger X → bouger Y
- [ ] Le saut : impulsion avec `buttons_pressed`, coupure avec `buttons`
- [ ] `player_on_ground` mis à 0, puis à 1 seulement si on touche le sol

---

## Pour creuser *(facultatif)*

- [La virgule fixe](https://fr.wikipedia.org/wiki/Virgule_fixe) et [le complément à deux](https://fr.wikipedia.org/wiki/Compl%C3%A9ment_%C3%A0_deux) sur Wikipédia : la théorie, si tu es curieux.
- [Les comparaisons au-delà de 8 bits](http://www.6502.org/tutorials/compare_beyond.html) *(en anglais)* : comparaisons 16 bits et signées, tous les cas.
- [Les instructions du 6502](http://www.6502.org/tutorials/6502opcodes.html) *(en anglais)* : `ADC`, `SBC` et la retenue en détail.

---

[⬅ Chapitre 6](06-niveau.md) | [Sommaire](README.md) | Chapitre 8 : Les collisions *(à venir)*
