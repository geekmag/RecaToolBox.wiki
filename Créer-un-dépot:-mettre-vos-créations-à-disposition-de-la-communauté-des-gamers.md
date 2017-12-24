Vous avez créé un contenu sympa pour Recalbox (ex: un thème) et vous souhaitez le diffuser facilement à toute la communauté des retrogamers? Alors n'attendez plus et créez votre dépôt :) 

**Un dépôt qu'est-ce que c'est?**

Un dépôt est un serveur qui contient des packages regroupant divers types de contenu: Thèmes, Bios, ROM, vidéo d'intro, Bezel... L'avantage du dépôt est de permettre l'installation d'un de ces contenus très simplement. En effet, l'installation va se faire via la RecaToolBox qui va télécharger directement sur Internet ce que l’utilisateur a choisi comme ressources disponible à travers le menu.

**Comment mettre en ligne mon dépôt?**

Rien de compliqué! Un simple fichier texte avec les liens catégorisés suivant le modèle ci-dessous suffit.

Créer un simple fichier .txt (avec Notepad par exemple si vous êtes sous Windows) et mettez le contenu suivant de dans:

THEMES	http://mondomaine.fr/arborescence-ftp/themes.tar

BIOS	http://mondomaine.fr/arborescence-ftp/bios.tar

ROMS	http://mondomaine.fr/arborescence-ftp/roms.tar

VIDEOS	http://mondomaine.fr/arborescence-ftp/videos.tar


Les URL indiquées dans le fichier doivent être valides et correspondre à l'endroit ou vous avez mis en ligne vos 4 fichiers .tar (themes, bios, roms, video). Il est tout à fait possible d'en mettre plus, ou de ne mettre que l'une ou l'autre des catégories. ATTENTION: il est important de faire un saut de ligne en fin de fichier, pour avoir une ligne vide.

Enregistrer votre fichier, exemple:
depot_speudo.txt

Il ne vous reste plus qu'à transférer ce fichier sur votre FTP à l'endroit de votre choix et voilà!  
Votre dépôt spécial RecaToolbox est en place! 😃

Toute la communauté pourra maintenant télécharger automatiquement vos créations. ;)
Vous aurez juste à fournir l'adresse de votre dépôt dans un autre fichier txt (voir explication sur [cette page](https://github.com/geekmag/RecaToolBox/wiki/Ajouter-un-d%C3%A9p%C3%B4t-%C3%A0-votre-RecaToolBox) de Wiki)

Le contenu des fichiers tar à déposer doit être un ensemble de fichiers textes, chacun représentant une ressource, c'est à dire un thème, un pack de BIOS, etc...

Vous trouverez ci-dessous un exemple pour chacun des types de ressources du format attendu:
* des (packs de) ROMS: voir cette page
* des packs de BIOS: voir cette page
* des vidéos d'intro: voir [cette page](https://github.com/geekmag/RecaToolBox/wiki/Mise-%C3%A0-disposition-de-vid%C3%A9os-d'intro)
* des thèmes: voir [cette page](https://github.com/geekmag/RecaToolBox/wiki/Mise-%C3%A0-disposition-de-th%C3%A8mes)
* ...



