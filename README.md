# Programmer la NES en assembleur
### Du premier écran allumé au jeu de plateforme

![Le jeu de plateforme qu'on va construire](images/00-but-final.png)

Bienvenue ! Ce tuto t'apprend à programmer la **NES** (la Nintendo de 1985) en **assembleur 6502**, avec les outils modernes **cc65** et **Mesen**.

Il a une philosophie bien précise :

- **On code tout de suite.** Pas trois chapitres de théorie sur le binaire avant de voir un pixel. Dès le chapitre 1, l'écran s'allume.
- **La théorie, juste ce qu'il faut.** Quand un concept apparaît, je te donne une ou deux phrases pour comprendre *ce que fait la ligne*, pas un cours. Si tu veux creuser, chaque chapitre se termine par une section **« Pour creuser »** avec les liens de référence, et il y a un **[aide-mémoire](annexe-aide-memoire.md)** à garder ouvert dans une fenêtre à côté.
- **On apprend en répétant.** Chaque chapitre finit par une section **« Répète-le »** : tu réécris le code de mémoire, jusqu'à ce que ça rentre. Les mêmes motifs reviennent de chapitre en chapitre, exprès.
- **Du concret.** Hello World, puis un vrai jeu de plateforme : un personnage, de la gravité, des sauts, des collisions, des pièces, du son.

---

## Sommaire

### Partie 1 : les bases

| # | Chapitre | Ce que tu obtiens à la fin |
|---|----------|----------------------------|
| 0 | [Introduction et outils](00-introduction.md) | Les outils installés, la NES survolée en 5 minutes |
| 1 | [Ta première ROM : un écran de couleur](01-premiere-rom.md) | Une ROM qui allume l'écran en bleu |
| 2 | [Le squelette : initialisation, NMI et boucle de jeu](02-squelette.md) | Le code de démarrage de TOUS tes futurs jeux, et des couleurs qui défilent |
| 3 | [Hello World : écrire du texte](03-hello-world.md) | Du texte à l'écran, avec ta propre police de caractères |

### Partie 2 : le jeu de plateforme

| # | Chapitre | Ce que tu obtiens à la fin |
|---|----------|----------------------------|
| 4 | [Un sprite à l'écran](04-sprite.md) | Un personnage 16x16 dessiné par-dessus le décor, et une pièce qui flotte |
| 5 | [La manette](05-manette.md) | Le personnage se déplace avec la croix, court, se retourne |
| 6 | [Dessiner un niveau avec des métatuiles](06-niveau.md) | Un décor complet : sol, briques, nuages |
| 7 | [La gravité et le saut](07-gravite.md) | Le personnage accélère, tombe et saute (virgule fixe 8.8) |
| 8 | Les collisions avec le décor *(à venir)* | Il marche sur les plateformes, se cogne aux murs |
| 9 | Animations et machine à états *(à venir)* | Il court, saute, se retourne |
| 10 | Pièces, score et premier son *(à venir)* | Un objet à ramasser, un score, un « bip » |

### Partie 3 : aller plus loin *(à venir)*

| # | Chapitre |
|---|----------|
| 11 | Le scrolling horizontal |
| 12 | Des ennemis |
| 13 | Écran titre, game over et états du jeu |
| 14 | Musique et effets sonores |
| 15 | Plus grand que 16 Ko : les mappers |

### Annexe

- [Aide-mémoire](annexe-aide-memoire.md) : hexadécimal, cartes mémoire, registres, instructions, motifs de code. **À garder ouvert à côté.**

---

## Organisation des fichiers

```
Tuto/
├── README.md                 <- tu es ici
├── 00-introduction.md        <- les chapitres
├── 01-premiere-rom.md
├── ...
├── annexe-aide-memoire.md
├── images/                   <- les captures d'écran
└── code/                     <- le code COMPLET et testé de chaque chapitre
    ├── 01-premiere-rom/
    ├── 02-squelette/
    ├── 03-hello-world/
    ├── 04-sprite/
    ├── 05-manette/
    ├── 06-niveau/
    └── 07-gravite/
```

Le dossier `code/` contient la **solution** de chaque chapitre. Elle compile et elle a été testée. Mais le but, c'est que **tu tapes le code toi-même** dans ton propre dossier : c'est en tapant qu'on retient. Utilise `code/` pour comparer quand ça ne marche pas.

## Le fil rouge

Le jeu final de la partie 2 est construit comme ton projet `nes_template` : même découpage en fichiers (`main.asm`, `nes.inc`, `ram.asm`, `player.asm`…), même style (**chaque ligne est commentée**). À la fin de la partie 2, tu auras réécrit ce template de A à Z, en comprenant chaque ligne.

Bon code !
