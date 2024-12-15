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

* J'ai effectué la commande `netstat -nltu`. 
* Donnez un screenshot de l'output obtenu
![image](https://github.com/user-attachments/assets/59a72b67-d220-43fd-9df9-7cd0363fd5f1)

* Là aussi, rien à déclarer.

### Wireshark

* J'ai effectué une capture entre www et le switch pour examiner le trafic **HTTP**. J'y ai appliqué un filtre **HTTP** afin de n’afficher que les requêtes et réponses liées à notre problème d'**erreur 404**.
* Donnez un screenshot de l'output obtenu
![image](https://github.com/user-attachments/assets/685c31a9-66f6-41f7-8e57-3e657505fb7a)
*Lors de la capture, une requête **HTTP GET** a été émise par le client (`IP : 192.168.0.11`) vers le serveur (`IP : 192.168.0.4`). Le serveur a bien reçu la requête et a répondu avec le code `HTTP 404 Not Found`, indiquant que la ressource demandée n’a pas été trouvée. Les en-têtes **HTTP**, notamment le champ Host, confirment que la requête cible bien le domaine `www.woodytoys.lab`. Cela exclut un problème de connectivité ou de résolution DNS et pointe vers une erreur côté serveur, soit dans la configuration du fichier virtuel (`.conf`), soit dans l'absence du fichier attendu dans le répertoire du site.




## _Description du problème_ 
* Où se trouve l'erreur?

On peut en déduire qu'à cause de l'**erreur 404**, le chemin d'accès est soit mauvais ou le ficher renseigné pour le site `http://www.woodytoys.lab` est inexistant/pas le bon. Effectivement, le problème est bel bien une erreur dans le fichier `www-woodytoys-lab.conf`. Le fichier renseigné est home.html mais il n'existe pas dans le répertoire du site. 

![image](https://github.com/user-attachments/assets/c2f104d9-118e-4f4d-b7e1-bbdb98be8e0e)

![image](https://github.com/user-attachments/assets/f9b24f22-9465-482a-bdc1-5bb3f6fe6ceb)


* Quel est le lien entre les symptômes et cette erreur? 

Vu que le fichier indiqué n'existe pas, cela conduit à une **erreur 404 Not Found** car le fichier n'a pas été trouvé. 
## _Proposition de solution_
* Que faire pour régler le problème? 

Il suffit de changer le fichier spécifier **home.html** en **index.html** :

![image](https://github.com/user-attachments/assets/43150316-95f8-4caa-a987-deafd83047aa)


* Comment valider que le problème est effectivement résolu? 

On refait des requêtes `links http://www.woodytoys.lab`:

![image](https://github.com/user-attachments/assets/997ef138-073b-4ded-92a6-d58af18f0a1f)
