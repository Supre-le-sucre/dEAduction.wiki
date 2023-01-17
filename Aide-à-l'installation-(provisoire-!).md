:new: Le logiciel est disponible est maintenant disponible "tout-en-un", voir
[ici](https://perso.imj-prg.fr/frederic-leroux/telecharger-d%e2%88%83%e2%88%80duction/).


# Script d'installation pour MacOS et Linux

Un script d'aide à l'installation est disponible ([voir le contenu](https://github.com/dEAduction/dEAduction/blob/master/deaduction_install.sh)). Pour l'exécuter, ouvrir un Terminal et y coller l'instruction suivante :

`/bin/bash -c "$(curl -L https://raw.githubusercontent.com/dEAduction/dEAduction/master/deaduction_install.sh)"`

Ce script procède pas à pas et demande confirmation à chaque étape. ** Il installe deaduction dans le répertoire courant**, et crée le fichier `deaduction_launcher.sh`qui peut être déplacé vers n'importe quel dossier, et qui permet de lancer deaduction (sur Mac, "ouvrir avec..." -> Terminal).

Deaduction utilise la bibliothèque gmp (via l'assistant de preuve Lean). Le script ne prend pas en charge l'installation de gmp, il se contente de signaler si gmp est manquant (et dans ce cas il s'arrête). Pour installer gmp :

* Commencer par installer Homebrew, en suivant les instructions ici (copier la formule dans un terminal, et patienter...) [https://brew.sh/](https://brew.sh/)
* puis, dans un terminal, taper `brew install gmp`.




Le reste de cette page décrit l'installation pas à pas, au cas où vous ne souhaitez pas utiliser le script d'installation. Ou que vous tourniez sous Windows.

# Prérequis

Avant de commencer l'installation vous devez impérativement disposer de [Python](https://www.python.org/downloads/).  
**La version recommandée pour le logiciel est la version 3.8**

Vous devez aussi diposer du code source, vous pouvez simplement [télécharger l'archive zip](https://github.com/dEAduction/dEAduction/archive/dev/stable_latest_version.zip)
et la décompresser. **Cependant, pour pouvoir mettre à jour facilement, il est recommandé de cloner le dépôt**

# Clonage du dépot (Recommandé)
## Prérequis

Il faut disposer du logiciel  Git :
  * Sous Mac, dans un Terminal, tapez `git --version` pour vérifier si Git est installé (sinon, il proposera l'installation).
  * Sous Linux, dans un Terminal, tapez (pour Ubuntu/Debian/Kali...) `apt-get install git-all` (pour Fedora ce sera `dnf install git-all`).
  * Sous Windows vérifiez d'abord s'il n'existe pas une installation git avec `git --version` puis installez git [via le site officiel de git](https://git-scm.com/downloads). L'assistant proposera par défaut une installation de git efficace, mais il est important de comprendre ce qui est vraiment installer sur votre machine !
## Cloner le dépôt :
Dans un terminal ou une fenêtre Shell, tapez
```sh
git clone https://github.com/dEAduction/dEAduction.git
```
La branche stable est la branche `master`, elle est sélectionnée par défaut.

# Initialisation environnement virtuel (Recommandé)
Après avoir cloné le dépot, la procédure recommandée est de créer un
environnement virtuel. 
## Pour les utilisateurs MacOS et Linux  
**Dans le
dossier du dépot**, le script `envconfig` permet d'automatiser ces opérations, en tapant :

```sh
source envconfig
```

Ce qui crée l'environnement virtuel (si besoin), installe les différentes dépendances de développement du projet, et fournit quelques fonctions bash utilitaires. Pour info, sous certaines versions de MacOs il y a un problème avec les dernière version de Pyside2 ; dans ce cas, le logiciel peut tourner avec Python3.7, Pyside2 = 5.13.2 et Shiboken2 = 5.13.2.

## Pour les utilisateurs Windows

**Dans le dossier de dépôt**, Vous pouvez exécuter `launch_windows.bat` pour s'occuper de tout cela directement et lancer le logiciel dEAduction. Ou bien vous pouvez le faire manuellement.

Pour commencer initialisez l'environnement virtuel de python (Cette étape peut prendre du temps):
```batch
python -m venv env
```
Une fois fait, activez l'environnement virtuel avec:
```batch
env\Scripts\activate
```
Si tout s'est bien passé vous devait voir apparaître `(env)` à côté du chemin d'accès dans votre terminal.  
Il est important de télécharger toutes les dépendances du logiciel avec:
```batch
pip install -r "requirements.txt"
```
Enfin il ne faut pas oublier d'ajouter le module dEAduction sur la variable `%PYTHONPATH%`
```
SET PYTHONPATH=%PYTHONPATH%;%cd%\src
```

# Lancer le logiciel

Une fois le logiciel installé et l'environnement virtuelle configuré, dans `./src/deaduction/` on peut lancer l'interface de deaduction avec:
```
python3 -m dui
```
Lors du premier lancement, le programme détecte que Lean et sa librairie mathématique mathlib ne sont pas installés, et propose de le faire.

La fenêtre qui s'ouvre permet ensuite de choisir un fichier de cours... et de commencer un exercice !
