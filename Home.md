# Installation de TeX Live + TeXiFy-IDEA/PyCharm

## Download TeX Live

Doc: https://www.tug.org/texlive/acquire-netinstall.html

Normalement, il suffit de cliquer sur le lien suivant (cf 1er § de la doc au-dessus):

https://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz

et l'archive sera téléchargée quelque part.

Ensuite, extraire l'archive:

```
mkdir -p ~/softs/install/texlive
cd ~/softs/install/texlive
tar xvzf ~/softs/downloads/install-tl-unx.tar.gz   # changer le directory où l'archive a été téléchargée
```

Ceci va créer un directory `install-tl-YYYYMMDD`

YYYY: année (par ex. 2022)
MM: mois (par ex. 03)
DD: jour (par ex. 17)

## Installation TeX Live

Doc: https://www.tug.org/texlive/quickinstall.html

Il faut lancer l'installeur (pour YYYYMMDD, voir au- dessus):

```
cd ~/softs/install/texlive/install-tl-YYYYMMDD
./install-tl -gui
```

Normalement, une fenêtre s'affiche, après la fenêtre initiale de sélection du miroir.

Il faut ensuite cliquer sur:

1. Advanced
1. Selections Scheme: .... Personnaliser
1. Choisir les collections comme indiqué sur le screenshot plus bas
1. Directories... TEXDIR... Change
1. Cliquer sur Prefix puis choisir le directory d'installation (`/home/toto/softs/install/texlive`) puis Ok
1. Portable setup: Toggle 
1. Désélectionner "Installer la documentation des macros et polices", ça gagne de la place
1. Install
1. Ça prend un certain temps. Une fois fini, Close

Screenshot de l'installeur de TeX Live après les changements ci-dessus:
![Screenshot de l'installeur de TeX Live après les changements ci-dessus](https://user-images.githubusercontent.com/42737333/168557995-e422e685-1ff1-4fc1-998a-34396b50807f.png)


ATTENTION: dans la sélection personnalisée, il faut cliquer sur le texte et pas sur le bouton. Pour vérifier que c'est ok, cliquer sur OK, puis recliquer sur Personnaliser, agrandir la fenêtre et vérifier élément par élément ceux qui sont sélectionnés ou pas, jusqu'à obtenir le screenshot ci dessous.

Screenshot de la sélection personnalisée:
![Screenshot de la sélection personnalisée](https://user-images.githubusercontent.com/42737333/168557374-9d552687-ab2f-45d0-843f-3035111fdcbb.png)

## Post-installation TeX Live

Doc: https://www.tug.org/texlive/quickinstall.html

Il faut mettre à jour le PATH; ajouter la ligne:

```
export PATH=$HOME/softs/install/texlive/texlive/2022/bin/x86_64-linux:$PATH
```
dans le fichier de démarrage du shell (`~/.zshrc` pour zsh, `~/.bash_aliases` pour bash).

Puis tester dans un nouveau terminal:
```
which pdflatex
```
ça doit afficher quelque chose comme:
```
/home/toto/softs/install/texlive/texlive/2022/bin/x86_64-linux/pdflatex
```

Ensuite, tester la compilation d'un document fourni avec TeX Live:
```
cd /var/tmp
pdflatex small2e
evince small2e.pdf
```
et un document doit s'afficher, avec 

    1 Simple Text
    words ....
    1.1 A Warning or Two
    If ...

## Installation de latexmk

Dans un terminal:

```
tlmgr install latexmk
```

(`tlmgr` est l'installeur de package de TeX Live).

puis vérifier:

```
which latexmk
```

ça doit afficher quelque chose comme:

```
/home/toto/softs/install/texlive/texlive/2022/bin/x86_64-linux/latexmk
```

Essayer:

```
latexmk --help
```

ça doit afficher quelque chose comme:

```
Latexmk 4.77: Automatic LaTeX document generation routine

Usage: latexmk [latexmk_options] [filename ...]
...
```

## Installation de PyCharm

C'est déjà installé

## Installation et test du plugin PyCharm pour LaTeX

Une fois PyCharm lancé, fermer tous les projets, aller dans l'onglet "Plugins" à gauche, chercher "TeXiFy' et cliquer sur installer pour "TeXiFy IDEA", puis redémarrer PyCharm.

Créer (ou gitcloner) un projet LaTeX.

Cliquer sur "Add Configuration", puis "Add new run configuration", sélectionner "LaTeX".

Dans le dialogue de création de la configuration:

1. Changer Name: pour mettre quelque chose de plus informatif que "untitled"
1. Sélectionner Compiler: Latexmk
1. Main file to compile: cliquer à droite sur le petit bouton dossier, choisir le fichier `main.tex` (ou un autre, ça dépendra).$
1. Custom compiler arguments: ajouter `-f`

Puis "OK"

![Configuration de compilation](https://user-images.githubusercontent.com/42737333/159232898-5a6154ba-d019-4135-b139-eb9cb6bd9d78.png)

On doit pouvoir ensuite compiler le `main.tex` généré quand on a créé le projet, en cliquant sur le bouton Run (le triangle vert). Ça devrait afficher le PDF généré.

Ensuite, pour tester les accents et la bibliographie, ajouter dans le `main.tex`:

```
\usepackage{url}
\usepackage[french]{babel}
\usepackage[utf8]{inputenc}
```
et après le `\begin{document}`

```
Théorème de Mimi~\cite{mimi1}:
```

et ajouter dans le `main.bib`:

```
@misc{mimi1,
  author = "{Mimi}",
  title = "{Le théorème de Mimi}",
  howpublished = {\url{http://mimi.org/}}
}
```

Avant de compiler, il faut installer un package TeX Live supplémentaire. Dans un terminal:

```
tlmgr install babel-french
```

Ensuite, ça devrait se compiler et afficher le nouveau PDF.



