Manipuler du texte en ligne de commande
=======================================

La ligne de commande (aussi appelée interface en ligne de commande, CLI, ou parfois terminal) est une interface purement textuelle permettant d'exécuter des commandes sur un ordinateur. Si vous avez déjà vu un film de hackers des années 1980, comme *WarGames*, où l'on fixe une invite de commande sur un écran noir en tapant des commandes une par une, c'est exactement cela.

Vous disposez d'une invite de commande (prompt), et vous pouvez taper une commande puis appuyer sur « Entrée » pour l'exécuter. Voici un exemple de commande :

	touch newfile.txt

Cette commande créera un fichier nommé `newfile.txt`.

Comment accéder à la ligne de commande
--------------------------------------

**Mac OS X :** Allez dans /Applications/Utilities et cliquez sur « Terminal », ou recherchez « Terminal » dans Spotlight.

**Linux (bureau) :** Vous pouvez rechercher l'application « Terminal » dans le menu d'applications. Mais soyons honnêtes : si vous utilisez Linux, vous n'avez probablement pas besoin de ce tutoriel.

**Windows :** Windows est un cas un peu particulier. Si vous ouvrez le menu Démarrer, cliquez sur « Exécuter », puis tapez « cmd » et appuyez sur Entrée, cela ouvrira la version Windows de la ligne de commande. Malheureusement, la ligne de commande Windows fonctionne selon son propre système ; pour suivre ces exemples, vous voudrez donc installer Cygwin (ou WSL / Git Bash), qui vous permettra de disposer d'une ligne de commande de style Linux :

http://www.cygwin.com/

Un peu plus de détails
---------------------

Les commandes suivent généralement ce format :

	[nom de la commande] [option] [option] [option] ...

L'invite de commande indique également dans quel répertoire vous vous trouvez actuellement. Chaque fois que vous exécutez une commande, vous le faites depuis un répertoire précis. C'est important car lorsque vous exécutez une commande impliquant un nom de fichier ou de répertoire, vous pouvez l'indiquer de deux façons :

#### Chemins relatifs

Indiquer un fichier ou un répertoire par un chemin relatif signifie que vous précisez où il se situe par rapport au répertoire dans lequel vous vous trouvez. Par exemple, supposons que vous soyez dans le sous-répertoire `videos` du répertoire `files`. Vous verrez cette invite :

	/files/videos$

Si vous exécutez une commande comme `touch newfile.txt`, elle créera `newfile.txt` à l'intérieur du répertoire courant. Les chemins relatifs ne commencent pas par une barre oblique (`/`).

#### Chemins absolus

Indiquer un fichier ou un répertoire par un chemin absolu signifie que vous précisez où il se situe sur l'ordinateur de manière absolue, en partant de la racine. Par exemple, supposons que vous soyez de nouveau dans le sous-répertoire `videos` du répertoire `files`.

	/files/videos$

Si vous exécutez une commande comme `touch /files/music/newfile.txt`, elle créera `newfile.txt` dans un autre dossier, le sous-dossier `music` du dossier `files`. *Les chemins absolus commencent par une barre oblique (`/`).*

Si vous utilisez un chemin absolu, la commande fera exactement la même chose quel que soit le répertoire depuis lequel vous l'exécutez.

Ainsi, ces deux commandes auront le même résultat depuis le répertoire `/files/videos` :

	/files/videos$ rm video.mp4
	(Ceci supprimera le fichier `video.mp4` du répertoire courant)

	/files/videos$ rm /files/videos/video.mp4
	(Ceci supprimera `video.mp4` du répertoire /files/videos/, qui se trouve être le répertoire courant)

