# Chapitre 2 : Le squelette, initialisation, NMI et boucle de jeu

> **Dans ce chapitre :** on écrit le **squelette** que tu recopieras au début de chaque jeu NES : un démarrage complet et propre, une **boucle de jeu** qui tourne à 60 images par seconde, et la **NMI**, le seul moment où l'on a le droit de toucher à l'image. Pour le prouver, la couleur de fond va changer toute seule toutes les demi-secondes.

[⬅ Chapitre 1](01-premiere-rom.md) | [Sommaire](README.md) | [Chapitre 3 ➡](03-hello-world.md)

---

## Le résultat

| Image 10 | Image 45 | Image 75 |
|:--------:|:--------:|:--------:|
| ![](images/02-couleur-1.png) | ![](images/02-couleur-2.png) | ![](images/02-couleur-3.png) |

Bleu, rouge, vert, orange, bleu foncé, vert clair, rose, noir… puis on recommence. Ça a l'air bête, mais derrière, c'est exactement l'architecture de ton jeu de plateforme.

---

## 2.1 Le problème : quand a-t-on le droit de dessiner ?

Au chapitre 1, on a écrit la couleur **avant** d'allumer l'écran. Facile : le PPU ne dessinait rien, il était tout à nous.

Mais dans un jeu, l'écran est allumé en permanence, et on veut quand même changer des choses : déplacer des sprites, afficher le score… Et là, il y a une règle :

> **Règle d'or n°1 : quand l'écran est allumé, on n'écrit au PPU que pendant le vblank.**

Pourquoi ? Parce que pendant qu'il dessine l'image, le PPU utilise lui-même `PPUADDR` pour lire ses tuiles. Si tu écris dedans au même moment, tu lui fais perdre le fil, et l'image se brouille.

Voici à quoi ressemble une image, dans le temps :

```
  une image = 1/60 de seconde
  ├──────────── le PPU dessine l'écran (240 lignes) ───────────┤├── vblank ──┤
  │        INTERDIT d'écrire au PPU (l'image serait abîmée)     ││  AUTORISÉ   │
                                                                 ▲
                                                                 └── la NMI se déclenche ici
```

Le vblank est **court** : environ 2 270 cycles du CPU, soit quelques centaines d'instructions. Comment savoir quand il commence ? C'est le PPU qui nous prévient, grâce à la **NMI**.

## 2.2 La NMI

**NMI** veut dire *Non-Maskable Interrupt*. Concrètement : si on l'active (bit 7 de `PPUCTRL`), le PPU **interrompt le CPU** au début de chaque vblank, 60 fois par seconde. Le CPU arrête ce qu'il faisait, saute à l'adresse du vecteur NMI (notre procédure `Nmi`), l'exécute, et quand il tombe sur `rti`, il reprend exactement là où il en était.

Ça nous donne l'architecture de tous les jeux NES :

```
   ┌──────────── MainLoop ─────────────┐        ┌──────────── Nmi ─────────────┐
   │ - lit la manette                  │        │ - envoie les sprites au PPU  │
   │ - calcule : physique, collisions  │        │ - écrit palette / décor      │
   │ - PRÉPARE des variables en RAM    │ ─────► │ - remet le scroll à zéro     │
   │ - attend la prochaine NMI         │ ◄───── │ - frame_count + 1            │
   └───────────────────────────────────┘        └──────────────────────────────┘
          (prend son temps)                          (doit être RAPIDE)
```

- La **boucle principale** fait tout le travail lourd, et **range ses résultats en RAM**.
- La **NMI** se contente de **recopier** ces résultats dans le PPU, vite, pendant le vblank.

Dans notre démo : la boucle principale choisit une couleur et la range dans une variable `bg_color`. La NMI écrit `bg_color` dans la palette.

---

## 2.3 Ranger le projet

Le projet grandit, on le découpe en fichiers, exactement comme ton `nes_template` :

