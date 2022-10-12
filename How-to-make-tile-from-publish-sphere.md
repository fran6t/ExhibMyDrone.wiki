Step-by-step explanation to publish a sphere made up of many tiles thus allowing a progressive display and less instantaneous bandwidth requirements.

To do this we will start from the high resolution sphere of [Tutorial assembly Dji Mini Air 2 raw to Sphere with Rawtherapee and Hugin stepby step](https://github.com/fran6t/ExhibMyDrone/wiki/Tutorial-assembly-Dji-Mini-Air-2-raw-to-Sphere-with-Rawtherapee-and-Hugin-step-by-step)

The manipulations can easily be done with gimp, except the final cutting.

The easiest way is to use [ImageMagick](https://imagemagick.org/) which allows you to do all the operations automatically.


First the principle:

Tile display needs a starting image with a 1/2 format such as 16384x8192 pixels.

In the tutorial we saw that we get a sphere which measures 17054x6029 pixels.

We will therefore proceed in 3 steps.

1. Reduce the image to 16384 pixels without distortion (so many vertical pixels will be missing)
2. Add a white band on the upper part of the image in order to obtain 8192 pixels in height
3. Creation of a low resolution background image which as the display progresses will be covered with high definition tiles
4. Create the 128 tiles by cutting the 16384x8192 image into a 1024x1024 square

A small shell (be carrefully because no parameter control or the like can do the job automatically)
It is available here; these are the commands which appear there that we will execute step by step.

Shell 
```
#!/bin/sh
filename=$1
filesource="${filename%.jpg}"
file16K="$filesource"16K
file16K8K="$filesource"16K8K
filesmall="$filesource".small.jpg

#echo "convert -resize 16384x $1 $file16K \n"
convert -resize 16384x $1 "$file16K"

#echo "convert file16K -gravity south -extent 16384x8192 file16K8K \n"
convert "$file16K" -gravity south -extent 16384x8192 "$file16K8K"

#echo "convert $file16K8K -resize 2000x1000 -quality 75 $filesmall \n"
convert "$file16K8K" -resize 2000x1000 -quality 75 "$filesmall"

#echo "mkdir $filesource.d \n"
mkdir "$filesource".d

#echo "mkdir $filesource.d/tiles \n"
mkdir "$filesource".d/tiles

#echo "convert $file16K8K -crop 1024x1024 $filesource.d/tiles/tile_%04d.jpg \n"
convert "$file16K8K" -crop 1024x1024 "$filesource".d/tiles/tile_%04d.jpg

#echo "mkdir $filesource.d/src \n"
mkdir "$filesource".d/src
cp DJI_00* "$filesource".d/src

echo "mkdir $filesource.d/thmb \n"
mkdir "$filesource".d/thmb
mogrify -resize 256x192 -quality 80 -path "$filesource".d/thmb "$filesource".d/src/*.jpg

echo "zip all file \n"
zip -r "$filesource".zip "$filesource".small.jpg "$filesource".d
```
Result visible here : [Lake du Tordre made up of 128 tiles](https://d.wse.fr/ExhibMyDrone/PanoDrone/#Spheres%2FTest-Raw-Hugin%2FHow-To%2FTiles)

***

French

Explication pas à pas pour publier une sphère constituée de nombreuses tuiles permettant ainsi un affichage progressif et un moindre besoins en bande passante instantanée.

Pour ce faire nous allons partir de la sphère haute résolution du tutoriel [Tutorial assembly Dji Mini Air 2 raw to Sphere with Rawtherapee and Hugin stepby step](https://github.com/fran6t/ExhibMyDrone/wiki/Tutorial-assembly-Dji-Mini-Air-2-raw-to-Sphere-with-Rawtherapee-and-Hugin-step-by-step)

Les manipulations peuvent aisément se faire avec gimp, sauf le découpage finale. 

Le plus simple c'est d'utiliser [ImageMagick](https://imagemagick.org/) qui permet de faire toutes les opérations de façon automatisée.

D'abord le principe : 

L'affichage par tuile à besoins d'une image de départ ayant un format 1/2 comme par exemple 16384x8192 pixels. 

Dans le tutoriel nous avons vu que nous obtenons une sphère qui mesure 17054x6029 pixels. 

Nous allons donc procéder en 4 étapes. 

1. Diminuer l'image en 16384 pixels sans déformation (il manquera donc beaucoup de pixels en vertical)
2. Ajouter un bandeau blanc sur la partie haute de l'image afin d'obtenir 8192 pixels en hauteur
3. Création d'une image de fond de basse résolution qui au fur et à mesure de l'affichage va se couvrir des tuiles hautes définition
4. Création des 128 tuiles en découpant l'image 16384x8192 en carré de 1024x1024 

Un petit shell (sans filet car pas de contrôle de paramètre ou autre peut faire le travail en automatique)

Il est disponible ici ce sont les commandes qui y figurent que l'on va exécuter pas à pas. 