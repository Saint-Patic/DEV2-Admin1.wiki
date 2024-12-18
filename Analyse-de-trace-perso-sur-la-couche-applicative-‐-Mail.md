# 1. Introduction
**Protocole visé :** POP3 (Post Office Protocol version 3) avec STARTTLS.

**Objectif :** Présenter les étapes complètes d'une communication sécurisée via POP3, expliquer les rôles du client et du serveur, et détailler des en-têtes de paquets significatifs.

# 2. Établissement de la connexion TCP
![image](https://github.com/user-attachments/assets/5e533358-d95b-41de-9fc2-7b2db2f99021)
### Description :

* **Paquets 1-3 :** Établissement de la connexion TCP (3-way handshake).
* **Paquet 1 :** SYN du client (127.0.0.1) → ouverture de la connexion vers le serveur sur le port 110.
* **Paquet 2 :** SYN-ACK du serveur (127.0.0.1).
* **Paquet 3 :** ACK du client → Connexion TCP établie.
### Rôle des intervenants :

* Client : Initie la connexion.
* Serveur : Accepte la connexion.
* Explication de l’en-tête :

* Source Port : Port aléatoire du client.
* Destination Port : 110 (POP3).
* Flags : SYN, ACK.
* Sequence Number : Utilisé pour ordonner les segments.
# 3. Établissement de la connexion POP3
![image](https://github.com/user-attachments/assets/35279373-4913-45d7-9670-6096b2e84193)

### Paquet 5 : 

Le serveur répond avec :

`+OK Dovecot (Ubuntu) ready.`

### Description :

Le serveur POP3 annonce qu’il est prêt pour une session POP3.

### Rôle des intervenants :

Serveur : Accueille le client.

# 4. Activation de STARTTLS pour sécuriser la connexion

![image](https://github.com/user-attachments/assets/25708864-7782-4274-b21f-18afb1a30c60)

### Paquets 6-7 :

* Commande : Le client envoie la commande STLS pour passer en mode sécurisé.
* Réponse : Le serveur répond avec :

`+OK Begin TLS negotiation now.`

### Rôle des intervenants :

* Client : Demande la sécurisation de la connexion.
* Serveur : Accepte et prépare la négociation TLS.
# 5. Négociation TLS 1.2
![image](https://github.com/user-attachments/assets/15bbdb94-6d98-4ddc-bad7-438caa42c58b)
### Paquets 8-12 :

* Client Hello : Le client propose ses paramètres de chiffrement (algorithmes, version TLS).
* Server Hello : Le serveur répond avec ses paramètres.
* Certificate : Le serveur envoie son certificat pour authentifier sa légitimité.
* Client Key Exchange : Le client envoie la clé partagée (utilisation asymétrique).
* Change Cipher Spec : Les deux parties passent en mode chiffré.
### Explication des paquets significatifs :

* **Paquet 8 :** Client Hello
  * **Version TLS :** TLSv1.2.
  * **Cipher Suites :** Liste des algorithmes de chiffrement supportés.
* **Paquet 9 :** Server Hello + Certificate
  * **Certificat :** Authentification du serveur.
  * **Paquet 10-12 :** Passage en mode chiffré.
### Rôle des intervenants :

* Client : Initie le chiffrement via Client Hello.
* Serveur : Répond avec Server Hello et un certificat pour valider son identité.
# 6. Échange de données chiffrées
![image](https://github.com/user-attachments/assets/f4643cf5-39e2-4c3c-b875-65603ce13377)
### Paquets 13-32 :

* Une fois la connexion sécurisée, les échanges passent en Application Data chiffrée.
* Impossible de lire les contenus sans déchiffrement.
### Rôle des intervenants :

* Client : Envoie et reçoit les commandes POP3 sécurisées.
* Serveur : Répond aux commandes sécurisées.
# 7. Fermeture de la connexion
![image](https://github.com/user-attachments/assets/d590380a-2cf7-4e4d-9fa1-e3fb638913ff)
### Paquets 35-38 :

* **FIN, ACK** (Paquet 35) : Le client demande la fermeture de la connexion.
* **RST** (Paquet 38) : Le serveur confirme en réinitialisant la connexion.
### Explication des en-têtes :

* Flags : `FIN`, `ACK` pour indiquer la fin ; `RST` pour confirmer.
* Sequence Numbers : Numéros pour valider les segments finaux.
### Rôle des intervenants :

* Client : Termine la session.
* Serveur : Confirme la fin de la connexion.