```
mon_jeu/
├── build.bat
├── nes.cfg
└── src/
    ├── main.asm        <- Reset, MainLoop, Nmi + la logique
    ├── nes.inc         <- les adresses du matériel (le "dictionnaire")
    ├── constants.inc   <- les réglages du jeu
    └── ram.asm         <- les variables
```

`main.asm` **inclut** les autres fichiers avec `.include` : ca65 colle leur contenu à cet endroit, comme si tu l'avais tapé. C'est la méthode la plus simple : un seul fichier à assembler, et `build.bat` ne change pas.

### `nes.inc` : le dictionnaire du matériel

Ce fichier ne contient que des noms d'adresses. Au lieu de le retaper, **copie-le depuis ton `nes_template/src/nes.inc`**. C'est l'un des rares fichiers que tu as le droit de copier-coller : c'est un dictionnaire, pas du code. Voici ce qu'il contient :

```asm
; --- PPU (processeur graphique) ---
PPUCTRL   = $2000   ; registre de contrôle du PPU (VPHB SINN) : NMI, taille sprites, tables de motifs, nametable
PPUMASK   = $2001   ; registre de masque (BGRs bMmG) : teintes de couleur, affichage des sprites et du fond
PPUSTATUS = $2002   ; registre d'état (VSO- ----) : le bit 7 = vblank en cours ; le lire remet le verrou à zéro
OAMADDR   = $2003   ; adresse de départ dans l'OAM (mémoire sprites) du PPU
OAMDATA   = $2004   ; écriture d'un octet dans l'OAM (lent, on préfère le DMA)
PPUSCROLL = $2005   ; position de défilement : écrire 2 fois (X puis Y)
PPUADDR   = $2006   ; adresse dans la VRAM du PPU : écrire 2 fois (octet haut puis octet bas)
PPUDATA   = $2007   ; lecture/écriture d'un octet à l'adresse VRAM courante (qui avance ensuite)

; --- APU (son) et E/S ---
APU_PULSE1_CTRL  = $4000   ; canal carré 1 : rapport cyclique, mode du volume, volume
APU_PULSE1_SWEEP = $4001   ; canal carré 1 : réglage du sweep (glissement de fréquence)
APU_PULSE1_LO    = $4002   ; canal carré 1 : 8 bits bas de la période (hauteur de la note)
APU_PULSE1_HI    = $4003   ; canal carré 1 : 3 bits hauts de la période + durée ; l'écrire lance la note
APU_DMC_FREQ     = $4010   ; canal DMC (échantillons) : fréquence et IRQ du DMC
OAMDMA           = $4014   ; écrire la page haute ($02) => copie 256 octets dans l'OAM
APU_STATUS       = $4015   ; active / désactive chaque canal sonore (1 bit par canal)
JOY1             = $4016   ; manette 1 : écriture = strobe, lecture = un bouton à la fois
JOY2_FRAMECTR    = $4017   ; lecture = manette 2 ; écriture = compteur de trames de l'APU

; --- Adresses dans la VRAM du PPU ---
NAMETABLE_0  = $2000   ; début de la nametable 0 (32x30 numéros de tuiles du fond)
ATTRTABLE_0  = $23C0   ; début de la table d'attributs de la nametable 0 (palettes du fond)
PALETTE_RAM  = $3F00   ; début de la mémoire des palettes (32 octets)

; --- Masques des boutons (ordre de lecture : A B Select Start Haut Bas Gauche Droite) ---
BTN_A      = %10000000   ; bit 7 : bouton A
BTN_B      = %01000000   ; bit 6 : bouton B
BTN_SELECT = %00100000   ; bit 5 : bouton Select
BTN_START  = %00010000   ; bit 4 : bouton Start
BTN_UP     = %00001000   ; bit 3 : croix Haut
BTN_DOWN   = %00000100   ; bit 2 : croix Bas
BTN_LEFT   = %00000010   ; bit 1 : croix Gauche
BTN_RIGHT  = %00000001   ; bit 0 : croix Droite
```

Tu reconnais les 5 constantes du chapitre 1. Les autres serviront au fil du tuto.

