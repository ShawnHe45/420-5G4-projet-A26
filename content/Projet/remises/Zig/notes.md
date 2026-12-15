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
Comme avec C++, Zig est utilisé pour créer:
- Des systèmes d'exploitation
- Des moteurs de jeux vidéo
- Des navigateurs Web (avec navigateur minimaliste ou WebAssembly)
- Des logiciels embarqués

C'est aussi utilisé pour créer <u>des pilotes</u> et <u>des outils en ligne de commande</u>.
Un exemple d'un logiciel qui est codé avec Zig est *Ghostty*, un terminal open source.

## 2. Premier programme
Avant de commencer avec les notions, soyons un peu familier avec le langage.  Commencons avec un programme classique "Hello, World":
```Zig
const std = @import("std");

pub fn main() void {
    std.debug.print("Hello, World!\n", .{});
}
```
Nous allons utiliser VSCode pour faire du code Zig. Ce n'est pas nécessaire de créer un conteneur Docker.
- Installer l'extention <u>Zig Language</u> de *zigland* dans VSCode.  
- Créer un fichier .zig pour que VSCode puisse installer Zig
- VSCode vous demandera d'installer ZLS (Zig Language Server), appuyer sur oui
    ![](../notif.png)
- Après, dans un terminal VSCode, écrivez:
    ```powershell
    mkdir [nom du dossier]
    cd [nom du dossier]
    zig init
    ```
    `zig init` télécharge les fichiers nécessaires pour coder avec Zig
    >[!warning]Attention
    >Si vous ne pouvez pas faire la commande `zig init` dans le terminal, vous devrez redémarrer l'ordinateur pour que Zig puisse intégrer dans VSCode
- Le terminal devrait afficher ceci:
![](../zig-download.png?width=40vw)

Après d'avoir copier le code dans un nouveau fichier et de l'exécuter, le terminal devrait montrer que Zig est en train de charger l'exécution et affiche le résultat
![](../code-execute.png?width=40vw)
>[!info]
>Vous n'êtes pas obligés d'écrire ce code au terminal.  Vous pouvez juste appuyer sur le bouton 'Exécuter le code' de VSCode

>[!warning]Conflit avec Antivirus
>Alors que Zig est un outil légitime, il peut être signaler par les antivirus.  Pour éviter cela sans à désactiver votre antivirus, mettez le dossier `/zig`, trouvé dans `/AppData/Local`, dans la liste des exceptions et, si vous êtes dans Windows, désactiver le contrôle intelligent des applications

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
`print` est le flux de sortie de la librairie standard et fonctionne comme le `print` de Java ou Python.  Par contre, il faut avoir deux paramètres pour que Zig puisse afficher *Hello, World!*.  Le premier paramètre de print est qu'est-ce qui va afficher dans le terminal.  C'est la formation de texte de print.  Le deuxième paramètre, `.{}`, te permets de mettre les variables dans l'affichage du print.  Une fois que vous avez mis ta variable dans le deuxième paramètre, tu peux la mettre le premier argument à l'aide des `{}` et des caractères qui indiquent le type de la variable, par exemple `s` pour String et `d` pour les décimals.  
Exemple
```zig
var x: i16 = 5
std.debug.print("Le chiffre du jour est: {d}", .{x})
```
Ce code devrait sortir
```
Le chiffre du jour est: 5
```
C'est possible de mettre plusieurs variables dans le deuxième paramètre et d'avoir le même type dans le premier.  Il affiche les variables selon l'ordre.  Par exemple dans 
```zig
std.debug.print("Mes lettres préférés: {c} et {c}", .{x, y})
```
Le code va afficher `x` dans le premier `{c}` et `y` dans le deuxième.<br>
La raison pourquoi `print` est dans `std.debug` est que Zig utilise les expressions dans `print` pour comprendre mieux comment votre programme fonctionne.

## 3. Notions de bases
Pour ce cours, nous allons juste voire 6 notions pour apprendre la base de Zig
### 3.1. Types et valeurs
Zig utilise aussi les types de base, mais un peu compliqué.  Par exemple, au lieu de généraliser les entiers en un seul type, Zig les sépares en plusieurs types selon sa longeur.

|Type de donnée|Utilisation|Équivalent en C|
|---|---|---|
|préfix `u`|type non signé|`unsigned`|
|`i8`|Entier en 8 bits|`int8_t`|
|`i16`|Entier en 16 bits|`int`|
|`i32`|Entier en 32 bits|`int32_t`|
|`f16`|Nombre à virgule flottante en 16 bits|`_Float16`|
|`f32`|Nombre à virgule flottante en 32 bits|`float`|
|`f64`|Nombre à virgule flottante en 64 bits|`double`|

Si on veux utiliser les types plus familier, comme char et long, il faut mettre un préfixe `c_` avant le nom du type.  Cela appelle la bibliothèque de C pour obtenir le type de donnée.
|Type de donnée|Utilisation|Équivalent en C|
|---|---|---|
|`c_char`|Caractère unique de C|`char`|
|`c_long`|Grand entier signé de C|`long`|
|`c_short`|

Bien sûr, il utilise aussi les types bool et void.
|Type de donnée|Utilisation|
|---|---|
|`bool`|Retourne `true` ou `false`|
|`void`|Indique qu'il y a aucun valeur à retourner|

Pour déclarer un type, au lieu de le mettre en avant de la

Chaque variable que tu crées en Zig doit être obligatoirement initiée
|Valeur|Description|
|---|---|
|`null`|retourne en type `null`|
|`undefined`|laisser en valeur non définit|

### 3.2. Opérateurs

### 3.3. Conditions
#### if

#### if else

#### switch

### 3.4. Boucles
#### while

#### for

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
- Debugging Zig applications: https://pedropark99.github.io/zig-book/Chapters/02-debugging.html