Ces deux mêmes commandes n'auront pas le même résultat si vous vous trouvez dans un autre répertoire :

	/files/text$ rm video.mp4
	(Ceci essaiera de supprimer le fichier video.mp4 du sous-répertoire 'text' à la place, car c'est le répertoire courant)

	/files/text$ rm /files/videos/video.mp4
	(Ceci supprimera le fichier du répertoire /files/videos/, même si ce n'est pas le répertoire courant)

À retenir :

**Commencer un chemin par une barre oblique (`/`)** signifie que vous donnez le chemin complet en ignorant le répertoire où vous êtes actuellement.
**Ne pas commencer un chemin par une barre oblique** signifie que vous donnez le chemin à partir du répertoire où vous êtes actuellement.

Si vous avez un doute sur le répertoire dans lequel vous vous trouvez, vous pouvez utiliser la commande `pwd` (Print Working Directory) pour obtenir le chemin absolu du répertoire courant.

	~$ pwd
	/Users/Noah

Motifs de fichiers (jokers / wildcards)
---------------------------------------

Dans la plupart des cas où vous devez indiquer un nom de fichier ou de répertoire, vous pouvez aussi spécifier un **motif** général susceptible de correspondre à plusieurs fichiers. Il existe de nombreuses subtilités, mais la version la plus simple consiste à utiliser l'astérisque (*), qui correspond à n'importe quoi. C'est ce qu'on appelle un joker (wildcard).

	Supprimer tous les fichiers du répertoire courant
	/files$ rm *

	Supprimer tous les fichiers se terminant par '.txt'
	/files$ rm *.txt

	Supprimer tous les fichiers commençant par 'data'
	/files$ rm data*

Naviguer
--------

Les deux commandes principales pour naviguer dans les répertoires depuis l'invite sont `cd` et `ls`.

`cd` est une commande permettant de changer de répertoire courant, et doit être suivie du répertoire vers lequel vous souhaitez aller. Vous pouvez fournir un chemin absolu ou relatif.

	Ceci vous placera dans /files/videos
	/files$ cd videos	
	/files/videos$

	Ceci vous placera dans /videos, puis dans le sous-répertoire vines
	/files$ cd /videos
	/videos$ cd vines
	/videos/vines$

Vous pouvez descendre de plusieurs niveaux d'un coup si vous le souhaitez.

	Ceci vous placera dans /files/videos/short
	/files$ cd videos/short

Vous pouvez utiliser `cd ..` pour remonter d'un niveau vers le répertoire parent.

	Ceci vous placera dans /files
	/files/videos$ cd ..

`ls` liste les fichiers présents dans le répertoire courant. C'est très utile pour savoir où vous êtes, quels fichiers existent et quels sous-dossiers sont présents.

	/photos$ ls	
	thumbnails  photo1.jpg  photo2.jpg

Utiliser `ls -l` affichera la liste verticalement, avec de nombreuses informations supplémentaires sur la taille des fichiers, les permissions et la date de dernière modification :

	/photos$ ls -l
	-rw-rw-r-- 1 noah noah 58133 Oct 22 17:13 photo1.jpg
	-rw-rw-r-- 1 noah noah 75640 Oct 22 17:13 photo2.jpg
	drwxrwxr-x 2 noah noah 4096  Oct 22 17:13 thumbnails

Lorsque vous tapez un nom de répertoire ou de fichier, vous pouvez appuyer sur la touche « Tab » pour l'autocompléter si c'est possible. Par exemple, dans le dossier /photos, si vous tapez :

	/photos$ cd thu

et que vous appuyez sur « Tab », cela complétera le reste et vous affichera :

	/photos$ cd thumbnails

En revanche, si plusieurs fichiers ou répertoires correspondent à ce que vous avez tapé jusqu'ici, cela ne complétera pas tout de suite. Si vous tapez :

	/photos$ rm pho

et que vous appuyez sur « Tab », rien ne se passera car vous pourriez vouloir taper `photo1.jpg` OU `photo2.jpg`.

Sortie des commandes
--------------------

Les commandes que nous allons voir affichent toutes leurs résultats sous forme de texte. Lorsque vous exécutez une commande en appuyant sur « Entrée », elle affiche des lignes de résultat sous l'invite. Par exemple, `head [fichier]` affichera les 10 premières lignes d'un fichier.
	
	/files$ head names.txt
	Dan Sinker
	Erika Owens
	Noah Veltman
	Annabel Church
	Friedrich Lindenberg
	Sonya Song
	Mike Tigas
	Brian Abelson
	Manuel Aristaran
	Stijn Debrouwere
	/files$

Remarquez qu'après avoir affiché son résultat, la ligne de commande vous rend une nouvelle invite. Afficher la sortie ainsi est pratique quand vous explorez rapidement, mais souvent vous voudrez faire l'une de ces deux choses : **envoyer la sortie dans un fichier**, ou **envoyer la sortie à une autre commande en entrée**.

### Envoyer la sortie dans un fichier

Vous pouvez envoyer la sortie vers un nouveau fichier de cette façon :

	/files$ head names.txt > first10names.txt

Si first10names.txt n'existe pas, il sera créé. S'il existe déjà, il sera écrasé.

Vous pouvez ajouter la sortie à la fin d'un fichier existant de cette façon :

	/files$ head names.txt >> allnames.txt

Cela ajoutera les 10 nouvelles lignes de sortie à la fin de allnames.txt.

### Envoyer la sortie vers une autre commande en entrée

Vous pouvez envoyer la sortie vers une autre commande à l'aide du symbole pipe (`|`). La commande `grep` recherche des correspondances dans un texte (nous y reviendrons plus bas) ; vous pouvez donc combiner les deux pour récupérer les 10 premières lignes d'un fichier, puis y chercher « Steve » :

	/files$ head names.txt | grep "Steve"

Cela revient essentiellement à faire ceci :

	/files$ head names.txt > temporaryfile.txt
	/files$ grep "Steve" temporaryfile.txt

Mais au lieu d'écrire d'abord la sortie dans un fichier puis d'exécuter la seconde commande sur ce fichier, vous transmettez directement la sortie de la première commande à la seconde via le pipe. Vous pouvez en enchaîner autant que vous voulez :

	/files$ grep "United States" addresses.csv | grep "California" | head

Cette commande cherchera dans le fichier addresses.csv les lignes contenant l'expression « United States », puis cherchera parmi ces résultats les lignes contenant le mot « California », et enfin affichera les 10 premières correspondances.

Grep
----

La commande `grep` vous permet de rechercher une expression dans un fichier (ou plusieurs fichiers). Par défaut, elle affiche chaque ligne qui correspond à votre recherche.

Afficher les lignes contenant le mot « darkwing » :

	/files$ grep "darkwing" famousducks.txt

Même chose, mais sans tenir compte des majuscules/minuscules :

	/files$ grep -i "darkwing" famousducks.txt

Trouver les correspondances pour le *mot* exact « Donald » dans un fichier — les mots contenant « Donald », comme « McDonald », ne seront pas retenus :

	grep -w "Donald" famousducks.txt

Trouver les correspondances pour « McDuck » dans tous les fichiers du répertoire courant :

	grep "McDuck" *

Trouver les correspondances pour « McDuck » dans tous les fichiers du répertoire courant ET de tous ses sous-répertoires, récursivement :

	grep -r "McDuck" *

Pour chaque occurrence de « Howard », afficher cette ligne ET les 4 lignes suivantes (5 lignes au total) :

	grep -A 4 "Howard" famousducks.txt

Pour chaque occurrence de « Howard », afficher cette ligne ET les 4 lignes précédentes (5 lignes au total) :

	grep -B 4 "Howard" famousducks.txt

Pour chaque occurrence de « Howard », afficher cette ligne ET les 4 lignes précédentes ET les 4 lignes suivantes (9 lignes au total) :

	grep -C 4 "Howard" famousducks.txt

Au lieu d'afficher les lignes correspondantes elles-mêmes, afficher les noms des fichiers contenant une correspondance :

	grep -l "Daffy" *

Obtenir uniquement le nombre de correspondances :

	grep -c "Daffy" *

Afficher les numéros de ligne en même temps que les lignes correspondantes :

	grep -n "Daffy" famousducks.txt

Cat
---

La commande `cat` permet de concaténer plusieurs fichiers ensemble. Ceci affichera trois fichiers à la suite, comme s'ils n'en formaient qu'un :

	cat turkey.txt duck.txt chicken.txt

N'oubliez pas que cela ne fait qu'afficher le résultat dans votre terminal. Le plus souvent, vous voudrez créer un nouveau fichier qui les réunit :

	cat turkey.txt duck.txt chicken.txt > turducken.txt

turducken.txt contiendra toutes les lignes de turkey.txt, suivies de toutes les lignes de duck.txt, suivies de toutes les lignes de chicken.txt.

Si vous voulez combiner TOUS les fichiers d'un répertoire, vous pouvez utiliser un joker :

	cat * > allfilescombined.txt

Head
----

La commande `head` affiche les 10 premières lignes d'un fichier :

	/files$ head names.txt

Vous pouvez aussi préciser un nombre de lignes différent. Ceci affichera les 15 premières lignes d'un fichier :

	/files$ head -n 15 names.txt

Ou, si vous voulez afficher tout le fichier sauf les 15 DERNIÈRES lignes, vous pouvez passer un nombre négatif :

	/files$ head -n -15 names.txt

L'un des grands intérêts de `head` est de jeter rapidement un coup d'œil dans un gros fichier texte sans attendre qu'un éditeur de texte le charge. C'est particulièrement précieux lorsqu'il s'agit d'un fichier de 1 Go !

Tail
----

La commande `tail` est l'inverse de `head`. Elle affiche les 10 dernières lignes d'un fichier :

	/files$ tail names.txt

Ceci affichera les 15 dernières lignes d'un fichier :

	/files$ tail -n 15 names.txt

Ou, si vous voulez afficher tout le fichier en sautant les 15 PREMIÈRES lignes, vous pouvez ajouter un signe plus :

	/files$ tail -n +16 names.txt

C'est très pratique par exemple pour supprimer la ligne d'en-tête d'un fichier CSV :

	/files$ tail -n +2 names.txt > names-no-header.txt

Divers
------

Si vous souhaitez simplement afficher tout le contenu d'un fichier dans votre terminal, vous pouvez utiliser `cat` sans le combiner avec quoi que ce soit. C'est un peu détourné par rapport à son usage premier, mais c'est une astuce très pratique.

	/files$ cat address.txt
	1600 Pennsylvania Avenue
	Washington, DC 20500

Si vous voulez passer aux choses sérieuses et ouvrir un fichier dans un éditeur de texte intégré au terminal, vous pouvez essayer `nano` :

	/files$ nano address.txt

Combien de lignes contient names.txt ?

	/files$ wc -l names.txt
	18

Expressions régulières
----------------------

Lorsque vous faites une recherche avec `grep`, vous pouvez chercher un terme simple contenant uniquement des lettres, des chiffres et des espaces. Mais si vous voulez rechercher un motif plus général, vous pouvez utiliser ce qu'on appelle une **expression régulière** (regex). Les expressions régulières utilisent des caractères spéciaux pour représenter des motifs, comme « n'importe quel chiffre », « n'importe quelle lettre », « X ou Y », « au moins trois lettres minuscules », etc.

Nous n'allons pas entrer dans tous les détails pour l'instant, mais un opérateur très utile est le point (`.`). En langage d'expression régulière, il signifie « un caractère quelconque ». Vous pouvez donc chercher par exemple :

	/files$ grep -i "car.s" dictionary.txt

Cela trouvera des mots comme `cards`, `carts`, `cares`, etc. Cela correspondrait aussi au milieu de l'expression « scar story » (CAR S), car « n'importe quel caractère » signifie VRAIMENT n'importe quel caractère, y compris une espace ou un signe de ponctuation.

Un autre exemple :

	/files$ grep -i ".e.st" dictionary.txt

Cela trouvera des mots comme `least`, `beast` et `heist`.

Plusieurs façons d'arriver au même résultat
------------------------------------------

Il existe souvent plusieurs commandes ou combinaisons de commandes tout aussi valables pour atteindre le même objectif.

Exemple :

	/files$ head -n 12 names.txt | tail -n 5
	(Affiche les 12 premières lignes, puis les 5 dernières lignes de cet extrait)

	revient au même que

	/files$ tail -n +8 names.txt | head -n 5
	(Affiche tout à partir de la ligne 8, puis les 5 premières lignes de cet extrait)

	ce qui revient pratiquement au même que :

	/files$ tail -n +8 names.txt > temporaryfile.txt
	/files$ head -n 5 temporaryfile.txt
	/files$ rm temporaryfile.txt
	(Enregistre tout à partir de la ligne 8 dans un fichier temporaire, affiche les 5 premières lignes de ce fichier, puis supprime le fichier temporaire)

---

## Questions / Commentaires / Suggestions ##
Noah Veltman  
Web : http://noahveltman.com  
Twitter : [@veltman](http://twitter.com/veltman)  
Email : [noah@noahveltman.com](mailto:noah@noahveltman.com)  
