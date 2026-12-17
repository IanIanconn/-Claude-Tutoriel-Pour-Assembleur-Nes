# Chapitre 0 : Introduction et outils

> **Dans ce chapitre :** on installe les outils, on survole la NES en 5 minutes, et on voit les quelques notations à connaître pour lire de l'assembleur. Pas de code encore : c'est le seul chapitre comme ça, promis.

[⬅ Sommaire](README.md) | [Chapitre 1 ➡](01-premiere-rom.md)

---

## 0.1 Ce qu'on va construire

Voici le but de la partie 2 de ce tuto :

![Le jeu de plateforme final](images/00-but-final.png)

Un personnage qui court, saute avec une vraie gravité, se pose sur des plateformes, se cogne aux murs, et ramasse une pièce qui fait « bip ». Tout ça en assembleur, dans une ROM de 24 Ko qui tourne sur une vraie NES.

Pour y arriver, on va d'abord passer par trois étapes courtes :

1. **Allumer l'écran** (chapitre 1) : le programme le plus petit possible.
2. **Le squelette** (chapitre 2) : le code de démarrage que tu recopieras dans tous tes jeux.
3. **Hello World** (chapitre 3) : afficher du texte, et comprendre comment la NES dessine son décor.

---

## 0.2 Les outils

Tu as besoin de trois choses. Bonne nouvelle : sur ta machine, les deux premières sont déjà installées.

### cc65 : l'assembleur

