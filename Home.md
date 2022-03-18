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






