
Pour faire l’installation de la toolbox, suivez les étapes suivante:
Connectez vous à la console Linux de Recalbox à l'aide de Putty (voir [tuto ici](https://github.com/geekmag/RecaToolBox/wiki/Putty:-se-connecter-%C3%A0-Recalbox))

login: root

password: recalboxroot

![Putty Install RecaToolbox](http://www.geekmag.fr/blog/wp-content/uploads/2017/12/Install_Putty.jpg)

1. Extraire les fichiers du zip et déposer les deux fichiers dans le partage réseau de Recalbox
ex: \\\RECALBOX\share\extractions
2. Connectez vous avec Putty sur la console linux
3. Allez dans le dossier avec la commande:

``` cd /recalbox/share/extractions/ ```

4. Ajouter les droits en exécutions

``` chmod +x install_menu.sh ```

5. lancer l’installation en tapant la commande ci-dessous:

``` **. ./install_menu.sh** ```

6. tapez : menu puis faire Entrée

Et voilà 🙂

Une fois l’installation effectuée, vous n’aurez plus besoin de faire ces manipulations.
Il vous suffit de vous connecter et taper directement **menu**.
