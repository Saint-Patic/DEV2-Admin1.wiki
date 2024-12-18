# 1. Introduction
**Protocole visé :** HTTP/1.1 sur TCP.

**Objectif :** Présenter les étapes complètes d’une communication web (TCP + HTTP), expliquer les rôles du client et du serveur, et détailler les paquets significatifs.

# 2. Établissement de la connexion TCP
![image](https://github.com/user-attachments/assets/0fe01c7f-a3aa-440f-97ba-0e06c9043664)


### Description :

* Paquets 1-3 : Établissement de la connexion TCP (3-way handshake).
* Paquet 1 : SYN envoyé par le client (192.168.69.2) pour établir la connexion avec le serveur sur le port 80.
* Paquet 2 : SYN-ACK envoyé par le serveur (192.168.69.1) pour accepter la connexion.
* Paquet 3 : ACK envoyé par le client pour confirmer l’établissement de la connexion.
### Rôle des intervenants :

* Client (192.168.69.2) : Initie la connexion.
* Serveur (192.168.69.1) : Accepte et répond.
### Explication des en-têtes TCP :

* Ports : Source (aléatoire, 34059) → Destination (80, HTTP).
* Flags : SYN, SYN-ACK, ACK pour synchroniser la connexion.
* Sequence Numbers : Numéros utilisés pour ordonner les segments.
# 3. Envoi de la requête HTTP
![image](https://github.com/user-attachments/assets/6e49c998-b80e-4749-abe1-d1b6d598cb01)

**Paquet 4 :**
Le client envoie une requête HTTP GET pour la ressource suivante :

`/test/ethereal.html`
### Description :

* Le client demande au serveur une page web en utilisant la méthode GET.
* Détails de la requête :
  * Méthode : GET
  * Ressource demandée : /test/ethereal.html
  * Protocole : HTTP/1.1
  * Host : Adresse du serveur.
### Rôle des intervenants :

* Client : Demande la ressource au serveur.
* Serveur : Prend en charge la requête.
# 4. Réponse du serveur HTTP
![image](https://github.com/user-attachments/assets/f6241def-137f-4778-8808-2406e41f8547)


**Paquet 6 :**
Le serveur répond avec :

`HTTP/1.1 200 OK`

`Content-Type: text/html`
### Description :

* Le serveur retourne un code 200 OK, indiquant que la requête a réussi.
* Content-Type : text/html, indiquant que la réponse est une page HTML.
### Rôle des intervenants :

* Serveur : Envoie la ressource demandée (contenu HTML).
* Client : Reçoit et traite la réponse.
# 5. Fermeture de la connexion TCP
![image](https://github.com/user-attachments/assets/527a6dc1-010a-45fa-b3f1-9ebeb5f34f19)

### Paquets 8-10 :

* Paquet 8 : Le client envoie un `FIN`, `ACK` pour demander la fermeture de la connexion.
* Paquet 9 : Le serveur répond avec `FIN`, `ACK` pour confirmer la fermeture.
* Paquet 10 : Le client envoie un dernier `ACK` pour finaliser la fermeture.
### Description :
La connexion TCP est fermée proprement après l’échange des données HTTP.

### Rôle des intervenants :

* Client : Initie la fermeture.
* Serveur : Confirme et termine la connexion.
### Explication des en-têtes TCP :

* Flags : `FIN`, `ACK` pour terminer proprement la session.
* Sequence Numbers : Permettent de s’assurer que tous les paquets ont été échangés correctement.