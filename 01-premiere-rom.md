# Chapitre 1 : Ta première ROM, un écran de couleur

> **Dans ce chapitre :** tu crées ton projet, tu écris une cinquantaine de lignes d'assembleur, tu compiles, et tu lances ta première ROM. Elle ne fait qu'une chose : **allumer l'écran en bleu**. Mais pour y arriver, tu vas écrire les trois motifs de code les plus importants de la NES.

[⬅ Chapitre 0](00-introduction.md) | [Sommaire](README.md) | [Chapitre 2 ➡](02-squelette.md)

---

## Le résultat

![Un écran bleu ciel](images/01-ecran-bleu.png)

Oui, c'est juste un écran bleu. Mais c'est **ton** écran bleu, généré par **ton** code, qui tournerait sur une vraie NES. Et c'est la base de tout le reste.

---

## 1.1 Créer le projet

Crée un dossier pour ton jeu, par exemple `E:\code\Claude\mon_jeu`, avec cette structure :

```
mon_jeu/
├── build.bat     <- le script qui compile
├── nes.cfg       <- le plan de la cartouche
└── src/
    └── main.asm  <- ton code
```

On va remplir ces trois fichiers, dans l'ordre.

---

## 1.2 Le plan de la cartouche : `nes.cfg`

Un fichier `.nes`, c'est une cartouche mise à plat dans un fichier. Il contient trois blocs, l'un derrière l'autre :

```
 game.nes  (24 592 octets)
┌──────────┬───────────────────────────────┬────────────────────┐
│ EN-TÊTE  │          PRG-ROM              │     CHR-ROM        │
│ 16 octets│  16 Ko : ton CODE             │  8 Ko : tes DESSINS│
│          │  (le CPU le voit en $C000)    │  (tuiles 8x8)      │
└──────────┴───────────────────────────────┴────────────────────┘
```

Le fichier `nes.cfg` décrit ce plan au linker `ld65`. Il lui dit : « tout ce qui est marqué `HEADER` va au début, tout ce qui est marqué `CODE` va dans la PRG-ROM… ».

**Tu n'as pas besoin de le comprendre en détail.** C'est le même fichier pour tout le tuto : tu le copies une fois, et tu n'y touches plus. Recopie-le (ou prends-le dans `code/01-premiere-rom/nes.cfg`) :

```
# =============================================================================
#  nes.cfg - Configuration du linker ld65 pour une cartouche NROM (mapper 0)
#  16 Ko de PRG-ROM (code) + 8 Ko de CHR-ROM (graphismes)
# =============================================================================

MEMORY {
    # --- RAM interne de la NES (2 Ko) ---
    ZP:      start = $0000, size = $0100, type = rw, file = "";
    # $0100-$01FF = pile du 6502 (on n'y touche pas)
    OAMBUF:  start = $0200, size = $0100, type = rw, file = "";
    RAM:     start = $0300, size = $0500, type = rw, file = "";

    # --- Contenu du fichier .nes, dans l'ordre ---
    HDR:     start = $0000, size = $0010, type = ro, file = %O, fill = yes, fillval = $00;
    PRG:     start = $C000, size = $4000, type = ro, file = %O, fill = yes, fillval = $FF;
    CHR_SPR: start = $0000, size = $1000, type = ro, file = %O, fill = yes, fillval = $00;
    CHR_BG:  start = $1000, size = $1000, type = ro, file = %O, fill = yes, fillval = $00;
}

SEGMENTS {
    ZEROPAGE: load = ZP,      type = zp,  optional = yes;
    OAM:      load = OAMBUF,  type = bss, align = $100, optional = yes;
    BSS:      load = RAM,     type = bss, optional = yes;

    HEADER:   load = HDR,     type = ro;
    CODE:     load = PRG,     type = ro;
    RODATA:   load = PRG,     type = ro,  optional = yes;
    VECTORS:  load = PRG,     type = ro, start = $FFFA;

    SPRCHR:   load = CHR_SPR, type = ro,  optional = yes;   # table de motifs $0000 : sprites
    BGCHR:    load = CHR_BG,  type = ro,  optional = yes;   # table de motifs $1000 : décor
}
```

