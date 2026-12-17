# Aide-mémoire

> Garde cette page ouverte dans une fenêtre à côté. **Rien ici n'est à apprendre par cœur** : c'est un endroit où chercher. Elle grandira avec les chapitres.

[⬅ Sommaire](README.md)

---

## Sommaire

- [Notations ca65](#notations-ca65)
- [Hexadécimal et binaire](#hexadécimal-et-binaire)
- [Cartes mémoire](#cartes-mémoire)
- [Registres du PPU](#registres-du-ppu)
- [Les 3 règles d'or du PPU](#les-3-règles-dor-du-ppu)
- [Sprites (OAM)](#sprites-oam)
- [Manette](#manette)
- [Nombres 16 bits, négatifs et virgule fixe](#nombres-16-bits-négatifs-et-virgule-fixe)
- [Instructions du 6502](#instructions-du-6502)
- [Modes d'adressage](#modes-dadressage)
- [Motifs de code](#motifs-de-code)
- [Couleurs utiles](#couleurs-utiles)
- [Directives ca65](#directives-ca65)
- [Liens de référence](#liens-de-référence)

---

## Notations ca65

| Écriture | Sens |
|----------|------|
| `$2A` | hexadécimal |
| `%00101010` | binaire |
| `42` | décimal |
| `'A'` | code ASCII du caractère (`$41`) |
| `#valeur` | **la valeur elle-même** (mode immédiat) |
| `adresse` (sans `#`) | **le contenu** de la case mémoire |
| `<expr` | octet bas d'une valeur 16 bits |
| `>expr` | octet haut d'une valeur 16 bits |
| `nom:` | étiquette (un nom pour une adresse) |
| `@nom:` | étiquette locale (visible seulement dans sa `.proc`) |
| `NOM = valeur` | constante |
| `Nom::MEMBRE` | un nom d'une `.enum` (ex. : `Metatile::BRICK`) |
| `A \| B` | OU entre deux constantes, calculé par ca65 (ex. : `BTN_B \| BTN_SELECT`) |
| `table + 17, x` | adresse calculée par ca65 (`table + 17`), puis + X par le 6502 |
| `;` | commentaire jusqu'à la fin de la ligne |

---

## Hexadécimal et binaire

| Déc. | Hex | Binaire | | Déc. | Hex | Binaire |
|-----:|----:|--------:|-|-----:|----:|--------:|
| 0 | `$0` | `%0000` | | 8 | `$8` | `%1000` |
| 1 | `$1` | `%0001` | | 9 | `$9` | `%1001` |
| 2 | `$2` | `%0010` | | 10 | `$A` | `%1010` |
| 3 | `$3` | `%0011` | | 11 | `$B` | `%1011` |
| 4 | `$4` | `%0100` | | 12 | `$C` | `%1100` |
| 5 | `$5` | `%0101` | | 13 | `$D` | `%1101` |
| 6 | `$6` | `%0110` | | 14 | `$E` | `%1110` |
| 7 | `$7` | `%0111` | | 15 | `$F` | `%1111` |

Un chiffre hexa = 4 bits. Un octet = 2 chiffres hexa = 8 bits : `$A5` = `%1010 0101`.

Valeurs à reconnaître : `$FF` = 255, `$80` = 128 (bit 7 seul), `$100` = 256, `$400` = 1024, `$4000` = 16 Ko.

Pour convertir : calculatrice Windows, mode **Programmeur**.

---

## Cartes mémoire

### Ce que voit le CPU

| Adresses | Contenu |
|----------|---------|
| `$0000-$00FF` | RAM : **page zéro** (variables rapides) |
| `$0100-$01FF` | RAM : **pile** |
| `$0200-$02FF` | RAM : tampon des sprites (`oam`), dans notre config |
| `$0300-$07FF` | RAM : autres variables (`BSS`) |
| `$0800-$1FFF` | copies (« miroirs ») de la RAM, inutiles |
| `$2000-$2007` | registres du PPU |
| `$4000-$4017` | son (APU), DMA des sprites, manettes |
| `$8000-$FFFF` | la cartouche (PRG-ROM). Avec 16 Ko, la ROM est visible en `$C000-$FFFF` (et recopiée en `$8000-$BFFF`) |
| `$FFFA-$FFFF` | les vecteurs : NMI, Reset, IRQ |

### Ce que voit le PPU (sa propre mémoire)

| Adresses | Contenu |
|----------|---------|
| `$0000-$0FFF` | table de motifs 0 : 256 tuiles (nos **sprites**, segment `SPRCHR`) |
| `$1000-$1FFF` | table de motifs 1 : 256 tuiles (notre **décor**, segment `BGCHR`) |
| `$2000-$23BF` | nametable 0 : 32×30 numéros de tuiles |
| `$23C0-$23FF` | table d'attributs de la nametable 0 : 64 octets de palettes |
| `$2400-$2FFF` | nametables 1, 2, 3 (scrolling, plus tard) |
| `$3F00-$3F0F` | 4 palettes du décor (4 couleurs chacune) |
| `$3F10-$3F1F` | 4 palettes des sprites |

### Formules

- Case de l'écran : **`$2000` + ligne × 32 + colonne** (ligne 0-29, colonne 0-31)
- Octet d'attribut : **`$23C0` + (ligne ÷ 4) × 8 + (colonne ÷ 4)**
- Centrer un texte de *n* caractères : **colonne = (32 − *n*) ÷ 2**
- Bloc (métatuile 16×16) du niveau : **`level_map` + ligne × 16 + colonne** (ligne 0-14, colonne 0-15)
- Bloc sous le pixel (x, y) : **colonne = x ÷ 16, ligne = y ÷ 16**

### Octet d'attribut

```
 1 octet = 4×4 tuiles (32×32 px), en 4 quarts de 2×2 tuiles :
     ┌──────────┬──────────┐
     │ bits 1-0 │ bits 3-2 │      chaque paire = un numéro de palette (0-3)
     ├──────────┼──────────┤
     │ bits 5-4 │ bits 7-6 │
     └──────────┴──────────┘
```

---

## Registres du PPU

| Nom | Adresse | Accès | Rôle |
|-----|---------|-------|------|
| `PPUCTRL` | `$2000` | écriture | réglages (NMI, tables de motifs…) |
| `PPUMASK` | `$2001` | écriture | ce qui est affiché |
| `PPUSTATUS` | `$2002` | lecture | état (vblank…). Le lire remet le verrou d'écriture double à zéro |
| `OAMADDR` | `$2003` | écriture | adresse dans la mémoire des sprites |
| `PPUSCROLL` | `$2005` | écriture ×2 | scroll X, puis Y |
| `PPUADDR` | `$2006` | écriture ×2 | adresse PPU : octet haut, puis bas |
| `PPUDATA` | `$2007` | lecture/écriture | donnée ; l'adresse avance ensuite de 1 (ou de 32) |
| `OAMDMA` | `$4014` | écriture | copie 256 octets de RAM vers les sprites |

### `PPUCTRL` (`$2000`)

| Bit | Rôle | Dans `PPUCTRL_GAME` |
|-----|------|:---:|
| 7 | **1 = NMI à chaque vblank** | 1 |
| 6 | (ne pas toucher) | 0 |
| 5 | taille des sprites : 0 = 8×8, 1 = 8×16 | 0 |
| 4 | table de motifs du **décor** : 0 = `$0000`, 1 = `$1000` | 1 |
| 3 | table de motifs des **sprites** : 0 = `$0000`, 1 = `$1000` | 0 |
| 2 | avance de `PPUDATA` : 0 = +1 (horizontal), 1 = +32 (vertical) | 0 |
| 1-0 | nametable affichée (0 à 3) | 00 |

### `PPUMASK` (`$2001`)

| Bit | Rôle | Dans `PPUMASK_GAME` |
|-----|------|:---:|
| 7-5 | accentue le bleu / vert / rouge | 000 |
| 4 | **afficher les sprites** | 1 |
| 3 | **afficher le décor** | 1 |
| 2 | sprites aussi dans les 8 pixels de gauche | 1 |
| 1 | décor aussi dans les 8 pixels de gauche | 1 |
| 0 | niveaux de gris | 0 |

### `PPUSTATUS` (`$2002`)

| Bit | Rôle |
|-----|------|
| 7 | **vblank en cours** (remis à 0 quand on le lit) |
| 6 | « sprite 0 hit » (plus tard) |
| 5 | plus de 8 sprites sur une ligne |

---

## Les 3 règles d'or du PPU

1. **Écran allumé : on n'écrit au PPU que dans la NMI** (pendant le vblank).
2. **Après `PPUADDR`, on remet le scroll** : `bit PPUSTATUS`, `PPUSCROLL` ×2, `PPUCTRL`.
3. **La NMI reste courte** : la boucle principale prépare tout en RAM, la NMI recopie.

Les gros chargements (écran complet) : **écran éteint**, dans le Reset.

---

## Sprites (OAM)

64 sprites, 4 octets chacun. Le tampon `oam` (`$0200-$02FF`) est envoyé au PPU par DMA, dans la NMI. Sprite n°*N* = octets `oam + N*4` à `oam + N*4 + 3`.

| Octet | Contenu |
|-------|---------|
| +0 | **Y − 1** (240 ou plus = caché) |
| +1 | numéro de tuile (table `$0000` dans notre config) |
| +2 | attributs (voir ci-dessous) |
| +3 | **X** |

| Bit des attributs | Rôle |
|-----|------|
| 7 | miroir vertical |
| 6 | miroir horizontal |
| 5 | 1 = derrière le décor |
| 1-0 | palette de sprite (0-3) |

- Couleur 0 d'une palette de sprite = **transparente**.
- **8 sprites maximum par ligne** horizontale (les suivants disparaissent).
- Métasprite 2×2 : même Y pour les 2 du haut, Y + 8 pour les 2 du bas ; même X pour les 2 de gauche, X + 8 pour ceux de droite.
- Regarder à gauche : bit 6 **et** échanger les colonnes de tuiles.

---

## Manette

Lire `JOY1` (`$4016`) 8 fois après un *strobe* (écrire 1 puis 0). Bit 0 de chaque lecture = un bouton. Rangés dans `buttons` :

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|-----|---|---|---|---|---|---|---|---|
| Bouton | A | B | Select | Start | Haut | Bas | Gauche | Droite |
| Constante | `BTN_A` | `BTN_B` | `BTN_SELECT` | `BTN_START` | `BTN_UP` | `BTN_DOWN` | `BTN_LEFT` | `BTN_RIGHT` |

- `buttons` = **maintenus** (marcher). `buttons_pressed` = **enfoncés cette image** (sauter, menus).
- `buttons_pressed` = `buttons` ET (PAS `buttons_prev`).

---

## Nombres 16 bits, négatifs et virgule fixe

**Virgule fixe 8.8** : octet haut = pixels, octet bas = 256es de pixel.

| Hexa | Valeur | | Hexa | Valeur |
|------|--------|-|------|--------|
| `$0100` | 1 | | `$FF00` | −1 |
| `$0080` | 0,5 | | `$FF80` | −0,5 |
| `$0040` | 0,25 | | `$FE80` | −1,5 |
| `$0020` | 0,125 | | `$FC00` | −4 |
| `$0180` | 1,5 | | `$FB80` | −4,5 |

- **Négatif** (complément à 2) : `-X` = `$10000 - X`. Le bit 7 de l'octet haut est le signe : `bmi` (négatif) / `bpl` (positif ou nul).
- Ajouter un négatif = soustraire. On fait toujours `position + vitesse`.
- La comparaison 16 bits (motif plus bas) ne marche qu'entre nombres **de même signe**.

---

## Instructions du 6502

Les drapeaux : **N** (négatif = bit 7), **Z** (zéro), **C** (retenue), **V** (débordement signé).

### Charger et ranger

| Instr. | Effet | Drapeaux |
|--------|-------|----------|
| `lda` `ldx` `ldy` | A / X / Y ← valeur | N Z |
| `sta` `stx` `sty` | mémoire ← A / X / Y | aucun |
| `tax` `tay` `txa` `tya` | copie entre registres | N Z |
| `txs` `tsx` | X ↔ pointeur de pile | (`tsx` : N Z) |

### Calculer

| Instr. | Effet | Drapeaux |
|--------|-------|----------|
| `clc` puis `adc` | A ← A + valeur + C | N Z C V |
| `sec` puis `sbc` | A ← A − valeur − (1 − C) | N Z C V |
| `inc` `dec` | mémoire + 1 / − 1 | N Z |
| `inx` `iny` `dex` `dey` | X / Y + 1 / − 1 | N Z |
| `and` | A ← A ET valeur (garde des bits) | N Z |
| `ora` | A ← A OU valeur (allume des bits) | N Z |
| `eor` | A ← A OU-exclusif valeur (inverse des bits) | N Z |
| `asl` | décale à gauche (× 2), bit 7 → C | N Z C |
| `lsr` | décale à droite (÷ 2), bit 0 → C | N Z C |
| `rol` `ror` | rotation à travers C | N Z C |

### Comparer et tester

| Instr. | Effet | Drapeaux |
|--------|-------|----------|
| `cmp` `cpx` `cpy` | compare A / X / Y à une valeur (sans la modifier) | N Z C |
| `bit` | N ← bit 7, V ← bit 6 de la mémoire ; Z ← (A ET mémoire) = 0 | N V Z |

Après `cmp valeur` : **Z = 1** si A = valeur ; **C = 1** si A ≥ valeur ; **C = 0** si A < valeur.

### Sauter

| Instr. | Saute si… |
|--------|-----------|
| `beq` / `bne` | Z = 1 (égal, zéro) / Z = 0 (différent) |
| `bcs` / `bcc` | C = 1 (≥) / C = 0 (<) |
| `bmi` / `bpl` | N = 1 (bit 7 à 1) / N = 0 |
| `bvs` / `bvc` | V = 1 / V = 0 |
| `jmp` | toujours |
| `jsr` / `rts` | appel de sous-routine / retour |
| `rti` | retour d'interruption (fin de NMI) |

Les branchements (`beq`, `bne`…) ne peuvent sauter qu'à environ 128 octets. Si ca65 dit `Range error`, remplace par la condition inverse + `jmp`.

### Pile et système

| Instr. | Effet |
|--------|-------|
| `pha` / `pla` | empile A / dépile dans A (`pla` modifie N Z) |
| `php` / `plp` | empile / dépile les drapeaux |
| `sei` / `cli` | interdit / autorise les IRQ |
| `cld` | coupe le mode décimal |
| `nop` | ne fait rien |

---

## Modes d'adressage

| Écriture | Nom | Lit… | Chapitre |
|----------|-----|------|----------|
| `lda #$10` | immédiat | la valeur `$10` | 1 |
| `lda $10` | page zéro | la case `$0010` | 2 |
| `lda $2002` | absolu | la case `$2002` | 1 |
| `lda table, x` | indexé X | la case `table + X` | 2 |
| `lda table, y` | indexé Y | la case `table + Y` | 3 |
| `lda (ptr), y` | indirect indexé | la case (adresse rangée dans `ptr`) + Y | 3 |
| `lsr a` | accumulateur | agit sur A lui-même | 0 |

---

## Motifs de code

Les petits blocs qui reviennent tout le temps, dans l'ordre où ils apparaissent dans le tuto.

### Attendre le vblank *(ch. 1, pendant le Reset)*
```asm
@wait:
    bit PPUSTATUS
    bpl @wait
```

### Écrire au PPU *(ch. 1)*
```asm
    bit PPUSTATUS
    lda #>ADRESSE
    sta PPUADDR
    lda #<ADRESSE
    sta PPUADDR
    lda #VALEUR
    sta PPUDATA         ; on peut enchaîner : l'adresse avance toute seule
```

### Boucle de 256 *(ch. 2)*
```asm
    ldx #0
@loop:
    sta destination, x
    inx
    bne @loop
```

### Attendre la NMI *(ch. 2, dans la boucle principale)*
```asm
    lda frame_count
@wait:
    cmp frame_count
    beq @wait
```

### Remettre le scroll *(ch. 2, à la fin de la NMI)*
```asm
    bit PPUSTATUS
    lda #0
    sta PPUSCROLL
    sta PPUSCROLL
    lda #PPUCTRL_GAME
    sta PPUCTRL
```

### Compte à rebours *(ch. 2)*
```asm
    dec timer
    bne @pas_encore
    lda #DELAI
    sta timer
    ; ... action ...
@pas_encore:
```

### Modulo d'une puissance de 2 *(ch. 2)*
```asm
    and #%00000111      ; reste entre 0 et 7  (%00001111 : 0-15, etc.)
```

### Lire la case X d'une table *(ch. 2)*
```asm
    ldx numero
    lda table, x
```

### Toutes les N images *(ch. 2, N = puissance de 2)*
```asm
    lda frame_count
    and #%00001000      ; bit 3 : alterne toutes les 8 images
    beq @cas_0
    ; ... cas 1 ...
```

### Copier N octets d'une table *(ch. 3)*
```asm
    ldx #0
@loop:
    lda table, x
    sta destination
    inx
    cpx #N
    bne @loop
```

### Répéter N fois, en descendant *(ch. 3)*
```asm
    ldx #N
@loop:
    ; ...
    dex
    bne @loop
```

### Parcourir une chaîne terminée par 0 *(ch. 3)*
```asm
    ldx #0
@loop:
    lda texte, x
    beq @fin
    ; ... utiliser A ...
    inx
    jmp @loop
@fin:
```

### Charger un pointeur *(ch. 3)*
```asm
    lda #<etiquette
    sta ptr
    lda #>etiquette
    sta ptr + 1
```

### Sauver / restaurer les registres *(ch. 2, NMI)*
```asm
    pha             ; au début
    txa
    pha
    tya
    pha
    ; ...
    pla             ; à la fin, dans l'ordre inverse
    tay
    pla
    tax
    pla
```

### Écrire un sprite *(ch. 4)*
```asm
    lda #Y - 1
    sta oam + N*4 + 0
    lda #TUILE
    sta oam + N*4 + 1
    lda #ATTRIBUTS
    sta oam + N*4 + 2
    lda #X
    sta oam + N*4 + 3
```

### Addition / soustraction 8 bits *(ch. 4)*
```asm
    clc             ;        sec
    adc #valeur     ;        sbc #valeur
```

### Animation par table *(ch. 4)*
```asm
    lda frame_count
    lsr a           ; autant de lsr que nécessaire pour ralentir
    lsr a
    lsr a
    and #%00000111  ; taille de la table - 1 (puissance de 2)
    tax
    lda table, x
```

### Tester un bouton *(ch. 5)*
```asm
    lda buttons             ; (ou buttons_pressed)
    and #BTN_xxx
    beq @pas_appuye
    ; ... action ...
@pas_appuye:
```

### Bascule (va-et-vient) *(ch. 5)*
```asm
    lda variable
    eor #%00000010  ; le ou les bits à inverser
    sta variable
```

### Si / sinon *(ch. 5)*
```asm
    lda condition
    bne @cas_2
    ; ... cas 1 ...
    jmp @suite
@cas_2:
    ; ... cas 2 ...
@suite:
```

### Limiter une valeur *(ch. 5)*
```asm
    cmp #MAX + 1    ; trop grand ?
    bcc @ok         ; non (A <= MAX)
    lda #MAX        ; oui : on plafonne
@ok:
```

### Sauvegarder un registre dans une variable *(ch. 6)*
```asm
    stx tmp0        ; met X de côté
    ; ... X est modifié ...
    ldx tmp0        ; récupère X
```

### Tables en colonnes *(ch. 6)*
```asm
    ldy numero          ; numéro de l'objet (métatuile, ennemi…)
    lda table_info1, y  ; son information n°1
    lda table_info2, y  ; son information n°2
```

### Assembler un octet morceau par morceau *(ch. 6)*
```asm
    lda morceau_haut
    asl a           ; autant de asl que de bits à libérer
    asl a
    ora morceau_bas
```

### Addition 16 bits *(ch. 7)*
```asm
    clc
    lda a_lo
    adc b_lo        ; (ou #<CONSTANTE)
    sta a_lo
    lda a_hi
    adc b_hi        ; (ou #>CONSTANTE)
    sta a_hi
```

### Soustraction 16 bits *(ch. 7)*
```asm
    sec
    lda a_lo
    sbc b_lo
    sta a_lo
    lda a_hi
    sbc b_hi
    sta a_hi
```

### Comparaison 16 bits *(ch. 7)*
```asm
    lda a_lo
    cmp #<N
    lda a_hi
    sbc #>N
    bcc @plus_petit ; C = 0 : a < N  (C = 1 : a >= N)
```

### Un 16 bits vaut-il zéro ? *(ch. 7)*
```asm
    lda valeur_hi
    ora valeur_lo
    beq @zero
```

---

## Couleurs utiles

| Code | Couleur | | Code | Couleur |
|------|---------|-|------|---------|
| `$0F` | noir | | `$16` | rouge |
| `$00` | gris foncé | | `$27` | orange |
| `$10` | gris clair | | `$28` / `$38` | jaune / jaune pâle |
| `$30` | blanc | | `$1A` / `$2A` | vert / vert clair |
| `$21` | bleu ciel | | `$12` / `$11` | bleu |
| `$31` | bleu très clair | | `$24` | rose |
| `$17` / `$07` | brun / brun foncé | | `$36` | peau |

**Jamais `$0D`** (fait décrocher certaines télés). Le nuancier complet : [palette NES](https://www.nesdev.org/wiki/PPU_palettes).

Dans une palette, la couleur 0 est **toujours** la couleur de fond universelle (et transparente pour les sprites).

---

## Directives ca65

| Directive | Rôle |
|-----------|------|
| `.segment "NOM"` | la suite va dans ce segment (voir `nes.cfg`) |
| `.byte 1, $20, "ABC"` | écrit des octets |
| `.word adresse` | écrit une valeur 16 bits (octet bas d'abord) |
| `.res n` | réserve n octets (variables, ou remplissage) |
| `.include "fichier"` | colle le contenu d'un fichier ici |
| `.proc Nom` … `.endproc` | procédure (ses `@étiquettes` restent locales) |
| `.macro NOM params` … `.endmacro` | définit une macro |
| `.enum Nom` … `.endenum` | numérote une liste de noms (0, 1, 2…) |
| `.linecont +` | autorise `\` en fin de ligne |

---

## Liens de référence

- [NesDev Wiki](https://www.nesdev.org/wiki/Nesdev_Wiki) : la référence NES.
  - [Registres du PPU](https://www.nesdev.org/wiki/PPU_registers)
  - [Palette](https://www.nesdev.org/wiki/PPU_palettes)
  - [Nametables](https://www.nesdev.org/wiki/PPU_nametables) / [Attributs](https://www.nesdev.org/wiki/PPU_attribute_tables) / [Tables de motifs](https://www.nesdev.org/wiki/PPU_pattern_tables)
  - [Code d'initialisation](https://www.nesdev.org/wiki/Init_code)
  - [Carte mémoire du CPU](https://www.nesdev.org/wiki/CPU_memory_map)
  - [Sprites (OAM)](https://www.nesdev.org/wiki/PPU_OAM)
  - [Manette](https://www.nesdev.org/wiki/Standard_controller)
- [Jeu d'instructions 6502](https://www.masswerk.at/6502/6502_instruction_set.html) : chaque instruction, ses modes, ses drapeaux.
- [Documentation de ca65](https://cc65.github.io/doc/ca65.html) et [de ld65](https://cc65.github.io/doc/ld65.html).

---

[⬅ Sommaire](README.md)
