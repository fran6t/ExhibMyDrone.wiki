# Pour l'installation : 

1. Soit en utilisation le lien vers le zip 

https://github.com/fran6t/ExhibMyDrone/archive/refs/heads/master.zip

Téléchargez le zip ci-dessus puis decompresser le sur votre ordi

Copiez ensuite le contenu du repertoire ExibMyDrone avec filezilla par exemple sur votre hebergement.

2. Soit en utilisant git

Exemple, sur mon serveur je souhaite que ExibMyDrone soit visible sur l'url https://d.wse.fr/francis

Mon serveur est déjà configuré avec php et sqlite la racine est : 

/var/www/d.wse.fr/public_html/

Je crée donc un repertoire francis

/var/www/d.wse.fr/public_html# mkdir francis

Je me deplace sous ce repertoire 

/var/www/d.wse.fr/public_html#cd francis

Je vais maintenant cloner le dépot en faisant bien attention de finir par espace point sinon j'aurais un sous repertoire ExibMyDrone

/var/www/d.wse.fr/public_html/francis# git clone https://github.com/fran6t/ExhibMyDrone.git . 

Clonage dans '.'...

remote: Enumerating objects: 1191, done.

remote: Counting objects: 100% (9/9), done.

remote: Compressing objects: 100% (8/8), done.

remote: Total 1191 (delta 1), reused 4 (delta 1), pack-reused 1182

Réception d'objets: 100% (1191/1191), 142.27 MiB | 11.07 MiB/s, fait.

Résolution des deltas: 100% (434/434), fait.

/var/www/d.wse.fr/public_html/francis#

Sur la configuration de mon serveur je dois attribuer la propriété des fichiers que le clonage en fait a l'utilisateur groupe www-data

Pour ce faire je tapes la commandes 

/var/www/d.wse.fr/public_html/francis#chown -R www-data:www-data *

L'installation étant finie, nous pouvons maintenant appeler l'url https://d.wse.fr/francis puis suivre le lien Sphères Drones

Il suffit alors de remplir le formulaire, cela aura pour effet de créer le fichier de configuration inc-config-perso.ini.php