La seule chose utile à retenir, c'est la liste des **segments**, c'est-à-dire les « tiroirs » dans lesquels tu ranges ce que tu écris :

| Segment | Ce que tu y ranges | Chapitre |
|---------|--------------------|----------|
| `HEADER` | les 16 octets d'en-tête | 1 |
| `CODE` | ton code | 1 |
| `VECTORS` | les 3 adresses de démarrage | 1 |
| `RODATA` | tes données fixes (palettes, textes, niveaux) | 2 |
| `ZEROPAGE` | tes variables les plus utilisées | 2 |
| `OAM` | la liste des sprites | 2 |
| `BSS` | tes autres variables | plus tard |
| `SPRCHR` | les dessins des sprites | 4 |
| `BGCHR` | les dessins du décor | 3 |

> Le mot-clé `optional = yes` dit à ld65 de ne pas se plaindre si un segment est vide. Ça nous permet d'utiliser ce même fichier dès le chapitre 1, alors qu'on n'a encore ni variables ni dessins.

---

## 1.3 Le script de compilation : `build.bat`

```bat
@echo off
rem ===========================================================================
rem  build.bat - Assemble le projet avec cc65 (ca65 + ld65)
rem  Resultat : build\game.nes  (+ game.dbg pour le debogueur de Mesen)
rem
rem  Utilisation :
rem     build          -> compile seulement
rem     build run      -> compile puis lance le jeu dans Mesen
rem ===========================================================================
set MESEN=E:\Mesen_2.1.1\Mesen.exe

cd /d "%~dp0"
if not exist build mkdir build

ca65 src\main.asm -g -o build\main.o
if errorlevel 1 goto error

ld65 -C nes.cfg build\main.o -o build\game.nes --dbgfile build\game.dbg -m build\game.map
if errorlevel 1 goto error

echo.
echo  OK : build\game.nes
if /i "%1"=="run" start "" "%MESEN%" build\game.nes
goto end

:error
echo.
echo  ECHEC DE LA COMPILATION
exit /b 1

:end
```

Les deux lignes qui comptent :

- `ca65 src\main.asm -g -o build\main.o` : **assemble** ton code. `-g` ajoute les infos de débogage (Mesen pourra afficher tes noms de variables).
- `ld65 -C nes.cfg build\main.o -o build\game.nes …` : **range** le tout selon le plan `nes.cfg`, et écrit la ROM.

Le petit bonus : `build run` compile **puis** lance directement le jeu dans Mesen. Si ton Mesen est ailleurs, change la ligne `set MESEN=…`.

---

## 1.4 Le code : `src/main.asm`

On va l'écrire morceau par morceau. Tape chaque bloc à la suite dans `main.asm`.

### Morceau 1 : donner des noms aux adresses

```asm
PPUCTRL   = $2000           ; registre de contrôle du PPU
PPUMASK   = $2001           ; registre d'affichage : qu'est-ce qu'on montre à l'écran ?
PPUSTATUS = $2002           ; registre d'état : le bit 7 dit si on est en vblank
PPUADDR   = $2006           ; adresse dans la mémoire du PPU (on l'écrit en 2 fois)
PPUDATA   = $2007           ; l'octet à écrire à cette adresse
```

Le `=` crée une **constante** : à partir de maintenant, écrire `PPUMASK` revient exactement à écrire `$2001`. Ça ne produit aucun code, c'est juste pour que ce soit lisible. Ce sont des registres du PPU : écrire à ces adresses, c'est lui donner des ordres.

### Morceau 2 : l'en-tête iNES

