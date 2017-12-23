Un fichier de ressources pour les thèmes ressemble à ceci:
```properties
AUTHOR="Dwayne Hust / Mikozzz"
YOUTUBE="https://youtu.be/bsTij74g6zY"
ARCH_THEME_NAME="stirling.tar"
THEME_FOLDER="/recalbox/share"
THEME_NAME="Stirling"
TYPE_LINK="HTTP"
DOWNLOAD_URL_THEME="recalbox.jey2k.fr/themes/download.php?file=stirling.tar"
THEME_DESCRIPTION="Le thème Stirling, créé par Dwayne Hust pour Retropie et adapté sur Recalbox par Mikozzz"
ARCH_SIZE="49M"
```

Voyons maintenant à quoi servent ces variables:
* _AUTHOR_: Il s'agit évidemment de l'auteur de Thème, afin qu'il ait un peu de reconnaissance :)
* _YOUTUBE_: Zone optionnelle, indiquant où avoir une prévisualisation du thème.
* _ARCH_THEME_NAME_: Zone Obligatoire, indiquant sous quel nom va être téléchargé le fichier
* _THEME_FOLDER_: Zone optionnelle. Dépend comment vous avez composé votre archive. Il s'agit en fait du répertoire dans lequel votre archive sera décompressée. Par défault, il s'agit de _/recalbox/share/system/.emulationstation/themes_
* _THEME_NAME_: Zone indiquant le nom sous lequel il sera présenté dans RecaToolbox
* _TYPE_LINK_: Le protocole de mise à disposition (HTTP, FTP,...)
* _DOWNLOAD_URL_THEME_: L'URL que le système devra télécharger. Celle-ci peut être un lien vers un fichier, ou bien évidemment un script (PHP, cgi,..)
* _THEME_DESCRIPTION_: Un petit descriptif du thème. Ce descriptif sera affiché à l'utilisateur avant de lui demander confirmation du téléchargement.
* _ARCH_SIZE_: Espace disque nécessaire au téléchargement du thème