### `constants.inc` : les réglages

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

; --- Démo du chapitre 2 ---
COLOR_DELAY  = 30          ; nombre d'images entre deux changements de couleur (60 = 1 seconde)
```

Au lieu d'écrire `%10010000` en plein milieu du code, on lui donne un nom. Le jour où tu veux changer un réglage, c'est ici, et nulle part ailleurs.

### `ram.asm` : les variables

```asm
; =============================================================================
;  ram.asm - Toutes les variables du jeu
;  Incluses en premier pour que ca65 connaisse les adresses en page zéro
;  AVANT de les utiliser (=> instructions plus courtes et plus rapides).
; =============================================================================

.segment "ZEROPAGE"         ; place les variables suivantes en page zéro ($0000-$00FF)

; --- Système ---
frame_count:     .res 1     ; réserve 1 octet : compteur incrémenté par la NMI à chaque image

; --- Démo du chapitre 2 ---
color_timer:     .res 1     ; réserve 1 octet : compte à rebours avant le prochain changement de couleur
color_index:     .res 1     ; réserve 1 octet : numéro de la couleur actuelle dans la table colors
bg_color:        .res 1     ; réserve 1 octet : couleur que la NMI doit écrire dans la palette

.segment "OAM"              ; page $0200 de la RAM
oam:             .res 256   ; réserve 256 octets : copie des 64 sprites (servira au chapitre 4)

