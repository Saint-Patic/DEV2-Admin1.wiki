# **Situation 3 :**

## _Identification du problème_
Après avoir lancé la simulation, j'ai démarré le serveur DHCP avec la commande `dhcpd`, puis les serveurs résolveur et SOA avec `named`, sans activer les logs au départ. Depuis le poste du directeur, j'ai effectué un `ping 1.1.1.1`, qui a réussi, tout comme le `ping www.google.com`. En revanche, le `ping www.woodytoys.lab` a échoué avec l'erreur **_Name or service not known_**, de même que pour `mail.woodytoys.lab`. Ces tests montrent qu'il y a un problème de résolution DNS spécifique à la zone `woodytoys.lab` sur le poste du directeur. Ne pouvant identifier immédiatement l'origine du problème, j'ai poursuivi l'analyse en vérifiant la configuration des serveurs du réseau.

![image](https://github.com/user-attachments/assets/f1a75c72-9d34-4f90-af22-e387ac852841)


## _Collecte des symptômes_

### Wireshark
* J'ai effectué une capture entre le resolver et le switch pour vérifier les échanges. 
* Donnez un screenshot de l'output obtenu 
![image](https://github.com/user-attachments/assets/35d761c8-81d4-4b1f-8a40-6b8fffb3b47e)
* Requêtes DNS infructueuses :
Les machines avec les adresses IP `192.168.0.11` et `192.168.0.2` envoient des requêtes DNS pour résoudre les noms `mail.woodytoys.lab` et `www.woodytoys.lab`. Cependant, le serveur DNS répond systématiquement par **_No such name_** pour les adresses IPv4 et IPv6, indiquant qu’il ne reconnaît pas ces domaines.

* Manque de configuration des zones :
Lors des tentatives de résolution, le serveur DNS semble rechercher les enregistrements en amont mais ne parvient pas à obtenir de réponse valide. Cela suggère que la zone `woodytoys.lab` n’est pas correctement configurée ou n’est pas accessible sur le serveur.

### Logs du resolver

* J'ai aussi été vérifier les logs sur le resolver. 
* Donnez un screenshot de l'output obtenu
![image](https://github.com/user-attachments/assets/beacbe1e-05e5-4342-85db-a5ec272bbe64)

* On peut voir lors d'un ping, l'erreur suivante : _**network unreachable resolving**_

## _Description du problème_ 
* Où se trouve l'erreur?

Le problème réseau est lié à une configuration incomplète du fichier `named.conf` sur le résolveur.
Les zones associées au domaine `woodytoys.lab` n'ont pas été définies, ce qui empêche l'accès aux services www et mail.

![image](https://github.com/user-attachments/assets/868fb358-3849-401f-af69-baa065a1e741)

## _Proposition de solution_
* Que faire pour régler le problème? 

On rajoute les zones `woodytoys.lab` et `0.168.192.in-addr.arpa` dans le `named.conf` du résolveur :

![image](https://github.com/user-attachments/assets/87a4d3e8-0e8c-4299-aa62-b9ac97d517ed)

* Comment valider que le problème est effectivement résolu? 

On refait des ping pour vérifier la bonne connectivité DNS du réseaux :

![image](https://github.com/user-attachments/assets/9cf9a3c1-1283-4761-82c8-3ca344fb0688)
