# **Situation 1 :**

## _Identification du problème_
Quand on fait la commande `links http://blog.woodytoys.lab`, ça ouvre la page **www** plutôt que celle du **blog**.


## _Collecte des symptômes_

### Wireshark
* J'ai effectué une capture entre www et le switch pour voir le trafic. 
* Donnez un screenshot de l'output obtenu 
![image](https://github.com/user-attachments/assets/e8c4603f-bf5f-476f-a023-bebb03af9cfd)
* On peut voir que quand je fais un `links http://www.woodytoys.lab` et `links http://blog.woodytoys.lab`, les deux s'effectuent sur le port 80.

### Commande apache2ctl -S

* J'ai effectué la commande `apache2ctl -S` pour vérifier la syntaxe du fichier de configuration. 
* Donnez un screenshot de l'output obtenu
![image](https://github.com/user-attachments/assets/f0d21c64-8c9d-40f8-ae61-42306cd7b016)

* On peut voir que le port utilisé par **blog.woodytoys.lab** est le port 8000 et non le 80 comme mentionné dans la trace Wireshark.

## _Description du problème_ 
* Où se trouve l'erreur?

On pourrait dire qu'il n'y a pas vraiment une erreur sauf si on veut absolument utilisé `links http://blog.woodytoys.lab`. Alors l'erreur se trouve dans le fichier du VirtualHost pour **blog**.

![image](https://github.com/user-attachments/assets/32678de2-f5e4-4036-8153-3b89de14406f)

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