.segment "BSS"              ; le reste de la RAM ($0300-$07FF)
; (rien pour l'instant)
```

**Nouveau : déclarer une variable.** `nom: .res 1` veut dire « réserve 1 octet de RAM, et appelle-le `nom` ». Pas de type, pas de valeur de départ : juste un octet, quelque part en RAM. C'est le linker qui choisit l'adresse exacte.

La **page zéro** (`$0000-$00FF`), ce sont les 256 premiers octets de la RAM. Le 6502 y accède plus vite et avec des instructions plus courtes. On y met les variables les plus utilisées.

---

## 2.4 Le Reset complet

C'est la version « pro » du Reset du chapitre 1. Chaque bloc a une raison d'être, mais tu n'as pas besoin de toutes les connaître : **c'est un rituel**. Tu le recopieras tel quel dans chaque jeu.

### Bloc 1 : tout couper

```asm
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
```

Trois nouveautés par rapport au chapitre 1 :

- `$4017` et `$4010` : la puce son peut générer des interruptions dont on ne veut pas. On les coupe.
- `txs` : initialise la **pile** (on en reparle dans la NMI). En pratique : « mets X dans le pointeur de pile ».
- L'astuce `inx` : X valait `$FF`, on ajoute 1, il **déborde** et revient à `0`. Ça évite un `ldx #0`.

### Bloc 2 : 1re attente + nettoyage de la RAM

```asm
    bit PPUSTATUS           ; efface un éventuel vblank en attente
@vblank1:                   ; étiquette : 1re boucle d'attente
    bit PPUSTATUS           ; bit 7 de PPUSTATUS -> drapeau N
    bpl @vblank1            ; pas encore en vblank : on reboucle

    lda #0                  ; A = 0 (X vaut déjà 0)
@clear_ram:                 ; étiquette : boucle d'effacement
    sta $0000, x            ; page zéro
    sta $0300, x            ; $0300-$03FF
    sta $0400, x            ; $0400-$04FF
    sta $0500, x            ; $0500-$05FF
    sta $0600, x            ; $0600-$06FF
    sta $0700, x            ; $0700-$07FF
    inx                     ; X = X + 1
    bne @clear_ram          ; 256 tours (jusqu'à ce que X revienne à 0)
```

Tu reconnais le motif « attendre le vblank ». Puis, pendant qu'on attend que le PPU finisse de se réveiller, on met toute la RAM à zéro. À l'allumage, la RAM contient n'importe quoi ; comme ça, toutes tes variables valent 0 au départ.

**Nouveau motif : la boucle de 256.**

`sta $0300, x` veut dire : « range A à l'adresse `$0300 + X` ». C'est l'**adressage indexé** : X sert de numéro de case. Avec `inx` / `bne`, X fait 0, 1, 2… 255, puis repasse à 0 : `bne` (« saute si pas zéro ») laisse alors sortir de la boucle. Exactement 256 tours.

> **Motif : la boucle de 256**
> ```asm
>     ldx #0
> @loop:
>     sta quelque_part, x
>     inx
>     bne @loop
> ```

On saute `$0100-$01FF` (c'est la pile) et `$0200-$02FF` (les sprites, traités juste après).

### Bloc 3 : cacher les sprites, 2e attente

```asm
    lda #$FF                ; A = $FF
@clear_oam:                 ; étiquette : boucle d'effacement de l'OAM
    sta oam, x              ; oam + X = $FF
    inx                     ; X = X + 1
    bne @clear_oam          ; 256 tours

@vblank2:                   ; étiquette : 2e boucle d'attente
    bit PPUSTATUS           ; bit 7 de PPUSTATUS -> drapeau N
    bpl @vblank2            ; pas encore en vblank : on reboucle
```

Encore une boucle de 256 : on remplit la liste des sprites avec `$FF`. Un sprite à la position Y = `$FF` est sous le bas de l'écran, donc invisible. On verra les sprites au chapitre 4 ; pour l'instant, on s'assure juste qu'aucun sprite fantôme n'apparaisse.

Après la 2e attente, **le PPU est prêt**.

### Bloc 4 : initialiser le jeu, puis allumer

```asm
    lda #COLOR_DELAY        ; A = délai entre deux couleurs
    sta color_timer         ; le compte à rebours démarre
    lda colors              ; A = 1re couleur de la table
    sta bg_color            ; la NMI l'écrira dès la 1re image

    bit PPUSTATUS           ; remet à zéro le verrou d'écriture double
    lda #0                  ; A = 0
    sta PPUSCROLL           ; scroll horizontal = 0
    sta PPUSCROLL           ; scroll vertical = 0
    lda #PPUCTRL_GAME       ; A = configuration du PPU (NMI activée...)
    sta PPUCTRL             ; à partir d'ici, la NMI tourne 60 fois par seconde
    lda #PPUMASK_GAME       ; A = configuration d'affichage
    sta PPUMASK             ; l'écran s'allume
    ; on enchaîne directement sur la boucle principale
.endproc                    ; fin de la procédure Reset
```

On donne leurs valeurs de départ aux variables du jeu (la RAM est à 0, mais on veut que le compte à rebours commence à 30, pas à 0).

Puis on allume, avec un nouveau morceau : **remettre le scroll à zéro**. `PPUSCROLL` dit au PPU quel morceau du décor afficher (on s'en servira pour le scrolling). Il s'écrit en deux fois : X puis Y. On met 0 et 0 : « affiche le décor à partir du coin en haut à gauche ».

Remarque le `.endproc` **sans** `rts` ni `jmp` : le CPU « tombe » directement dans `MainLoop`, qui est écrite juste après.

---

## 2.5 La boucle principale

```asm
.proc MainLoop              ; début de la procédure MainLoop
    jsr UpdateColor         ; la logique du jeu (ici : faire tourner les couleurs)

    ; --- Attend la prochaine image ---
    lda frame_count         ; A = valeur actuelle du compteur d'images
@wait_nmi:                  ; étiquette : boucle d'attente
    cmp frame_count         ; la NMI a-t-elle changé frame_count ?
    beq @wait_nmi           ; pas encore : on attend
    jmp MainLoop            ; nouvelle image : on recommence
.endproc                    ; fin de la procédure MainLoop
```

`jsr UpdateColor` **appelle** une sous-routine : le CPU y saute, l'exécute, et revient à la ligne suivante quand il rencontre `rts`. Dans le jeu de plateforme, il y aura ici une liste de `jsr` : `ReadJoypad`, `UpdatePlayer`, `DrawPlayer`…

**Nouveau motif : attendre la NMI.** On met `frame_count` dans A, puis on compare en boucle A avec `frame_count`. Tant qu'ils sont égaux, rien ne s'est passé. Dès que la NMI fait `inc frame_count`, ils deviennent différents, et on repart pour un tour.

> **Motif : attendre la NMI**
> ```asm
>     lda frame_count
> @wait:
>     cmp frame_count
>     beq @wait
> ```

Résultat : la boucle principale fait **exactement un tour par image**. Ton jeu tourne à 60 images par seconde, ni plus ni moins.

---

## 2.6 La NMI

```asm
.proc Nmi                   ; début de la procédure Nmi
    pha                     ; sauvegarde A sur la pile
    txa                     ; A = X
    pha                     ; sauvegarde X
    tya                     ; A = Y
    pha                     ; sauvegarde Y
```

La NMI interrompt la boucle principale **n'importe où**, peut-être au milieu d'un calcul. Si la NMI modifie A, X ou Y, le calcul sera faussé au retour. Donc on les **sauvegarde** au début, et on les **restaure** à la fin.

On les range sur la **pile** : une zone de RAM (`$0100-$01FF`) qui fonctionne comme une pile d'assiettes. `pha` pose A sur la pile, `pla` reprend l'assiette du dessus. Le 6502 ne sait empiler que A, d'où les `txa` / `tya` pour passer X et Y par A.

```asm
    ; --- Envoie les sprites au PPU (servira au chapitre 4) ---
    lda #0                  ; A = 0
    sta OAMADDR             ; adresse de départ dans l'OAM = 0
    lda #>oam               ; A = $02 (page du tampon oam)
    sta OAMDMA              ; copie $0200-$02FF dans l'OAM du PPU
```

Ces 4 lignes copient les 256 octets de la liste des sprites vers le PPU, d'un coup. On le met dès maintenant pour que le squelette soit complet ; on l'expliquera au chapitre 4.

```asm
    ; --- Écrit la couleur de fond choisie par la boucle principale ---
    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    lda #>PALETTE_RAM       ; A = $3F
    sta PPUADDR             ; octet haut de l'adresse
    lda #<PALETTE_RAM       ; A = $00
    sta PPUADDR             ; octet bas : le PPU pointe sur $3F00
    lda bg_color            ; A = la couleur à afficher
    sta PPUDATA             ; écrite dans la palette
```

Le motif « écrire au PPU » du chapitre 1, avec deux améliorations :

- `bit PPUSTATUS` avant `PPUADDR` : `PPUADDR` attend deux écritures (haut puis bas). Le PPU retient où il en est grâce à un **verrou** interne. Lire `PPUSTATUS` remet ce verrou à zéro : on est sûr que la prochaine écriture sera bien l'octet haut.
- `#>PALETTE_RAM` et `#<PALETTE_RAM` : au lieu d'écrire `#$3F` et `#$00`, on prend l'octet haut (`>`) et l'octet bas (`<`) de la constante. Plus lisible, et pas d'erreur possible.

```asm
    ; --- Toujours remettre le scroll APRÈS avoir utilisé PPUADDR ---
    lda #0                  ; A = 0
    sta PPUSCROLL           ; scroll horizontal = 0
    sta PPUSCROLL           ; scroll vertical = 0
    lda #PPUCTRL_GAME       ; A = configuration du PPU
    sta PPUCTRL             ; réécrit PPUCTRL (sélectionne la nametable 0)
```

> **Règle d'or n°2 : après avoir utilisé `PPUADDR`, on remet TOUJOURS le scroll** (`PPUSCROLL` deux fois, puis `PPUCTRL`).

Pourquoi ? À l'intérieur du PPU, `PPUADDR` et le scroll partagent le même registre. Écrire une adresse **écrase** la position de scroll. Si on oublie de la remettre, l'image suivante sera décalée n'importe comment. C'est **le bug le plus fréquent** sur NES.

```asm
    inc frame_count         ; signale à la boucle principale qu'une image est passée

    pla                     ; récupère Y
    tay                     ; Y restauré
    pla                     ; récupère X
    tax                     ; X restauré
    pla                     ; A restauré
    rti                     ; retour d'interruption
.endproc                    ; fin de la procédure Nmi
```

On signale l'image à la boucle principale, puis on restaure les registres **dans l'ordre inverse** (c'est une pile : la dernière assiette posée est la première reprise). `rti` rend la main.

---

## 2.7 La logique : `UpdateColor`

```asm
.proc UpdateColor           ; début de la procédure UpdateColor
    dec color_timer         ; compte à rebours - 1
    bne @done               ; pas encore à 0 : rien à faire cette image

    lda #COLOR_DELAY        ; A = délai
    sta color_timer         ; on relance le compte à rebours

    inc color_index         ; couleur suivante
    lda color_index         ; A = numéro de la couleur
    and #%00000111          ; garde les 3 bits du bas : reste entre 0 et 7
    sta color_index         ; enregistre le numéro (revient à 0 après 7)
    tax                     ; X = numéro de la couleur
    lda colors, x           ; A = la couleur n°X de la table
    sta bg_color            ; la NMI l'écrira à la prochaine image
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure UpdateColor
```

Trois motifs très courants d'un coup :

**Le compte à rebours.** `dec` retire 1 à une variable, et met le drapeau Z à 1 si elle tombe à 0. Donc `dec` + `bne` = « tant que ce n'est pas fini, ne fais rien ».

**Le modulo gratuit.** `and #%00000111` ne garde que les 3 bits du bas. Résultat : le nombre reste toujours entre 0 et 7. Quand `color_index` passe de 7 à 8 (`%00001000`), le `and` le ramène à 0. Ça ne marche qu'avec des puissances de 2 (4, 8, 16, 32…), et on s'en sert tout le temps.

**Lire dans une table.** `lda colors, x` lit la case numéro X du tableau `colors`. C'est le même adressage indexé que pour effacer la RAM, mais en lecture.

> **Motif : lire la case X d'une table**
> ```asm
>     ldx numero
>     lda table, x
> ```

Et la table elle-même, à la fin du fichier :

```asm
.segment "RODATA"           ; données en lecture seule (dans la ROM)

colors:                     ; étiquette : table de 8 couleurs
    .byte $21, $16, $1A, $27, $12, $2A, $24, $0F ; bleu ciel, rouge, vert, orange, bleu, vert clair, rose, noir
```

`RODATA` = *read-only data* : des données fixes, rangées dans la ROM à côté du code.

---

## 2.8 Le fichier `main.asm` complet

```asm
; =============================================================================
;  Chapitre 2 - Le squelette : initialisation, NMI et boucle de jeu
; =============================================================================

.include "nes.inc"          ; inclut les adresses des registres matériels (PPU, APU, manettes)
.include "constants.inc"    ; inclut les constantes du jeu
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
@clear_ram:                 ; étiquette : boucle d'effacement
    sta $0000, x            ; page zéro
    sta $0300, x            ; $0300-$03FF
    sta $0400, x            ; $0400-$04FF
    sta $0500, x            ; $0500-$05FF
    sta $0600, x            ; $0600-$06FF
    sta $0700, x            ; $0700-$07FF
    inx                     ; X = X + 1
    bne @clear_ram          ; 256 tours (jusqu'à ce que X revienne à 0)

    lda #$FF                ; A = $FF
@clear_oam:                 ; étiquette : boucle d'effacement de l'OAM
    sta oam, x              ; oam + X = $FF
    inx                     ; X = X + 1
    bne @clear_oam          ; 256 tours

@vblank2:                   ; étiquette : 2e boucle d'attente
    bit PPUSTATUS           ; bit 7 de PPUSTATUS -> drapeau N
    bpl @vblank2            ; pas encore en vblank : on reboucle

    lda #COLOR_DELAY        ; A = délai entre deux couleurs
    sta color_timer         ; le compte à rebours démarre
    lda colors              ; A = 1re couleur de la table
    sta bg_color            ; la NMI l'écrira dès la 1re image

    bit PPUSTATUS           ; remet à zéro le verrou d'écriture double
    lda #0                  ; A = 0
    sta PPUSCROLL           ; scroll horizontal = 0
    sta PPUSCROLL           ; scroll vertical = 0
    lda #PPUCTRL_GAME       ; A = configuration du PPU (NMI activée...)
    sta PPUCTRL             ; à partir d'ici, la NMI tourne 60 fois par seconde
    lda #PPUMASK_GAME       ; A = configuration d'affichage
    sta PPUMASK             ; l'écran s'allume
.endproc                    ; fin de la procédure Reset

.proc MainLoop              ; début de la procédure MainLoop
    jsr UpdateColor         ; la logique du jeu (ici : faire tourner les couleurs)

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

    bit PPUSTATUS           ; remet à zéro le verrou d'adresse
    lda #>PALETTE_RAM       ; A = $3F
    sta PPUADDR             ; octet haut de l'adresse
    lda #<PALETTE_RAM       ; A = $00
    sta PPUADDR             ; octet bas : le PPU pointe sur $3F00
    lda bg_color            ; A = la couleur à afficher
    sta PPUDATA             ; écrite dans la palette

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

.proc UpdateColor           ; début de la procédure UpdateColor
    dec color_timer         ; compte à rebours - 1
    bne @done               ; pas encore à 0 : rien à faire cette image

    lda #COLOR_DELAY        ; A = délai
    sta color_timer         ; on relance le compte à rebours

    inc color_index         ; couleur suivante
    lda color_index         ; A = numéro de la couleur
    and #%00000111          ; garde les 3 bits du bas : reste entre 0 et 7
    sta color_index         ; enregistre le numéro (revient à 0 après 7)
    tax                     ; X = numéro de la couleur
    lda colors, x           ; A = la couleur n°X de la table
    sta bg_color            ; la NMI l'écrira à la prochaine image
@done:                      ; étiquette : fin
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure UpdateColor

.segment "RODATA"           ; données en lecture seule (dans la ROM)

colors:                     ; étiquette : table de 8 couleurs
    .byte $21, $16, $1A, $27, $12, $2A, $24, $0F ; bleu ciel, rouge, vert, orange, bleu, vert clair, rose, noir
```

Compile avec `.\build.bat run`. Les couleurs doivent défiler toutes les demi-secondes.

---

## 2.9 Les 3 règles d'or du PPU

Tu les as toutes vues dans ce chapitre. Elles sont tellement importantes qu'elles méritent un encadré :

> 1. **Écran allumé : on n'écrit au PPU que dans la NMI** (pendant le vblank).
> 2. **Après `PPUADDR`, on remet le scroll** (`PPUSCROLL` × 2, puis `PPUCTRL`).
> 3. **La NMI doit être courte.** Le gros du travail se fait dans la boucle principale, qui prépare tout en RAM.

Les gros chargements (un écran de décor complet, par exemple) se font **écran éteint**, dans le Reset, comme au chapitre 1. C'est ce qu'on fera au chapitre 3.

---

## 2.10 Exercices

1. **Plus vite.** Change `COLOR_DELAY` pour que la couleur change 6 fois par seconde.
2. **16 couleurs.** Mets 16 couleurs dans la table `colors`. Qu'est-ce qu'il faut changer d'autre ?
3. **Marche arrière.** Fais défiler les couleurs dans l'autre sens. (Indice : il suffit de changer **un seul mot**.)
4. **Clignotement.** Réécris `UpdateColor` sans compte à rebours : la couleur alterne entre noir (`$0F`) et blanc (`$30`) toutes les 8 images, en utilisant juste `frame_count`. (Indice : regarde le bit 3 de `frame_count`.)
5. **Casse tout (pour apprendre).** Supprime les deux `sta PPUSCROLL` de la NMI. Ici, tu ne verras rien de changé, car tout l'écran est uni… Tu verras les dégâts au chapitre 3, quand il y aura du texte à l'écran.

### Solutions

<details>
<summary>Exercice 1</summary>

60 images par seconde ÷ 6 = 10 :

```asm
COLOR_DELAY  = 10          ; nombre d'images entre deux changements de couleur
```
</details>

<details>
<summary>Exercice 2</summary>

La table doit avoir 16 octets, et le modulo doit garder 4 bits (0 à 15) au lieu de 3 :

```asm
    and #%00001111          ; garde les 4 bits du bas : reste entre 0 et 15
```
</details>

<details>
<summary>Exercice 3</summary>

Remplace `inc color_index` par `dec color_index`. Quand l'index passe de 0 à -1, il vaut `$FF` (`%11111111`), et le `and #%00000111` le ramène à 7. Le modulo marche dans les deux sens !
</details>

<details>
<summary>Exercice 4</summary>

Le bit 3 de `frame_count` passe de 0 à 1 toutes les 8 images :

```asm
.proc UpdateColor           ; début de la procédure UpdateColor
    lda frame_count         ; A = compteur d'images
    and #%00001000          ; garde le bit 3 : change toutes les 8 images
    beq @black              ; bit à 0 : noir
    lda #$30                ; bit à 1 : A = blanc
    sta bg_color            ; la NMI l'écrira
    rts                     ; retour à l'appelant
@black:                     ; étiquette : cas noir
    lda #$0F                ; A = noir
    sta bg_color            ; la NMI l'écrira
    rts                     ; retour à l'appelant
.endproc                    ; fin de la procédure UpdateColor
```

Ce motif `lda frame_count` / `and #bit` sert partout pour les animations : ton template l'utilise pour faire courir le personnage.
</details>

---

## 2.11 Répète-le

Le squelette, c'est **le** code à connaître par cœur. Crée un dossier `essai2`, copie `nes.cfg`, `build.bat` et `nes.inc`, et réécris le reste de mémoire. Voici la checklist du Reset, dans l'ordre :

- [ ] `sei`, `cld`
- [ ] `$40` → `$4017`
- [ ] `$FF` → pile (`ldx` / `txs`)
- [ ] `inx` (X = 0), puis 0 → `PPUCTRL`, `PPUMASK`, `$4010`
- [ ] `bit PPUSTATUS`, puis 1re attente de vblank
- [ ] Boucle de 256 : RAM à 0 (`$0000`, `$0300` à `$0700`)
- [ ] Boucle de 256 : `oam` à `$FF`
- [ ] 2e attente de vblank
- [ ] *(chargement du jeu, écran éteint)*
- [ ] Scroll à 0, `PPUCTRL_GAME`, `PPUMASK_GAME`

Et la NMI :

- [ ] Sauver A, X, Y (`pha`, `txa`/`pha`, `tya`/`pha`)
- [ ] DMA des sprites (`OAMADDR` = 0, `>oam` → `OAMDMA`)
- [ ] *(écritures au PPU)*
- [ ] Scroll à 0, `PPUCTRL_GAME`
- [ ] `inc frame_count`
- [ ] Restaurer Y, X, A (dans l'ordre inverse), `rti`

Refais-le plusieurs jours de suite. Le jour où tu l'écris sans regarder la liste, tu as gagné.

---

## Pour creuser *(facultatif)*

- [Le code d'initialisation](https://www.nesdev.org/wiki/Init_code) : le Reset standard, ligne par ligne.
- [La NMI](https://www.nesdev.org/wiki/NMI) : ce qu'on peut faire dedans, et combien de temps on a.
- [Le scroll et le registre interne du PPU](https://www.nesdev.org/wiki/PPU_scrolling) : pourquoi `PPUADDR` casse le scroll (attention, c'est costaud).
- [La pile du 6502](https://www.nesdev.org/wiki/Stack) : comment marchent `pha`, `pla`, `jsr` et `rts`.

---

[⬅ Chapitre 1](01-premiere-rom.md) | [Sommaire](README.md) | [Chapitre 3 : Hello World ➡](03-hello-world.md)
