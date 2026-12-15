+++
title = "Notes de cours"
weight = 2
+++

# Théorie et pratique de Zig

## 1. Introduction
Zig est un langage de programmation polyvalent développé par Andrew Kelley qui a été conçu d'améliorer et de remplacer le langage **C**.  La raison pourquoi le langage est développé est simplement parce que Andrew Kelley était insatisfait des autres langages, Go, Rust et C++.  C'est considéré comme un langage de niveau bas à cause de sa simplicité.  Zig est un langage qui est toujours jeune.  Selon le site officiel, au temps que j'écris les notes de cours, il est en version 0.17.

### 1.1. Caractéristiques de Zig
Voici les principales caractéristiques de Zig:
- **Aucun fonction caché**: Dans Zig, il y a aucun allocation de mémoire caché et aucun flux de contrôle caché.  C'est-à-dire que le code exécute qu'est-ce que tu as écrit.
- **`comptime`**: Éxecute le code pendant la compilation.  Il y a aucun macro ni de préprocessus.  Il permets aussi de vérifier les erreurs.
- **Gestion manuelle des mémoires**: Tu gères et crées toi-même les allocateurs de mémoires
- **Gestion d'erreurs** En Zig, les erreurs sont des valeurs et sont gérés avec `try` et `catch`.  Tu crées tes propres exceptions.
- **Compatibilité avec C**: Zig a accès directement aux bibliothèques C.  Il peut être utiliser comme un compilateur de C.

### 1.2. Utilisation de Zig
Comme avec C++, Zig st utilisé pour créer:
- Des systèmes d'exploitation
- Des moteurs de jeux vidéo
- Des navigateurs Web (avec navigateur minimaliste ou WebAssembly)
- Des logiciels embarqués

C'est aussi utilisé pour créer <u>des pilotes</u> et <u>des outils en ligne de commande</u>.
Un exemple d'un logiciel qui est codé avec Zig est *Ghostty*, un terminal open souurce.

## 2. Premier programme
Avant de commencer avec les notions, soyons un peu familier avec le langage.  Commencons avec un programme classique "Hello, World":
```Zig
const std = @import("std");

pub fn main() void {
    std.debug.print("Hello, World!\n", .{});
}
```
Nous allons utiliser VSCode pour faire du code Zig. Ce n'est pas nécessaire de créer un conteneur Docker.
- Installer l'extention <u>Zig Language</u> dans VSCode.  
- Après, dans un terminal VSCode, écrivez:
    ```powershell
    mkdir hello-world
    cd hello-world
    zig init
    ```
    Cela télécharge les fichiers nécessaires pour coder avec Zig
- Le terminal devrait afficher ceci:
![](../zig-download.png?width=40vw)
Grâce à `build.zig.zon`, l'extension peut gérer l'installation automatiquement
>[!info]
>Si une notification affiche qu'il faut installer ZLS, appuyer sur <u>Oui</u>

Après d'avoir copier le code et de l'exécuter, le terminal devrait montrer que Zig est en train de charger l'exécution et affiche le résultat
![](../code-execute.png?width=40vw)
>[!info]
>Vous n'êtes pas obligés d'écrire ce code au terminal.  Vous pouvez juste appuyer sur le bouton 'Exécuter le code' de VSCode

### Explication du code
```zig
const std = @import("std");
```
Cet instruction nous permet d'utiliser du code de la librairie standard.  On indique qu'on veut importer `std` et on mets cet importation en valeur pour utiliser ses fonctions.  On utilise <u>@</u>, car `import` est une fonction intégré du compilateur.

```zig
pub fn main() void {
    std.debug.print("Hello, World!\n", .{});
}
```
Le point d'entrée pour Zig s'appelle `main` comme dans C++. Il utilise `{}` pour délimiter les blocs de code et `;` pour signaler la fin d'une instruction.  Le mot-clé `fn` indique que le bloc de code est une fonction, alors que  `pub` indique que la fonction est publique

```zig
std.debug.print("Hello, World!\n", .{});
```
`print` est le flux de sortie de la librairie standard et fonctionne comme le `print` de Java ou Python.  Par contre, il faut avoir deux arguments pour que Zig puisse afficher *Hello, World!*

## 3. Notions de bases
Pour ce cours, nous allons juste voire 6 notions pour apprendre la base de Zig
### 3.1. Types

### 3.2. Opérateurs

### 3.3. Conditions

### 3.4. Boucles

### 3.5. Fonctions

### 3.6. Tableaux

## 4. Comparaison avec C++
Comme si c'est un langage lié à C, c'est normal qu'il est comparé avec d'autres langages de programmation de systèmes.  On ne va pas comparer à toutes les langues.  On va plutôt le comparer à une langue de programmation qu'on est familier dans ce cours le C++


## Sources
- Wikipédia: https://en.wikipedia.org/wiki/Zig_(programming_language)
- Site officiel de Zig: https://ziglang.org/intro/
- Site de guide: https://zig.guide/
- Dev.to: https://dev.to/arshtechpro/zig-the-honest-systems-language-you-have-been-ignoring-45ei
- Learning Zig - Karl Seguin: https://www.openmymind.net/learning_zig/language_overview_1/