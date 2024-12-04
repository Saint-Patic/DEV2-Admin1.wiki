# **Situation 1 :**

## _Identification du problème_
J'ai d'abord effectuer un `ping 1.1.1.1` pour vérifier si la connectivité réseau vers internet fonctionne. Celle-ci fonctionnait bien. Mais quand j'ai voulu faire un autre ping mais cette fois-ci vers `ping www.google.com` et `ping www.woodytoys.lab`, ces deux ping m'ont donné l'erreur `Temporary failure in name resolution`. Cela prouve que le client n'arrive pas à résoudre les noms de domaine internes et externes. Vu que le ping vers internet a fonctionné, il s'agit ici d'un problème DNS.

![image](https://github.com/user-attachments/assets/62d3e08c-663c-4491-8b38-7ad317fedcf5)


## _Collecte des symptômes_

### Wireshark
* J'ai effectué une capture entre le resolver et le switch pour vérifier si le resolver recevait bien les requêtes envoyées. 
* Donnez un screenshot de l'output obtenu 
![image](https://github.com/user-attachments/assets/5534f7c3-a84e-4376-afe2-6c0a1fc5af8a)
* On voit ici que lorsqu'un ping est lancé, il est immédiatement _**REFUSED**_.

### Logs du resolver

* J'ai aussi été vérifier les logs sur le resolver. 
* Donnez un screenshot de l'output obtenu
![image](https://github.com/user-attachments/assets/ee53803f-bc3a-4f6d-a9da-c52bbf0a037c)

* On peut voir lors d'un ping, l'erreur suivante : _**allow-query-cache did not match**_

## _Description du problème_ 
* Où se trouve l'erreur?

Avec les informations obtenues, j'ai été vérifier le fichier de config du resolver _**named.conf**_. Dans _**allow-recursion**_, l'un des réseaux écris est mauvais, il s'agit du _**192.168.1.0/24**_

![image](https://github.com/user-attachments/assets/a1b02dc0-0e49-4346-b80d-baf57fc0dc9e)

* Quel est le lien entre les symptômes et cette erreur? 

Vu que le réseau donné est mauvais, les requêtes provenant du réseaux _**192.168.0.0/24**_ ne seront jamais acceptées. 
## _Proposition de solution_
* Que faire pour régler le problème? 

Il suffit de corriger le réseaux _**192.168.1.0/24**_ en _**192.168.0.0/24**_ qui correspond à notre réseau. Comme ci-dessous :

![image](https://github.com/user-attachments/assets/22d95a38-cde8-4714-89c3-1d8a4194bf45)

* Comment valider que le problème est effectivement résolu? 

On refait des ping pour vérifier la bonne connectivité DNS du réseaux :

![image](https://github.com/user-attachments/assets/a507637c-c6f3-4985-befb-789cc6c6adfd)
