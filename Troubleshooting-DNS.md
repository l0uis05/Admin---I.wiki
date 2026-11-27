# Troubleshooting DNS

- Louis Soncarrieu
- 25/11/2026

## 1. Bug Report

**Retour utilisateurs :** les employés signalent qu'ils ne peuvent plus consulter Internet.

**Système :** simulation GNS3 (projet « Labo-Admin-I-2024-troubleshooting-dns-1 »)
dans la VM GNS3-Admin-I-2024. Le réseau 192.168.0.0/24 contient deux postes clients
(direction, atelier) et plusieurs serveurs, chacun dédié à un service :


<img width="699" height="560" alt="Capture d’écran du 2026-11-26 03-31-14" src="https://github.com/user-attachments/assets/99e3ebfd-74de-483d-8360-5f99bbf135aa" />



| Machine | Adresse IP | Rôle |
| --- | --- | --- |
| dhcp | 192.168.0.1 | serveur DHCP |
| resolver | 192.168.0.2 | résolveur DNS |
| soa | 192.168.0.3 | serveur DNS du domaine woodytoys.lab |
| www / mail | 192.168.0.4 / .5 | serveurs web et mail |
| router | 192.168.0.254 | passerelle vers Internet |
| direction / atelier | DHCP | postes clients |


**Reproduire le bug :**
- Importer le projet dans GNS3 et démarrer toutes les machines.
- Sur dhcp : `dhcpd -d` dans `/etc/dhcp/`.
- Sur soa et resolver : `named -g` dans `/etc/bind/`.
- Sur direction : `dhclient` pour obtenir une adresse.
- Sur direction, simuler une navigation : `ping www.google.com`, puis `ping www.woodytoys.lab`.

**Résultat attendu :** les noms sont traduits en adresses IP et les pings reçoivent des réponses.
**Résultat obtenu :** les deux pings échouent :

`ping: bad address 'www.woodytoys.lab'`
`ping: bad address 'www.google.com'`

On obtient le même résultat en effectuant les ping sur la machine "atelier" 

Le message `bad address` indique que le nom n'a pas pu être traduit en adresse IP.
Le problème touche les noms Internet comme les noms internes, et les deux postes clients.


<!-- - Système : OS et versions, logiciels et versions, infrastructure (schéma + adressage IP)
     - Circonstances : les étapes pour reproduire le bug
     - Bug observé : résultat obtenu par rapport au résultat attendu -->

## 2. Collecte des symptômes

<!-- Pour CHAQUE outil : 
     - son nom, la machine (ou le lien) et les paramètres utilisés
     - l'output attendu en situation normale
     - l'output obtenu (texte ou screenshot)
     - ce que tu en déduis (attendu vs obtenu)
     À utiliser systématiquement : Wireshark, netstat, les logs des services.
     Selon les cas : ping, traceroute, ip a, dig/nslookup, fichiers système, nmap...
     NE PAS ouvrir les fichiers de configuration à ce stade. -->

On procéde couche par couche : réseau, transport, puis application.


### Couche réseau

Avant de soupçonner le DNS, on vérifie que le poste direction dispose d'une adresse
IP et peut communiquer, sans utiliser de nom.

**Outil :** 
`ip a`, sur direction.

**Résultat attendu :** 
 une adresse IPv4 dans le réseau 192.168.0.0/24 sur eth0.

**Résultat obtenu :**
```
inet 192.168.0.10/24 scope global eth0
```
**Déduction :** le poste a reçu une adresse du DHCP dans le bon réseau.

**Outil :** `ping -c 3`, sur direction, vers 192.168.0.2 et 192.168.0.3 (machines DNS
du schéma) et vers 8.8.8.8 (serveur public sur Internet).
**Résultat attendu :** des réponses pour les trois adresses.

**Résultat obtenu :**
```
--- 192.168.0.2 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss

--- 192.168.0.3 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
```

**Déduction :** le poste joint les serveurs DNS du réseau, et il accède à Internet
lorsqu'on utilise une adresse IP.

**Conclusion :  la couche réseau fonctionne. L'accès à Internet est possible par
adresse IP ; c'est la traduction des noms qui échoue.** 

### Couche transport

Une machine peut répondre au ping sans que son service DNS soit actif. On vérifie
donc que les services DNS écoutent sur le port 53, puis que les échanges DNS du
client aboutissent.

Outil : netstat -nltpu sur resolver puis sur soa. La version de netstat présente sur cette machine (BusyBox) ne prend pas en charge l’option -p, qui affiche le programme associé à chaque port. Nous avons donc utilisé `ss -nltpu` pour vérifier que le processus named est actif.

**Résultat attendu :** le programme named à l'écoute sur le port 53, en UDP et en TCP, sur l'adresse réseau du serveur.

**Résultat obtenu :**
```
udp     UNCONN   0        0            192.168.0.2:53            0.0.0.0:*       users:(("named",pid=566,fd=77))                                                
udp     UNCONN   0        0            192.168.0.2:53            0.0.0.0:*       users:(("named",pid=566,fd=76))                                                

tcp     LISTEN   0        5              127.0.0.1:953           0.0.0.0:*       users:(("named",pid=566,fd=55))                                                
tcp     LISTEN   0        5              127.0.0.1:953           0.0.0.0:*       users:(("named",pid=566,fd=89))                                                

```
```
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=570,fd=61))                                                
udp     UNCONN   0        0              127.0.0.1:53            0.0.0.0:*       users:(("named",pid=570,fd=56))                                                
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=570,fd=84))                                                
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=570,fd=83))                                                

```
**Déduction :** les deux serveurs DNS sont démarrés et joignables par les clients
(écoute sur 192.168.0.2:53 et 192.168.0.3:53).


**Outil :** Wireshark, sur le lien switch – direction, filtre `dns`, pendant un
`ping www.google.com`.

**Résultat attendu :** une requête DNS du client vers son résolveur, et une réponse
contenant l'adresse IP de www.google.com.

**Résultat obtenu :**

<img width="1800" height="418" alt="image" src="https://github.com/user-attachments/assets/237f5d73-2a7a-4e4a-bb3f-6acd5d0d8dbd" />

**Déduction :** avant d’envoyer sa requête, le client obtient par ARP l’adresse MAC du résolveur (paquets 1 et 2) : la communication locale fonctionne. Les requêtes DNS (types A et AAAA) partent bien vers le résolveur 192.168.0.2, et des réponses reviennent : la communication fonctionne aussi au niveau transport. Mais chaque réponse est un refus `Reply code : Refused` et indique que la récursion n’est pas disponible `Recursion available = 0`. Le client réessaie, puis tente le nom complété par son domaine de recherche (www.google.com.woodytoys.lab) : cette requête, qui concerne le domaine interne, est elle aussi refusée.

**Conclusion : la couche transport fonctionne. Le résolveur reçoit les requêtes et y
répond, mais il les refuse : le problème se situe à la couche applicative.**

### Couche applicative
<img width="1686" height="404" alt="image" src="https://github.com/user-attachments/assets/8c9028ad-8bd2-4824-ae6b-bc964054bfa2" />

## 3. Identification et description du problème

<!-- 1. Synthèse des indices → hypothèse qui explique le bug (lien clair entre indices et hypothèse).
     2. SEULEMENT MAINTENANT : vérifier l'hypothèse dans les fichiers de configuration. -->

## 4. Proposition de solution

<!-- - Les changements effectués pour rétablir le système
     - La validation : les commandes qui prouvent que le bug est résolu + une preuve (screenshot) -->

## Annexe – Usage de l'IA générative

<!-- Compte-rendu de l'usage (prompts + réponses), si nécessaire. -->