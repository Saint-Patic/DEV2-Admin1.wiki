# **Situation 2 :**

## _Identification du problème_


Après avoir démarré le serveur DHCP et les serveurs DNS (résolveur et SOA), j'ai vérifié la connectivité réseau depuis le poste du directeur. Le ping vers `1.1.1.1` et `www.google.com` a fonctionné, confirmant l'accès à Internet et la résolution DNS externe. Cependant, la résolution des domaines internes (`www.woodytoys.lab` et `mail.woodytoys.lab`) a échoué avec l'erreur **_Name or service not known_**. Cela indique que le poste client n'arrive pas à résoudre les noms locaux via le serveur DNS interne. Le problème pourrait venir d'une erreur de configuration de la zone DNS sur le serveur.

![image](https://github.com/user-attachments/assets/463ed220-d87c-4e8b-a58a-2d191db72de0)


## _Collecte des symptômes_

### Wireshark
* J'ai effectué une capture entre le resolver et le switch pour vérifier l'échange entre le resolver et le SOA. 
* Donnez un screenshot de l'output obtenu (la première trame correspond au `ping www.woodytoys.lab` et la deuxième au `ping mail.woodytoys.lab` :
![image](https://github.com/user-attachments/assets/293aacb5-b94f-4c83-852f-171849c05f79)
![image](https://github.com/user-attachments/assets/a01e5355-d2bc-42af-af11-19e6d87e5e0e)
* Requêtes DNS vers `mail.woodytoys.lab` :
  * Le client (`192.168.0.11`) envoie plusieurs requêtes DNS pour résoudre l'adresse IP associée à `mail.woodytoys.lab`.
  * Le serveur DNS (`192.168.0.2`) répond avec **_No such name (NXDOMAIN)_**, indiquant que l'enregistrement demandé n'existe pas.
* Erreur ICMP : Destination Unreachable :
  * À plusieurs reprises, l'adresse IP `192.168.0.3` envoie des messages **_ICMP Destination Unreachable (Port unreachable)_** à `192.168.0.2`.
  * Cela signifie que la machine `192.168.0.2` a tenté de contacter `192.168.0.3` sur un port qui n'est pas ouvert ou sur lequel aucun service ne répond.

### Logs du resolver

* J'ai aussi été vérifier les logs sur le resolver. 
* Donnez un screenshot de l'output obtenu
![image](https://github.com/user-attachments/assets/a008240d-61f1-4e07-b846-061e8fbf0f6d)

* Les logs montrent plusieurs erreurs de résolution DNS :
  * **_Timed out resolving_** pour `www.woodytoys.lab`, `mail.woodytoys.lab` :
    * Le résolveur n'obtient pas de réponse du serveur DNS SOA `192.168.0.3` dans le délai imparti.
  * **_Network unreachable_** pour `www.google.com` :
    * Le résolveur DNS ne parvient pas à atteindre les serveurs DNS publics, probablement à cause d'un problème de connectivité réseau IPv6.

## _Description du problème_ 
* Le serveur SOA (`192.168.0.3`) n'est pas correctement configuré pour répondre aux requêtes DNS du résolveur (`192.168.0.2`).
Cela peut être dû à une mauvaise configuration du résolveur, qui ne redirige pas correctement les requêtes vers le SOA, ou à un problème de gestion de la zone sur le SOA, comme un fichier de zone incorrect ou inaccessible. 

Résultat : le résolveur n'obtient pas de réponse, ce qui empêche la résolution des noms de domaine.

![image](https://github.com/user-attachments/assets/8a97fdab-ebf7-4c30-b667-789b2dea15ed)

## _Proposition de solution_
* Que faire pour régler le problème?

Changements dans le named.conf du SOA au niveau de **_listen-on_** et **_allow-query_**

![image](https://github.com/user-attachments/assets/7986c6dd-6479-4d02-9fb0-a73400c8ab50)

* Comment valider que le problème est effectivement résolu? 

Les `ping www.woodytoys.lab` et `ping mail.woodytoys.lab` fonctionnent de nouveau:

![image](https://github.com/user-attachments/assets/d0727e2c-8e7e-4565-8548-b73964d86b07)
