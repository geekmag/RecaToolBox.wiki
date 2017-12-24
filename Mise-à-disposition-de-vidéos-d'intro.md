Un fichier de ressources pour les vidéos d'intro ressemble à ceci:
```properties
AUTHOR="Anna Cattish and Denis Pisarev"
YOUTUBE=https://youtu.be/d3POvBNaa_M
VIDEO_TITLE="Game Story"
VIDEO_FILE_NAME="Game_Story.mp4"
VIDEO_LENGTH="28"
FTP_LOGIN=""
FTP_PASSWORD=""
TYPE_LINK="HTTP"
DOWNLOAD_URL_VIDEO="recalbox.jey2k.fr/videos/download.php?file=Game_Story.mp4"
PACK_DESCRIPTION="Une superbe vidéo d'animation parodiant les plus célèbres jeux vidéo"
ARCH_SIZE="7M"
```

Voyons maintenant à quoi servent ces variables:
* _AUTHOR_: Il s'agit évidemment de l'auteur de la vidéo, afin qu'il ait un peu de reconnaissance :)
* _YOUTUBE_: Zone optionnelle, indiquant où avoir une prévisualisation de la vidéo.
* _VIDEO_TITLE_: Zone indiquant le nom sous lequel elle sera présentée dans RecaToolbox
* _VIDEO_FILE_NAME_: Zone Obligatoire, indiquant sous quel nom va être téléchargé le fichier
* _VIDEO_LENGTH_: La durée de la vidéo, en secondes
* _DOWNLOAD_URL_VIDEO_: L'URL que le système devra télécharger. Celle-ci peut être un lien vers un fichier, ou bien évidemment un script (PHP, cgi,..)
* _PACK_DESCRIPTION_: Un petit descriptif de la vidéo. Ce descriptif sera affiché à l'utilisateur avant de lui demander confirmation du téléchargement.
* _ARCH_SIZE_: Espace disque nécessaire au téléchargement de la vidéo
* _TYPE_LINK_: Le protocole de mise à disposition (HTTP, FTP,...)
* _FTP_LOGIN_: En cas de mise à disposition via FTP, l'utilisateur à utiliser
* _FTP_PASSWORD_: En cas de mise à disposition via FTP, le mot de passe à utiliser

