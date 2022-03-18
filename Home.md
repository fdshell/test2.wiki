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

Ceci va créer un directory `install-tl-20220317`

## Installation TeX Live

Doc: https://www.tug.org/texlive/quickinstall.html

Il faut lancer l'installeur:

```
cd ~/softs/install/texlive/install-tl-20220318
./install-tl -gui
```

Normalement, une fenêtre s'affiche, après la fenêtre initiale de sélection du miroir.

Il faut ensuite cliquer sur:

1. Advanced
1. Selections Scheme: .... Change
1. basic scheme (plain and latex) puis Ok
1. Directories... TEXDIR... Change
1. Browse puis choisir le directory d'installation (`/home/toto/softs/install/texlive`) puis Ok
1. Portable setup: Toggle 
1. Install
1. Ça prend un certain temps. Une fois fini, Close

## Post-installation TeX Live

Doc: https://www.tug.org/texlive/quickinstall.html

Il faut mettre à jour le PATH; ajouter la ligne:
```
export PATH=$HOME/softs/install/texlive/texlive/2021/bin/x86_64-linux:$PATH
```
dans le fichier de démarrage du shell (`~/.zshrc` pour zsh, `~/.bash_aliases` pour bash).

Puis tester dans un nouveau terminal:
```
which pdflatex
```
ça doit afficher quelque chose comme:
```
/home/toto/softs/install/texlive/texlive/2021/bin/x86_64-linux/pdflatex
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
/home/toto/softs/install/texlive/texlive/2021/bin/x86_64-linux/latexmk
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



```
tlmgr install babel-french
```


