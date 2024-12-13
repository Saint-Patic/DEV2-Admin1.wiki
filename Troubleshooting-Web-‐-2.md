# **Situation 2 :**

## _Identification du problème_
Quand on fait la commande `links http://www.woodytoys.lab`, on obtient une erreur **404 Not Found**.

![image](https://github.com/user-attachments/assets/acf45bd5-4cbe-4650-bc55-d18cbd7dab66)


## _Collecte des symptômes_

### Commande apache2ctl -S

* J'ai effectué la commande `apache2ctl -S` pour vérifier la syntaxe du fichier de configuration. 
* Donnez un screenshot de l'output obtenu
![image](https://github.com/user-attachments/assets/1c4e0d67-7d9a-4dea-91c5-2b83fb61b0d6)

* Il n'y a pas de problème à première vue.

### Commande netstat -nltu

* J'ai effectué la commande `netstat -nltu` pour vérifier la syntaxe du fichier de configuration. 
* Donnez un screenshot de l'output obtenu
![image](https://github.com/user-attachments/assets/59a72b67-d220-43fd-9df9-7cd0363fd5f1)

* Là aussi, rien à déclarer.


## _Description du problème_ 
* Où se trouve l'erreur?

On peut en déduire qu'à cause de l'**erreur 404**, le chemin d'accès est soit mauvais ou le ficher renseigné pour le site `http://www.woodytoys.lab` est inexistant/pas le bon. Effectivement, le problème est bel bien une erreur dans le fichier `www-woodytoys-lab.conf`. Le fichier renseigné est home.html mais il n'existe pas dans le répertoire du site. 

![image](https://github.com/user-attachments/assets/c2f104d9-118e-4f4d-b7e1-bbdb98be8e0e)

* Quel est le lien entre les symptômes et cette erreur? 

Vu que le port écrit est le mauvais, il va afficher le site mentionner au port 80, ici **www**. 
## _Proposition de solution_
* Que faire pour régler le problème? 

Il suffit de corriger le port dans le VirtualHost **8000** par **80**. Comme ci-dessous :

![image](https://github.com/user-attachments/assets/00bda91f-3b70-4705-8280-4cf9cab386f7)

Mais si on décide de ne pas changer le port, on peut juste spécifier le numéro de port quand on veut faire appel au site avec `links http://blog.woodytoys.lab:8000` même si ça n'est pas la meilleure des solutions car ça marche aussi avec `links http://www.woodytoys.lab:8000`.

* Comment valider que le problème est effectivement résolu? 

On refait des requêtes `links http://blog.woodytoys.lab`:

![image](https://github.com/user-attachments/assets/4c91f41a-dfa0-46fe-8705-8a47a5e8c6a3)