[cc65](https://cc65.github.io/) est une suite d'outils pour les machines à base de 6502. On n'utilise que deux de ses programmes :

| Programme | Rôle | Il prend | Il produit |
|-----------|------|----------|------------|
| `ca65` | l'**assembleur** : traduit ton texte en code machine | `main.asm` | `main.o` |
| `ld65` | le **linker** : range ce code machine au bon endroit dans la cartouche | `main.o` + `nes.cfg` | `game.nes` |

Chez toi, ils sont dans `C:\cc65\bin`. Pour vérifier qu'ils sont accessibles, ouvre un terminal et tape :

```powershell
ca65 --version
```

Tu dois voir quelque chose comme `ca65 V2.19`. Si Windows dit « commande introuvable », il faut ajouter `C:\cc65\bin` à la variable d'environnement `PATH`.

### Mesen : l'émulateur

[Mesen](https://www.mesen.ca/) est l'émulateur NES le plus précis, et surtout il a un **débogueur** génial (on s'en servira plus tard pour voir la mémoire, les tuiles et les palettes en direct). Chez toi, il est dans `E:\Mesen_2.1.1\Mesen.exe`.

> **Note :** au tout premier lancement, Mesen te pose quelques questions de configuration (où ranger ses fichiers, etc.). Lance-le une fois à la main pour faire ce réglage avant de commencer le chapitre 1.

### Un éditeur de texte

N'importe lequel. **VS Code** est un bon choix : cherche « ca65 » dans ses extensions pour avoir la coloration syntaxique de l'assembleur.

---

## 0.3 La NES en 5 minutes

Tu n'as pas besoin de connaître l'électronique de la NES pour programmer dessus. Il te faut juste une image mentale. La voici :

```
  ┌────────────────────────── LA CONSOLE ──────────────────────────┐
  │                                                                │
  │   ┌──────────┐        ┌───────────┐        ┌──────────────┐    │
  │   │   CPU    │◄──────►│ RAM 2 Ko  │        │     PPU      │    │
  │   │  (6502)  │        │ variables │        │ (graphismes) │───────► TÉLÉ
  │   │ exécute  │        └───────────┘        │ dessine      │    │
  │   │ ton code │◄───────────────────────────►│ l'image      │    │
  │   └────┬─────┘   registres $2000-$2007     └──────┬───────┘    │
  │        │                                          │            │
  │        │  APU (son) + manettes : $4000-$4017      │            │
  │        │                                          │            │
  └────────┼──────────────────────────────────────────┼────────────┘
           │                                          │
  ┌────────┴────────────── LA CARTOUCHE ──────────────┴────────────┐
  │   PRG-ROM : ton CODE                CHR-ROM : tes DESSINS      │
  │   (lue par le CPU)                  (tuiles 8x8, lues par PPU) │
  └────────────────────────────────────────────────────────────────┘
```

En une phrase chacun :

- **Le CPU** (un 6502) exécute ton programme, une instruction après l'autre.
- **La RAM** (2 Ko, oui, 2048 octets) contient tes variables : position du joueur, score, etc.
- **Le PPU** est la puce graphique. Elle dessine l'image 60 fois par seconde. Le CPU ne dessine **jamais** directement : il **donne des ordres** au PPU en écrivant dans ses registres.
- **L'APU** fait le son. Les **manettes** se lisent à une adresse.
- **La cartouche** contient ton code (**PRG-ROM**) et tes dessins (**CHR-ROM**).

### Tout est une adresse

C'est LE concept à retenir : pour le CPU, **tout est une adresse mémoire**. Écrire dans la RAM, parler au PPU, lire la manette : c'est toujours « lire ou écrire un octet à une adresse ».

| Adresses | Ce qu'il y a |
|----------|--------------|
| `$0000-$07FF` | La RAM (2 Ko) |
| `$2000-$2007` | Les registres du PPU |
| `$4000-$4017` | Le son (APU) et les manettes |
| `$8000-$FFFF` | Ta cartouche (ton code) |

Par exemple, écrire un octet à l'adresse `$2001`, ce n'est pas ranger une valeur en mémoire : c'est dire au PPU « allume l'écran ». Tu verras ça dès le chapitre 1.

> La carte complète est dans l'[aide-mémoire](annexe-aide-memoire.md#cartes-mémoire). Pas besoin de l'apprendre.

---

## 0.4 Les notations à savoir lire

L'assembleur ca65 utilise quelques symboles. Tu vas les voir sur chaque ligne, alors voici le minimum :

| Notation | Signification | Exemple |
|----------|---------------|---------|
| `$` | nombre en **hexadécimal** | `$2001`, `$FF` |
| `%` | nombre en **binaire** | `%00001000` |
| sans rien | nombre en **décimal** | `32`, `255` |
| `#` | « **la valeur** » (et pas l'adresse) | `lda #5` = mets 5 dans A |
| sans `#` | « **ce qu'il y a à l'adresse** » | `lda 5` = lis l'octet rangé en `$0005` |
| `<` | octet **bas** d'une adresse | `<$3F00` = `$00` |
| `>` | octet **haut** d'une adresse | `>$3F00` = `$3F` |
| `;` | début d'un **commentaire** | `; ceci est ignoré` |

> **Le piège n°1 du débutant :** oublier le `#`. `lda #$20` met la valeur `$20` dans A. `lda $20` va lire ce qu'il y a dans la case mémoire `$20`. Les deux sont valides, l'assembleur ne te préviendra pas. Si un jour ton programme fait n'importe quoi, cherche d'abord un `#` manquant.

**Hexadécimal et binaire :** pas besoin de savoir convertir de tête. La **calculatrice de Windows** en mode « Programmeur » le fait pour toi. Retiens juste qu'un octet va de `0` à `255`, soit de `$00` à `$FF`, soit de `%00000000` à `%11111111`. En binaire, on numérote les bits de droite à gauche, de 0 à 7 :

```
  %  0 0 0 0 1 0 0 0
     │ │ │ │ │ │ │ └── bit 0
     │ │ │ │ └──────── bit 3  (allumé ici)
     └──────────────── bit 7
```

Les registres du matériel fonctionnent souvent comme ça : **chaque bit est un interrupteur**. Par exemple, le bit 3 de `PPUMASK` allume l'affichage du décor.

---

## 0.5 Le CPU : 3 registres et quelques drapeaux

Le 6502 a très peu de « variables internes ». On les appelle des **registres** :

| Registre | Taille | Usage |
|----------|--------|-------|
| **A** (accumulateur) | 1 octet | Le registre de travail : calculs, transferts |
| **X** | 1 octet | Compteur de boucle, index dans un tableau |
| **Y** | 1 octet | Pareil que X |

Et quelques **drapeaux**, des bits mis à jour automatiquement après les instructions :

| Drapeau | Vaut 1 quand… | Testé par |
|---------|---------------|-----------|
| **Z** (zéro) | le résultat vaut 0 | `beq` (saute si = 0), `bne` (saute si ≠ 0) |
| **N** (négatif) | le bit 7 du résultat vaut 1 | `bmi` (saute si N = 1), `bpl` (saute si N = 0) |
| **C** (retenue, *carry*) | une addition déborde, ou après `cmp` si A ≥ valeur | `bcs` (saute si C = 1), `bcc` (saute si C = 0) |

C'est tout. Avec ça, tu peux tout écrire.

---

## 0.6 Les instructions que tu vas taper 1000 fois

Le 6502 a 56 instructions. Une vingtaine suffisent pour 95 % du code d'un jeu. **Ne les apprends pas** : tu vas les retenir à force de les taper. Ce tableau est juste là pour que tu puisses y revenir.

| Instruction | Ce qu'elle fait | Exemple |
|-------------|-----------------|---------|
| `lda` / `ldx` / `ldy` | **charge** une valeur dans A / X / Y | `lda #$3F` |
| `sta` / `stx` / `sty` | **range** A / X / Y à une adresse | `sta $2006` |
| `inx` / `iny` / `inc` | ajoute 1 (à X / à Y / à une case mémoire) | `inc score` |
| `dex` / `dey` / `dec` | retire 1 | `dex` |
| `cmp` / `cpx` / `cpy` | **compare** A / X / Y à une valeur (prépare un saut) | `cpx #32` |
| `beq` / `bne` | saute si égal / si différent | `bne @loop` |
| `bcc` / `bcs` | saute si plus petit / si plus grand ou égal (après `cmp`) | `bcs @trop_grand` |
| `bpl` / `bmi` | saute si positif / si négatif (bit 7) | `bpl @vblank` |
| `jmp` | saute, sans condition | `jmp MainLoop` |
| `jsr` / `rts` | appelle une sous-routine / en revient | `jsr LoadPalettes` |
| `clc` + `adc` | addition (toujours `clc` avant) | `clc` puis `adc #8` |
| `sec` + `sbc` | soustraction (toujours `sec` avant) | `sec` puis `sbc #1` |
| `and` / `ora` / `eor` | opérations bit à bit (masquer / allumer / inverser des bits) | `and #%00000111` |
| `asl` / `lsr` | décale les bits (× 2 / ÷ 2) | `lsr a` |
| `tax` / `txa` / `tay` / `tya` | copie un registre dans un autre | `tax` |

---

## 0.7 Comment lire ce tuto

- **Chaque ligne de code est commentée**, comme dans ton `nes_template`. Les commentaires sont là pour toi : quand tu retapes le code, tu peux les écrire avec tes propres mots.
- Les encadrés **« Pour creuser »** pointent vers la documentation de référence (surtout le [wiki NesDev](https://www.nesdev.org/wiki/Nesdev_Wiki)). Ils sont **facultatifs**.
- La section **« Répète-le »** à la fin de chaque chapitre, elle, ne l'est pas ! C'est là que ça rentre.
- Quand un nouveau **motif de code** apparaît (un petit bloc de 3 à 6 lignes qui revient tout le temps), je le signale. Il y en a une dizaine en tout, et ils sont tous rassemblés dans l'[aide-mémoire](annexe-aide-memoire.md#motifs-de-code).

---

## Pour creuser *(facultatif)*

- [NesDev Wiki](https://www.nesdev.org/wiki/Nesdev_Wiki) : LA référence de la programmation NES.
- [Le jeu d'instructions 6502](https://www.masswerk.at/6502/6502_instruction_set.html) : chaque instruction en détail, avec les drapeaux qu'elle modifie.
- [Documentation de ca65](https://cc65.github.io/doc/ca65.html) : toutes les directives (`.byte`, `.proc`, `.macro`…).

---

[⬅ Sommaire](README.md) | [Chapitre 1 : Ta première ROM ➡](01-premiere-rom.md)
