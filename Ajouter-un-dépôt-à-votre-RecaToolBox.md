Pour que votre RecaToolBox voit de nouvelles source de téléchargement, il faut lui ajouter l'adresse des dépôts.

Ces fichiers sont à mettre dans l'arborescence suivante via le partage réseau de Recalbox:
\\RECALBOX\RecaToolBox\Download\Repository\source

Il s'agit de fichier *.txt contenant les info suivantes:

REPO_NAME="Community"
REPO_DESCRIPTION="Dépôt officiel de la communauté RecaToolBox"
REPO_BASE_URL="http://mon-domaine.com/arborescence-ftp/"
REPO_CATALOG_URL="Community-catalog.txt"
REPO_PREFIX="RTBX"

En détail:
REPO_NAME -> Nom de votre dépot, mettez quelque chose qui permet de vous identifier
REPO_DESCRIPTION -> mettez une description du dépôt, exemple décrivez succinctement le type de contenu hébergé
REPO_BASE_URL -> l’adresse et le chemin du FTP hébergeant le fichier .txt créé en suivant le tuto de cette page
REPO_CATALOG_URL -> nom du fichier de votre choix contenant les différentes URL
REPO_PREFIX -> mettez un acronyme facile à reconnaître et court, il sera utilisé pour créer des nom de dossiers pour vos téléchargement