```asm
.segment "HEADER"           ; les octets suivants vont au tout début du fichier .nes
    .byte "NES", $1A        ; signature magique : "NES" + le caractère $1A
    .byte 1                 ; 1 banque de code (PRG-ROM) de 16 Ko
    .byte 1                 ; 1 banque de graphismes (CHR-ROM) de 8 Ko
    .byte %00000001         ; mapper 0, mirroring vertical
    .byte %00000000         ; mapper 0 (suite), rien de spécial
    .byte 0, 0, 0, 0, 0, 0, 0, 0 ; 8 octets inutilisés pour arriver à 16
```

- `.segment "HEADER"` : « ce qui suit va dans le tiroir HEADER ».
- `.byte` : « écris ces octets tels quels dans la ROM ». Ce n'est pas du code, ce sont des **données**.

Ces 16 octets disent à l'émulateur quel genre de cartouche c'est. Tu les recopieras à l'identique dans tous tes projets.

### Morceau 3 : les vecteurs

```asm
.segment "VECTORS"          ; les 6 derniers octets de la ROM ($FFFA-$FFFF)
    .word Nmi               ; $FFFA : où aller à chaque début d'image (vblank)
    .word Reset             ; $FFFC : où aller quand on allume la console
    .word Irq               ; $FFFE : où aller sur une IRQ (on ne s'en sert pas)
```

Quand tu allumes la NES, le CPU ne sait pas où commence ton programme. Alors il va lire **l'adresse rangée en `$FFFC`**, et il saute là-bas. C'est le **vecteur de Reset**.

`.word` écrit une adresse (2 octets). `Reset`, `Nmi` et `Irq` sont des **étiquettes** : des noms qu'on va donner à des endroits du code, juste en dessous. ca65 remplacera chaque nom par la vraie adresse.

> **À retenir :** 3 vecteurs, toujours dans cet ordre : **NMI, Reset, IRQ**.

### Morceau 4 : le début du Reset

```asm
.segment "CODE"             ; tout ce qui suit est du code, rangé dans la ROM

.proc Reset                 ; début de la procédure Reset
    sei                     ; interdit les interruptions IRQ
    cld                     ; coupe le mode décimal (inutile sur NES, mais c'est l'usage)
    ldx #0                  ; X = 0
    stx PPUCTRL             ; PPUCTRL = 0 : pas de NMI pour l'instant
    stx PPUMASK             ; PPUMASK = 0 : écran éteint
```

- `.proc Reset` … `.endproc` : définit une **procédure** nommée `Reset`. C'est une étiquette, avec en bonus une « boîte » : les étiquettes qui commencent par `@` à l'intérieur restent locales (tu peux avoir un `@loop` dans chaque procédure sans conflit).
- `sei` et `cld` : deux lignes de politesse qu'on met **toujours** en premier. On ne veut pas être interrompu pendant le démarrage.
- `ldx #0` puis `stx PPUCTRL` : mets 0 dans X, puis range X dans `PPUCTRL`. On éteint tout le PPU, le temps de le préparer.

### Morceau 5 : attendre que le PPU se réveille

**Nouveau motif : l'attente du vblank.**

```asm
    bit PPUSTATUS           ; lecture "à vide" : efface un vblank resté en attente
@vblank1:                   ; étiquette : 1re attente
    bit PPUSTATUS           ; lit l'état du PPU : son bit 7 va dans le drapeau N
    bpl @vblank1            ; N = 0 (pas encore de vblank) : on recommence
@vblank2:                   ; étiquette : 2e attente
    bit PPUSTATUS           ; relit l'état du PPU
    bpl @vblank2            ; toujours pas de vblank : on recommence
```

Le PPU dessine l'écran ligne par ligne, de haut en bas. Quand il a fini la dernière ligne, il fait une petite pause avant de recommencer : c'est le **vblank** (*vertical blank*). Ça arrive 60 fois par seconde.

Au démarrage, le PPU a besoin d'environ deux images pour se réveiller. Pendant ce temps, il ignore ce qu'on lui dit. Donc on attend **deux vblanks**.

