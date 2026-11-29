# G5X FILM

**Simulations de pellicule directement dans le Canon PowerShot G5 X.**
Tu choisis ta pellicule sur une étagère, tu déclenches, et le JPEG sort déjà développé avec le rendu du film. Pas de retouche, pas d'appli, pas d'ordinateur.

[![Build G5X FILM](https://github.com/newmenfer-bit/g5x-film/actions/workflows/build.yml/badge.svg)](https://github.com/newmenfer-bit/g5x-film/actions/workflows/build.yml)

> ⚠️ **Projet expérimental.** Le firmware compile et le traitement est validé en simulation. Le comportement sur le boîtier réel est en cours de test (voir [Statut](#statut)).

---

## Sommaire

- [Ce que ça fait](#ce-que-ça-fait)
- [Compatibilité](#compatibilité)
- [Les 33 pellicules](#les-33-pellicules)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Comment ça marche](#comment-ça-marche)
- [Compiler soi-même](#compiler-soi-même)
- [Ce qui a été modifié par rapport à chdk-film](#ce-qui-a-été-modifié-par-rapport-à-chdk-film)
- [Tests réalisés](#tests-réalisés)
- [Statut](#statut)
- [Sécurité](#sécurité)
- [Crédits](#crédits)
- [Licence et marques](#licence-et-marques)

---

## Ce que ça fait

- **Rendu pellicule appliqué au JPEG du boîtier** : courbe de tonalité par canal, saturation, virage des ombres et des hautes lumières, grain, vignettage.
- **33 pellicules** rangées en 5 rayons : Couleur, Diapo, Noir & blanc, Cinéma, Créatif.
- **Interface « étagère »** plein écran : onglets par type de film, cartouches, nom de la pellicule en grand, pastilles ISO / PROCESS / GRAIN, heure et batterie.
- **Grain réglable** en un appui (auto, off, léger, moyen, fort).
- **RAW DNG optionnel**, enregistré *avant* l'application du look : le RAW reste neutre.
- **Journal des prises de vue** dans `CHDK/FILM.LOG` (quelle pellicule pour quelle photo).
- Pensé pour le **run and gun** : on choisit, on shoote, c'est fini.

---

## Compatibilité

| Boîtier | Firmware | Statut |
|---|---|---|
| Canon PowerShot **G5 X** (Mark I) | **1.01B** | Build fourni |
| Canon PowerShot G5 X (Mark I) | 1.00C, 1.01A, 1.01C, 1.01D, 1.01E, 1.10A | Possible : changer `PLATFORMSUB` dans le workflow (voir [Compiler soi-même](#compiler-soi-même)) |
| Canon PowerShot G5 X **Mark II** | — | ❌ Non compatible (pas de CHDK) |

Pour connaître la version de ton firmware, glisse une photo du boîtier dans l'outil ACID de CHDK, ou lis les métadonnées d'un fichier RAW (`Firmware Version 1.01`, révision 2 = **1.01B**).

---

## Les 33 pellicules

Ce sont des **interprétations artistiques** réglées à l'œil, pas des émulations mesurées sur des scans.

### Couleur

| Pellicule | Marque | ISO | Process | Grain par défaut | Rendu |
|---|---|---|---|---|---|
| Off (sans look) | Canon | - | - | — | Boîtier d'origine, sans look |
| Portra 400 | Kodak | 400 | C-41 | 3/10, fin | Peau douce, hautes lumières tendres |
| Ektar 100 | Kodak | 100 | C-41 | 1/10, fin | Couleurs franches, grain fin |
| Gold 200 | Kodak | 200 | C-41 | 3/10, fin | Hautes lumières dorées |
| Superia 400 | Fujifilm | 400 | C-41 | 4/10, fin | Ombres vertes, couleur du quotidien |
| Fuji Pro 400H | Fujifilm | 400 | C-41 | 3/10, fin | Pastel aérien, teinte cyan |
| Portra 800 | Kodak | 800 | C-41 | 6/10, gros | Chaude, dense, gros grain |
| Portra 160 | Kodak | 160 | C-41 | 2/10, fin | Pastel, peau douce, grain fin |
| UltraMax 400 | Kodak | 400 | C-41 | 4/10, moyen | Couleur chaude du quotidien |
| ColorPlus 200 | Kodak | 200 | C-41 | 4/10, moyen | Dominante jaune, nostalgique |
| Fuji C200 | Fujifilm | 200 | C-41 | 3/10, fin | Verts frais, contraste doux |
| Agfa Vista 200 | Agfa | 200 | C-41 | 3/10, fin | Rouges et bleus vifs |
| Natura 1600 | Fujifilm | 1600 | C-41 | 6/10, moyen | Couleur de nuit, douce |

### Diapo

| Pellicule | Marque | ISO | Process | Grain par défaut | Rendu |
|---|---|---|---|---|---|
| Velvia 50 | Fujifilm | 50 | E-6 | 1/10, fin | Diapo vive, contraste profond |
| Ektachrome E100 | Kodak | 100 | E-6 | 1/10, fin | Diapo propre, bleus froids |
| Kodachrome 64 | Kodak | 64 | K-14 | 2/10, fin | Rouges riches, contraste fort |

### Noir & blanc

| Pellicule | Marque | ISO | Process | Grain par défaut | Rendu |
|---|---|---|---|---|---|
| Tri-X 400 | Kodak | 400 | N&B | 6/10, moyen | N&B contrasté, grain classique |
| HP5 Plus | Ilford | 400 | N&B | 7/10, gros | N&B doux, gros grain |
| T-Max 100 | Kodak | 100 | N&B | 2/10, fin | N&B lisse et fin |
| Monopan 50 | Leica | 50 | N&B | 1/10, fin | N&B dense, noirs profonds |
| Acros 100 | Fujifilm | 100 | N&B | 1/10, fin | N&B fin, gris riches |
| Pan F Plus 50 | Ilford | 50 | N&B | aucun | N&B ultra fin, contraste |
| Delta 3200 | Ilford | 3200 | N&B | 9/10, gros | N&B de nuit, grain marque |

### Cinéma

| Pellicule | Marque | ISO | Process | Grain par défaut | Rendu |
|---|---|---|---|---|---|
| Cinestill 800T | Cinestill | 800 | C-41 | 6/10, moyen | Nuit, néons, ombres sarcelle |
| Vision3 50D | Kodak | 50 | ECN-2 | 1/10, fin | Cinéma jour, doux et neutre |
| Vision3 250D | Kodak | 250 | ECN-2 | 3/10, fin | Tons chauds, ombres froides |
| Vision3 500T | Kodak | 500 | ECN-2 | 4/10, moyen | Nuit et intérieurs, tungstène |
| CineStill 50D | Cinestill | 50 | C-41 | 1/10, fin | Cinéma jour propre, grain fin |

### Créatif

| Pellicule | Marque | ISO | Process | Grain par défaut | Rendu |
|---|---|---|---|---|---|
| Expired Lomo | Lomography | 100 | XPRO | 7/10, gros | Périmé, croisé, coins sombres |
| Polaroid | Polaroid | 640 | INST | 4/10, moyen | Instantané passé, ombres bleues |
| Last Summer Roll | chdk-film | 200 | C-41 | 4/10, fin | Été chaud, ombres verdies |
| Classic Neg DR400 | chdk-film | 400 | C-41 | 3/10, fin | Négatif riche, ombres vertes |
| Lomo 800 | Lomography | 800 | C-41 | 7/10, gros | Saturé, contrasté, gros grain |

---

## Installation

### 1. Télécharger

Va dans **[Releases](../../releases)** et télécharge le dernier `G5X_FILM.zip`.
Il contient `DISKBOOT.BIN` et le dossier `CHDK`.

### 2. Préparer la carte SD (une seule fois)

Sur le G5 X, CHDK **ne se charge pas** par le menu « Mise à jour du firmware ». Il faut une carte **bootable et verrouillée**.

1. Carte SD de **32 Go maximum**, formatée en **FAT32**. L'exFAT ne démarre pas.
2. Rendre la carte bootable : écrire le mot `BOOTDISK` à l'octet `0x1E0` du secteur de démarrage FAT32.
   - **Windows** : script PowerShell [`tools/BOOTDISK.ps1`](tools/BOOTDISK.ps1) (à lancer en administrateur : `& .\BOOTDISK.ps1 -Lettre E`), ou EOScard, ou un éditeur hexadécimal (HxD).
   - **Linux / macOS** : `echo -n BOOTDISK | dd bs=1 count=8 seek=480 of=/dev/<partition-de-la-carte>`.
3. Copier `DISKBOOT.BIN` et le dossier `CHDK` **à la racine** de la carte.
4. Pousser le curseur de la carte sur **LOCK**.

### 3. Démarrer

Allume le G5 X normalement : le logo CHDK apparaît une seconde. Le verrou de la carte est contourné par CHDK, et les photos s'enregistrent normalement.

---

## Utilisation

1. Molette sur **P** : en mode Auto, Canon ignore My Colors, utilisé par les pellicules noir et blanc.
2. Appuie sur **CONNECT** (le bouton wifi sur le côté) : l'étagère s'ouvre.

| Touche | Action |
|---|---|
| ◄ ► | Pellicule précédente / suivante |
| ▲ ▼ | Rayon précédent / suivant (Couleur, Diapo, N&B, Cinéma, Créatif) |
| SET | Grain : auto → off → léger → moyen → fort |
| DISP | RAW : off / DNG |
| CONNECT | Fermer l'étagère et revenir à la prise de vue |

3. Déclenche. **L'écran reste noir pendant le développement** et un voyant clignote. Compte environ **10 à 20 secondes par photo** (traitement de 20 millions de pixels par le processeur du boîtier). La rafale n'est pas le but.
4. Le JPEG sort avec le rendu de la pellicule.

Conseils :
- **Cinestill 800T** et **Vision3 500T** sont des pellicules tungstène : règle la balance des blancs du boîtier sur *Tungstène* pour retrouver leur dominante bleue de nuit.
- Les pellicules **Portra** aiment être un peu surexposées : +1/3 à +2/3 IL.

---

## Comment ça marche

CHDK n'a pas d'encodeur JPEG. Le rendu est donc appliqué **à l'image brute du capteur**, juste avant que le processeur Canon la développe en JPEG :

```
capteur ──► image brute (14 bits) ──► point d'accroche RAW de CHDK ──────────────► chaîne Canon ──► JPEG
                                      1. sauvegarde DNG (intacte, optionnelle)        dématriçage,
                                      2. film_apply()  (core/film.c)                   balance des blancs,
                                                                                       netteté, compression
```

Pour chaque quadruplet de photosites (motif de Bayer RGGB) :

1. **Balance des blancs** estimée en « monde gris » sur une grille clairsemée.
2. **Vignettage** séparable, propre à chaque pellicule.
3. **Saturation** : rapprochement ou éloignement de la luminance.
4. **Grain** : bruit xorshift, trois tailles, intensité qui dépend du ton.
5. **Courbes de tonalité** R, V, B par tables de correspondance : courbe en S, noirs relevés, blancs adoucis, virage partiel.
6. Retour au format capteur : balance inversée, niveau de noir restauré, ré-empaquetage.

Tout est en **arithmétique entière** (virgule fixe Q12), sans virgule flottante.

---

## Compiler soi-même

### Avec GitHub Actions (aucune installation)

Le workflow [`.github/workflows/build.yml`](.github/workflows/build.yml) :

1. installe `gcc-arm-none-eabi` sur un serveur Ubuntu 22.04 ;
2. clone [bachp1/chdk-film-portsx240hs](https://github.com/bachp1/chdk-film-portsx240hs) au commit `9fbea90` ;
3. applique le correctif G5X (intégré au workflow, identique à [`tools/g5x_film.patch`](tools/g5x_film.patch)) ;
4. compile `make PLATFORM=g5x PLATFORMSUB=101b DISABLE_GCC_VERSION_CHECK=1 fir` ;
5. publie `G5X_FILM.zip` dans **Releases** (et en artifact).

Chaque modification du workflow relance une compilation. Pour un autre firmware du G5 X, remplace `101b` par ta version (`101a`, `101c`…).

### En local (Linux ou WSL)

```bash
sudo apt-get install -y git make gcc-arm-none-eabi
git clone https://github.com/bachp1/chdk-film-portsx240hs chdk && cd chdk
git checkout 9fbea90028e03e464169263dc06e7bc629a75711
git apply /chemin/vers/tools/g5x_film.patch
mkdir -p bin
make PLATFORM=g5x PLATFORMSUB=101b DISABLE_GCC_VERSION_CHECK=1 fir
# résultat : bin/DISKBOOT.BIN + dossier CHDK/
```

---

## Ce qui a été modifié par rapport à chdk-film

| Modification | Détail |
|---|---|
| **RAW 14 bits** | Le G5 X (DIGIC 6) enregistre 8 photosites sur 14 octets, noir à 2047, blanc à 16383. Ajout de `unpack8` / `pack8` 14 bits (même disposition que `core/raw.c`). Les valeurs sont traitées dans un domaine 12 bits (`>> 2`) pour que les tables de 4096 entrées couvrent toute la plage, puis réécrites (`<< 2`, plus un demi-pas). |
| **Géométrie G5 X** | Lue depuis la plateforme CHDK `g5x` : 5632 × 3710, zone active (96,18)–(5632,3710), motif RGGB. |
| **Interface étagère** | `film_picker_draw()` réécrit : plein écran, 5 rayons, cartouches dessinées (dessin original, aucun visuel de marque), pastilles ISO / PROCESS / GRAIN, heure, batterie, statut RAW. Navigation ▲▼ par rayon. |
| **Pellicules** | +15 : Portra 160, Monopan 50, Vision3 50D / 250D / 500T, CineStill 50D, UltraMax 400, ColorPlus 200, Fuji C200, Agfa Vista 200, Natura 1600, Lomo 800, Acros 100, Pan F Plus 50, Delta 3200. « Portra 800 v3 » renommée « Portra 800 ». |
| **Textes** | Descriptions des pellicules en français dans l'interface. |
| **My Colors** | Numéro de réglage du G5 X (propset 10 : `PROPCASE_MY_COLORS` = 195), pris en compte via les en-têtes CHDK. |

---

## Tests réalisés

| Test | Résultat |
|---|---|
| Encodage 14 bits comparé au code de référence de CHDK (`core/raw.c`), 200 000 groupes aléatoires | ✅ 0 erreur |
| Rendu 14 bits comparé au rendu 12 bits d'origine, simulateur PC sur une image RAW synthétique | ✅ Écart moyen max 0,26 / 255 |
| Les 33 pellicules sur une trame G5X simulée | ✅ |
| Vérification de syntaxe avec les vrais en-têtes CHDK du G5 X | ✅ |
| Compilation ARM (GitHub Actions) | ✅ |
| **Sur le boîtier réel** | ⏳ En cours |

---

## Statut

Points à confirmer sur le G5 X réel :

- [ ] Le JPEG est bien développé à partir de l'image modifiée (comportement du point d'accroche RAW sur DIGIC 6).
- [ ] Temps de développement par photo.
- [ ] Pellicules noir et blanc : réglage My Colors B/W (numéro 195, marqué « non testé » dans CHDK pour cette famille).
- [ ] Rendu des couleurs de l'interface (palette CHDK du G5 X).
- [ ] Réglage fin des pellicules sur de vraies photos.

Les retours et photos de test sont les bienvenus dans les [Issues](../../issues).

---

## Sécurité

- CHDK se charge **depuis la carte SD**. Le firmware Canon n'est **jamais modifié**.
- Le RAW (s'il est activé) est enregistré **avant** le traitement.
- En cas de blocage : retire la batterie, rallume. Pour retrouver un boîtier 100 % d'origine, il suffit de **déverrouiller la carte** ou d'en utiliser une autre.
- Projet amateur fourni **sans garantie**. Utilisation à tes risques.

---

## Crédits

- **[CHDK](https://chdk.fandom.com/wiki/CHDK)** (Canon Hack Development Kit) : la communauté qui rend tout ça possible. Le portage G5 X de CHDK et sa plateforme (`platform/g5x`) viennent de ses développeurs.
- **[chdk-film](https://github.com/chasedson/chdk-film)** par **chasedson** : le simulateur de pellicule d'origine pour le PowerShot A570 IS (traitement dans le point d'accroche RAW, courbes, grain, vignettage, sélecteur de film).
- **[chdk-film-portsx240hs](https://github.com/bachp1/chdk-film-portsx240hs)** par **bachp1** : le portage SX240 HS (RAW 12 bits, nouvelles pellicules), base de ce projet.
- **Portage G5 X, interface étagère et nouvelles pellicules** : Téo ([@newmenfer-bit](https://github.com/newmenfer-bit)), développé avec **[Claude Code](https://claude.com/claude-code)** (Anthropic).

---

## Licence et marques

- Ce projet est un dérivé de CHDK et de chdk-film, tous deux sous **GPL v2**. Il est donc distribué sous **GNU General Public License v2** (voir [`LICENSE`](LICENSE)). Le code source complet correspond au dépôt d'origine au commit `9fbea90` plus le correctif [`tools/g5x_film.patch`](tools/g5x_film.patch).
- Kodak, Portra, Ektar, Gold, UltraMax, ColorPlus, Tri-X, T-Max, Ektachrome, Kodachrome, Vision3, Fujifilm, Velvia, Superia, Acros, Natura, Ilford, HP5, Delta, Pan F, CineStill, Leica, Monopan, Agfa, Vista, Lomography, Polaroid et Canon sont des marques de leurs propriétaires respectifs.
- Ce projet n'est **ni affilié, ni approuvé, ni soutenu** par ces sociétés. Les noms servent uniquement à décrire l'inspiration de chaque rendu. Les cartouches de l'interface sont des dessins originaux qui ne reproduisent aucun emballage.
