### Which files and directories to publish a sphere?

[Explanations structures of a sphere here](https://github.com/fran6t/ExhibMyDrone/wiki/Structure-of-sphere)

### is there a script to create the tiles and the structure of an HD sphere ?
[Yes an example script is provided here](https://github.com/fran6t/ExhibMyDrone/wiki/How-to-make-tile-from-publish-sphere)

### When import i have message "Format Import incorrect it's a simple zip, use directly tinyfilemanager please !"

- either the zip file is not the result of an export, or it has been renamed;
- Open the .zip the name of the .zip must correspond with the name of the .d directory appearing in the zip. For example the zip is called sphere-lac-tordre.zip, inside the zip you must have the directory sphere-lac-tordre.d

### Can I have two identical spheres?

- Yes and no, a sphere is identified by a calculation of the hash of the .jpg file representing the sphere, you can have this file in several places, however the points of interest their description, the text of the sphere will be unique. You can therefore, if you wish, with a directory on the theme of "interior sphere" another on "sphere in a house", you will have the visualization and the course of the sphere possible in the two directories, but everything that comes from the base of data (POI, description) will be unique.

### What should I back up?

- Currently only the sqlite version is operational, by saving the directory which corresponds to the variable $dir in the configuration file you will then save all of your spheres, including the database, the points of interest and the configuration file personalized.
- for info by default the variable $dir of the [configuration file](https://github.com/fran6t/ExhibMyDrone/blob/master/PanoDrone/inc-config.php) contains Spheres so it is this directories with its subdirectories that need to be backed up


***
french FAQ
### Quels fichiers et repertoires pour publier une sphère ?

[Explications structures d'une sphère ici](https://github.com/fran6t/ExhibMyDrone/wiki/Structure-of-sphere)

### y a t-il un script pour creer les tuiles et la structure d'une sphere HD ?

[Oui un exemple de script est fournit ici](https://github.com/fran6t/ExhibMyDrone/wiki/How-to-make-tile-from-publish-sphere)

### import avec message d'erreur suivant "Format Import incorrect it's a simple zip, use directly tinyfilemanager please !"

- soit le fichier zip n'est pas le résultat d'un export, soit il a été renommé;
- Ouvrez le .zip le nom du .zip doit impérativement correspondre avec le nom du repertoire .d figurant dans le zip. Par exemple le zip se nomme sphere-lac-tordre.zip, a l'intérieur du zip vous devez avoir imperativement le repertoire sphere-lac-tordre.d

### Puis-je avoir deux sphères identiques ?

- Oui et non, une sphère est identifié par un calcul du hashage du fichier .jpg representant la sphère, vous pouvez avoir ce fichier à plusieurs endroit, néanmoins les points d'intérêts leur description, le texte de la sphere sera lui unique. Vous pouvez donc si vous le souhaitez avec un repertoire sur le theme "sphère d'interieure" un autre sur "sphère dans une maison", vous aurez bien la visualisation et le parcours de la sphere possible dans les deux repertoires, mais tout ce qui provent de la base de données (POI, description) seront unique.  

### Que dois-je sauvegarder ?

- Actuellement seule la version sqlite est opérationnelle, en sauvegardant le repertoire qui correspond à la variable $dir dans le fichier de configuration vous sauvegarderez alors l'ensemble de vos sphères, y compris la bdd, les points d'intérêts et le fichier de configuration personalisé. 
- pour info par defaut la variable $dir du [fichier de configuration](https://github.com/fran6t/ExhibMyDrone/blob/master/PanoDrone/inc-config.php) contient Spheres c'est donc ce repertoires avec ses sous-repertoires qu'il faut sauvegarder