Comment ? `bit PPUSTATUS` lit le registre d'état du PPU, et copie son **bit 7** (« je suis en vblank ») dans le drapeau **N**. Ensuite, `bpl` (*branch if plus*) saute si N vaut 0. Résultat : on tourne en rond tant que le vblank n'est pas arrivé.

> **Motif : attendre le vblank**
> ```asm
> @attente:
>     bit PPUSTATUS
>     bpl @attente
> ```
> Deux lignes. Tu vas les écrire dans chaque projet.

### Morceau 6 : choisir la couleur de fond

**Nouveau motif : écrire dans la mémoire du PPU.** C'est le plus important de toute la NES.

```asm
    lda #$3F                ; A = $3F (octet haut de l'adresse)
    sta PPUADDR             ; 1re écriture : octet haut
    lda #$00                ; A = $00 (octet bas de l'adresse)
    sta PPUADDR             ; 2e écriture : octet bas -> le PPU pointe sur $3F00
    lda #$21                ; A = $21 : un bleu ciel (essaie $16, $1A, $0F...)
    sta PPUDATA             ; écrit la couleur dans la palette
```

Le PPU a **sa propre mémoire**, séparée de celle du CPU. Le CPU ne peut pas y écrire directement. Il doit passer par un guichet :

1. Écrire l'**adresse** voulue dans `PPUADDR`, en deux fois : d'abord l'octet haut (`$3F`), puis l'octet bas (`$00`).
2. Écrire la **donnée** dans `PPUDATA`. Le PPU la range à cette adresse, puis **avance tout seul** à l'adresse suivante.

Dans la mémoire du PPU, l'adresse `$3F00` contient la **couleur de fond universelle**. On y met `$21`, un bleu ciel. La NES connaît 64 couleurs, numérotées de `$00` à `$3F` ; tu trouveras le nuancier dans « Pour creuser ».

> **Motif : écrire au PPU**
> ```asm
>     lda #>ADRESSE     ; octet haut
>     sta PPUADDR
>     lda #<ADRESSE     ; octet bas
>     sta PPUADDR
>     lda #VALEUR
>     sta PPUDATA       ; (on peut enchaîner plusieurs sta PPUDATA)
> ```

### Morceau 7 : allumer l'écran, et tourner en rond

```asm
    lda #%00001000          ; bit 3 = 1 : afficher le fond
    sta PPUMASK             ; l'image apparaît !

Forever:                    ; étiquette : boucle infinie
    jmp Forever             ; saute sur elle-même, pour toujours
.endproc                    ; fin de la procédure Reset
```

`PPUMASK` est un registre d'interrupteurs : chaque bit active quelque chose. Le bit 3 active l'affichage du **décor** (le fond). Ici, on n'a dessiné aucun décor, donc on voit juste la couleur de fond partout.

Ensuite, le programme n'a plus rien à faire. Mais un CPU ne s'arrête jamais : s'il « tombe » au bout du code, il exécute n'importe quoi. Donc on le fait tourner en rond, sagement, avec `jmp Forever`.

### Morceau 8 : NMI et IRQ

```asm
.proc Nmi                   ; début de la procédure Nmi
    rti                     ; retour d'interruption
.endproc                    ; fin de la procédure Nmi

.proc Irq                   ; début de la procédure Irq
    rti                     ; retour d'interruption
.endproc                    ; fin de la procédure Irq
```

Les vecteurs du morceau 3 pointent vers `Nmi` et `Irq`, donc ces étiquettes doivent exister. Pour l'instant, elles ne font rien : `rti` (*return from interrupt*) rend la main immédiatement. La NMI deviendra le cœur du jeu dès le chapitre 2.

---

## 1.5 Le fichier complet

Voilà `src/main.asm` en entier. Compare avec ce que tu as tapé :

