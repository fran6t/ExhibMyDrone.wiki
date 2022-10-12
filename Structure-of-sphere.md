Une sphère doit être deposée sur le serveur en respectant une arborescence de fichier.
 
Le nom de l'image représentant la sphère à plat est la base de la structure voici un exemple:

Reprenons l'exemple de la sphère haute résolution du lac du tordre.

Le fichier à plat est le fichier DJI_0001-DJI_0026.small.jpg

1/ Nous allons donc faire 1 premier sous répertoire du même nom avec .d à la place de .jpg

> Le repertoire DJI_0001-DJI_0026.small.d contiendra toutes les infos et fichiers necessaire à la présentation de la sphère
 

2/ Creation dans  DJI_0001-DJI_0026.small.d du sous repertoire tiles

> Ce sous repertoire contiendra les 128 tuiles

3/ Creation dans DJI_0001-DJI_0026.small.d du sous repertoire src

> Ce sous repertoire devra contenir les images qui ont servies à construire la sphère, DJI_0001.jpg --> DJI_0026.jpg

4/ Creation dans DJI_0001-DJI_0026.small.d du sous repertoire thmb

> Ce sous repertoire devra contenir les images reduites du repertoire src

Dans le cas d'une sphère haute resolution avec tuiles, la structures minimum est le point 1 et 2


https://d.wse.fr/ExhibMyDrone/PanoDrone/pano.php?p=Spheres%2FTest-Raw-Hugin%2FHow-To%2FDJI_0001-DJI_0026.small.jpg

...

├── DJI_0001-DJI_0026.small.d
│   ├── src
│   │   ├── DJI_0001.jpg
│   │   ├── DJI_0002.jpg
│   │   └── DJI_0026.jpg
│   ├── thmb
│   │   ├── DJI_0001.jpg
│   │   ├── DJI_0002.jpg
│   │   └── DJI_0026.jpg
│   └── tiles
│       ├── tile_0000.jpg
│       ├── tile_0001.jpg
│       └── tile_0127.jpg
└── DJI_0001-DJI_0026.small.jpg

...


source/
|
|- stylesheets/
|  |- app.scss _____________________ # App Structure
|
|  |- modules/
|    |- _footer.scss _______________ # Footer
|    |- _header.scss _______________ # Header
|
|  |- base/
|    |- _base.scss _________________ # Base styles
|    |- _mixins.scss _______________ # Sass Mixins
|    |- _type.scss _________________ # Typography
|    |- _variables.scss ____________ # Variables