```asm
; =============================================================================
;  Chapitre 1 - Ta première ROM : un écran de couleur
; =============================================================================

PPUCTRL   = $2000           ; registre de contrôle du PPU
PPUMASK   = $2001           ; registre d'affichage : qu'est-ce qu'on montre à l'écran ?
PPUSTATUS = $2002           ; registre d'état : le bit 7 dit si on est en vblank
PPUADDR   = $2006           ; adresse dans la mémoire du PPU (on l'écrit en 2 fois)
PPUDATA   = $2007           ; l'octet à écrire à cette adresse

.segment "HEADER"           ; les octets suivants vont au tout début du fichier .nes
    .byte "NES", $1A        ; signature magique : "NES" + le caractère $1A
    .byte 1                 ; 1 banque de code (PRG-ROM) de 16 Ko
    .byte 1                 ; 1 banque de graphismes (CHR-ROM) de 8 Ko
    .byte %00000001         ; mapper 0, mirroring vertical
    .byte %00000000         ; mapper 0 (suite), rien de spécial
    .byte 0, 0, 0, 0, 0, 0, 0, 0 ; 8 octets inutilisés pour arriver à 16

.segment "VECTORS"          ; les 6 derniers octets de la ROM ($FFFA-$FFFF)
    .word Nmi               ; $FFFA : où aller à chaque début d'image (vblank)
    .word Reset             ; $FFFC : où aller quand on allume la console
    .word Irq               ; $FFFE : où aller sur une IRQ (on ne s'en sert pas)

.segment "CODE"             ; tout ce qui suit est du code, rangé dans la ROM

.proc Reset                 ; début de la procédure Reset
    sei                     ; interdit les interruptions IRQ
    cld                     ; coupe le mode décimal
    ldx #0                  ; X = 0
    stx PPUCTRL             ; PPUCTRL = 0 : pas de NMI pour l'instant
    stx PPUMASK             ; PPUMASK = 0 : écran éteint

    bit PPUSTATUS           ; lecture "à vide" : efface un vblank resté en attente
@vblank1:                   ; étiquette : 1re attente
    bit PPUSTATUS           ; lit l'état du PPU : son bit 7 va dans le drapeau N
    bpl @vblank1            ; N = 0 (pas encore de vblank) : on recommence
@vblank2:                   ; étiquette : 2e attente
    bit PPUSTATUS           ; relit l'état du PPU
    bpl @vblank2            ; toujours pas de vblank : on recommence

    lda #$3F                ; A = $3F (octet haut de l'adresse)
    sta PPUADDR             ; 1re écriture : octet haut
    lda #$00                ; A = $00 (octet bas de l'adresse)
    sta PPUADDR             ; 2e écriture : octet bas -> le PPU pointe sur $3F00
    lda #$21                ; A = $21 : un bleu ciel
    sta PPUDATA             ; écrit la couleur dans la palette

    lda #%00001000          ; bit 3 = 1 : afficher le fond
    sta PPUMASK             ; l'image apparaît !

Forever:                    ; étiquette : boucle infinie
    jmp Forever             ; saute sur elle-même, pour toujours
.endproc                    ; fin de la procédure Reset

.proc Nmi                   ; début de la procédure Nmi
    rti                     ; retour d'interruption
.endproc                    ; fin de la procédure Nmi

.proc Irq                   ; début de la procédure Irq
    rti                     ; retour d'interruption
.endproc                    ; fin de la procédure Irq
```

---

## 1.6 Compiler et lancer

Dans un terminal, va dans ton dossier et lance :

```powershell
.\build.bat run
```

Tu dois voir :

```
 OK : build\game.nes
```

…et Mesen s'ouvre avec ton écran bleu. **Bravo, tu viens de programmer une NES !**

### Si ça ne marche pas

| Symptôme | Cause probable |
|----------|----------------|
| `'ca65' n'est pas reconnu…` | `C:\cc65\bin` n'est pas dans le `PATH` |
| `Error: Symbol 'Nmi' is undefined` | une faute de frappe dans un nom d'étiquette (les majuscules comptent !) |
| `Error: Unexpected trailing garbage characters` | un `;` oublié devant un commentaire |
| `main.asm:1: Error: Invalid input character: 0xEF` | ton éditeur a enregistré le fichier en « UTF-8 avec BOM ». Enregistre-le en **UTF-8** tout court (dans VS Code : clique sur « UTF-8 with BOM » en bas à droite, puis « Save with Encoding » → « UTF-8 ») |
| Mesen ne s'ouvre pas | le chemin dans `set MESEN=` n'est pas le bon. Tu peux aussi glisser `build\game.nes` dans la fenêtre de Mesen |
| L'écran reste gris ou noir | regarde le `lda #$21` (le `#` est là ?) et le `sta PPUMASK` |

---

## 1.7 Exercices

1. **Change de couleur.** Remplace `$21` par `$16` (rouge), `$1A` (vert), `$27` (orange), `$0F` (noir), `$30` (blanc). Recompile à chaque fois.
2. **Le nuancier.** Ouvre la [palette NES](https://www.nesdev.org/wiki/PPU_palettes) et choisis ta couleur préférée. Note : **n'utilise jamais `$0D`**, c'est un « noir plus noir que noir » qui fait décrocher certaines vraies télés. Pour le noir, utilise `$0F`.
3. **Éteins l'écran.** Remplace `%00001000` par `%00000000` dans `PPUMASK`. Que se passe-t-il ? (Tu verras une couleur unie, mais plus forcément la tienne : quand l'affichage est coupé, le PPU ne dessine plus rien et montre juste une couleur de sa palette.)
4. **Supprime les deux attentes de vblank** (les 6 lignes de `bit PPUSTATUS` / `bpl`). Sur Mesen, il est possible que ça marche quand même… mais sur une vraie console, l'écriture de la couleur serait ignorée au démarrage. Remets-les !

---

## 1.8 Répète-le

Ferme ce chapitre. Crée un nouveau dossier `essai1`, copie seulement `nes.cfg` et `build.bat`, et réécris `main.asm` **de mémoire**, en t'aidant uniquement de cette liste :

- [ ] Les 5 constantes du PPU (`PPUCTRL` = `$2000`… jusqu'à `PPUDATA` = `$2007`, sauf `$2003`, `$2004`, `$2005`)
- [ ] L'en-tête : `"NES", $1A`, puis 1, 1, `%00000001`, `%00000000`, puis 8 zéros
- [ ] Les 3 vecteurs : **Nmi, Reset, Irq**
- [ ] `Reset` : `sei`, `cld`, éteindre `PPUCTRL` et `PPUMASK`
- [ ] Deux fois le motif « attendre le vblank »
- [ ] Le motif « écrire au PPU » : `$3F00` ← une couleur
- [ ] Allumer `PPUMASK` (bit 3), puis boucle infinie
- [ ] `Nmi` et `Irq` qui font juste `rti`

Compile. Si ça marche du premier coup : bravo. Sinon, compare avec `code/01-premiere-rom/src/main.asm`. Recommence demain : la deuxième fois, ça prend 5 minutes.

---

## Pour creuser *(facultatif)*

- [Le format iNES](https://www.nesdev.org/wiki/INES) : le détail des 16 octets de l'en-tête.
- [Les registres du PPU](https://www.nesdev.org/wiki/PPU_registers) : `PPUCTRL`, `PPUMASK`, `PPUSTATUS`… bit par bit.
- [La palette NES](https://www.nesdev.org/wiki/PPU_palettes) : les 64 couleurs.
- [Le démarrage du PPU](https://www.nesdev.org/wiki/PPU_power_up_state) : pourquoi il faut attendre deux vblanks.

---

[⬅ Chapitre 0](00-introduction.md) | [Sommaire](README.md) | [Chapitre 2 : Le squelette ➡](02-squelette.md)
