# Troubleshooting DNS

- Louis Soncarrieu
- 25/11/2026
- Exercice 1
- Usage des IAGs : Claude Opus 5.5 a été utilisé pour me débloquer dans des situations où je ne comprenais pas comment réagir.

## 1. Bug Report

**Système :**

GNS3 version 2.2.49

Dhcp : isc-dhcpd-4.4.1

Resolver : BIND 9.18.28-0ubuntu0.20.04.1-Ubuntu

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


## 2. Collecte des symptômes

On procéde couche par couche : réseau, transport, puis application.

### Couche réseau

On commence par vérifie que le poste direction dispose d'une adresse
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

Resolver :
```
udp     UNCONN   0        0            192.168.0.2:53            0.0.0.0:*       users:(("named",pid=566,fd=77))                                                
udp     UNCONN   0        0            192.168.0.2:53            0.0.0.0:*       users:(("named",pid=566,fd=76))                                                

tcp     LISTEN   0        5              127.0.0.1:953           0.0.0.0:*       users:(("named",pid=566,fd=55))                                                
tcp     LISTEN   0        5              127.0.0.1:953           0.0.0.0:*       users:(("named",pid=566,fd=89))                                                

```
Soa :
```
udp     UNCONN   0        0            192.168.0.3:53            0.0.0.0:*       users:(("named",pid=569,fd=79))                                                
tcp     LISTEN   0        10           192.168.0.3:53            0.0.0.0:*       users:(("named",pid=569,fd=85))                                              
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

Le résolveur refuse les requêtes du client. Pour savoir quel maillon est en cause
(client, résolveur ou serveur soa), on interroge chaque serveur séparément.

#### Configuration DNS du client

**Outil :** `cat /etc/resolv.conf` sur direction, et Wireshark (filtre `dhcp`) sur le
lien switch – direction pendant un `dhclient -r` puis `dhclient`.

**Résultat attendu :** le résolveur du réseau (192.168.0.2), annoncé par le DHCP.

**Résultat obtenu :**
```
/ # cat /etc/resolv.conf
search woodytoys.lab
nameserver 192.168.0.2

```

<img width="1686" height="404" alt="image" src="https://github.com/user-attachments/assets/8c9028ad-8bd2-4824-ae6b-bc964054bfa2" />

**Déduction :** le client interroge bien 192.168.0.2, adresse reçue du DHCP (option 6).
Le client et le DHCP ne sont pas en cause.

#### Interrogation directe du résolveur

**Outil :** `dig @192.168.0.2` sur direction, pour www.google.com et www.woodytoys.lab.

**Résultat attendu :** status `NOERROR`, flags `qr` `rd` `ra` récursion disponible, et l’adresse IP demandée dans la section ANSWER

**Résultat obtenu :**

```
# dig @192.168.0.2 www.google.com

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 www.google.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 41599
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 3e6eb675fda8eb10010000006b08e95322e8fd6e0bc42128 (good)
; EDE: 18 (Prohibited)
;; QUESTION SECTION:
;www.google.com.			IN	A

;; Query time: 55 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Fri Nov 27 02:22:11 UTC 2026
;; MSG SIZE  rcvd: 77

```

**Déduction :** le résolveur répond REFUSED pour `www.google.com`, sans le flag `ra` et
avec l'avertissement « recursion requested but not available » : il refuse de faire
la récursion pour ce client, alors que c'est son rôle.

#### Interrogation directe du serveur soa
**Outil :** `dig @192.168.0.3 www.woodytoys.lab` sur direction.

**Résultat attendu :** status NOERROR, flag `aa`, adresse 192.168.0.4.

**Résultat obtenu :**

```
# dig @192.168.0.3 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 822
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 3cb1e473e2b51265010000006b08eb264126d8ac455f8817 (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 44 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Fri Nov 27 02:29:58 UTC 2026
;; MSG SIZE  rcvd: 90
```
**Déduction :** soa répond correctement et fait autorité sur woodytoys.lab. Le serveur
autoritaire n'est pas en cause.  `dig @8.8.8.8 www.google.com`
fonctionne aussi, la résolution des noms Internet marche sans le résolveur.

#### Test du résolveur depuis sa propre machine

**Outil :** `dig @127.0.0.1` sur resolver, pour www.google.com et www.woodytoys.lab.

**Résultat attendu :** le même comportement que pour un client.

**Résultat obtenu :**
```
# dig @127.0.0.1 www.google.com

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @127.0.0.1 www.google.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 58150
;; flags: qr rd ra; QUERY: 1, ANSWER: 8, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: abae781fc7cf222f010000006b08ebc0bdc39779d5eb677d (good)
;; QUESTION SECTION:
;www.google.com.			IN	A

;; ANSWER SECTION:
www.google.com.		300	IN	A	142.251.157.119
www.google.com.		300	IN	A	142.251.152.119
www.google.com.		300	IN	A	142.251.150.119
www.google.com.		300	IN	A	142.251.153.119
www.google.com.		300	IN	A	142.251.151.119
www.google.com.		300	IN	A	142.251.154.119
www.google.com.		300	IN	A	142.251.155.119
www.google.com.		300	IN	A	142.251.156.119

;; Query time: 246 msec
;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)
;; WHEN: Fri Nov 27 02:32:32 UTC 2026
;; MSG SIZE  rcvd: 199


# dig @127.0.0.1 www.woodytoys.lab

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @127.0.0.1 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10811
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 09ba360becd2868f010000006b08ebc9088d675aafe9e532 (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 30 msec
;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)
;; WHEN: Fri Nov 27 02:32:41 UTC 2026
;; MSG SIZE  rcvd: 90
```

**Déduction :** depuis sa propre machine, le résolveur résout tout (NOERROR, flag `ra`).
Il sait joindre Internet et soa : il fonctionne, mais refuse les clients du réseau.


#### Logs du résolveur et trace Wireshark côté serveur

**Outils :** messages de `named -g` sur resolver ; Wireshark sur le lien switch – resolver,
pendant un `dig @192.168.0.2 www.google.com` lancé depuis direction.
**Résultat obtenu :**
```
client @0x7bf9e0003388 192.168.0.11#47395 (www.google.com): query (cache) 'www.google.com/A/IN' denied (allow-query-cache did not match)
```
<img width="1142" height="60" alt="image" src="https://github.com/user-attachments/assets/b9715d02-c26d-4292-b78e-5aca520e0c14" />

**Déduction :** Bind enregistre la requête du client 192.168.0.11 comme « denied »
(refusée). Le résolveur n'émet aucune requête vers soa ni vers Internet : il refuse
avant même de chercher.

**Conclusion : le résolveur fonctionne pour lui-même mais refuse la récursion aux
clients du réseau. Le problème vient d'une règle d'accès du résolveur.**


## 3. Identification et description du problème

Synthèse des indices récoltés :
- La couche réseau fonctionne : le client a une adresse, joint les serveurs DNS et
accède à Internet par adresse IP. Seule la traduction des noms échoue.
- La couche transport fonctionne : les serveurs DNS écoutent sur le port 53 et le
résolveur répond aux requêtes du client.
- Le client interroge le bon résolveur (192.168.0.2), annoncé par le DHCP.
- Le serveur soa répond correctement et fait autorité sur woodytoys.lab.
- Le résolveur répond REFUSED aux clients, sans le flag `ra`, alors qu'il résout
correctement depuis sa propre machine (127.0.0.1). Ses logs indiquent « denied ».

**Hypothèse :** le résolveur limite la récursion à une liste d'adresses autorisées
(option `allow-recursion` de Bind) qui contient 127.0.0.1 mais pas le réseau des
clients, 192.168.0.0/24.

**Vérification :** dans `/etc/bind/named.conf` sur resolver :
```
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };
	pid-file "/var/run/named/named.pid";
	allow-transfer { none; };
	dnssec-validation no;
};

```
L'hypothèse est confirmée : `allow-recursion` autorise le réseau 192.168.1.0/24 au
lieu de 192.168.0.0/24, le réseau réel des clients. Seule la machine elle-même
(127.0.0.1) peut donc obtenir des résolutions, ce qui explique que le test local
fonctionne et que les clients reçoivent REFUSED. Les noms internes échouent aussi,
car la zone woodytoys.lab est de type forward (transmise à soa), ce qui relève de la
récursion et est soumis à la même règle.

## 4. Proposition de solution

**Correction :** dans `/etc/bind/named.conf` sur resolver,
on remplace le réseau autorisé dans `allow-recursion` par celui des clients :
```
avant : 192.168.1.0/24;
après : 192.168.0.0/24;
```
On redémarre Bind (arrêt de
`named -g` et relance) pour charger la nouvelle configuration.

**Validation :** on refait, sur direction, les tests qui échouaient :
```
root@direction:/# dig @192.168.0.2 www.google.com

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 www.google.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 63892
;; flags: qr rd ra; QUERY: 1, ANSWER: 8, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 835f3032e5cd4421010000006b08fba6f4bcfec38d3cdd6d (good)
;; QUESTION SECTION:
;www.google.com.			IN	A

;; ANSWER SECTION:
www.google.com.		300	IN	A	142.251.154.119
www.google.com.		300	IN	A	142.251.155.119
www.google.com.		300	IN	A	142.251.150.119
www.google.com.		300	IN	A	142.251.156.119
www.google.com.		300	IN	A	142.251.152.119
www.google.com.		300	IN	A	142.251.157.119
www.google.com.		300	IN	A	142.251.153.119
www.google.com.		300	IN	A	142.251.151.119

;; Query time: 117 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Fri Nov 27 03:40:22 UTC 2026
;; MSG SIZE  rcvd: 199
```

```
root@direction:/# ping -c 3 www.google.com
PING www.google.com (142.251.154.119) 56(84) bytes of data.
64 bytes from 142.251.154.119 (142.251.154.119): icmp_seq=1 ttl=127 time=15.7 ms
64 bytes from 142.251.154.119 (142.251.154.119): icmp_seq=2 ttl=127 time=12.3 ms
64 bytes from 142.251.154.119 (142.251.154.119): icmp_seq=3 ttl=127 time=12.8 ms

--- www.google.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 12.336/13.603/15.672/1.475 ms

```
```
root@direction:/#  ping -c 3 www.woodytoys.lab              
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=1 ttl=64 time=3.55 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=2 ttl=64 time=2.17 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=3 ttl=64 time=6.21 ms

--- www.woodytoys.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2004ms
rtt min/avg/max/mdev = 2.168/3.977/6.211/1.677 ms
```
<img width="1836" height="514" alt="image" src="https://github.com/user-attachments/assets/d3c1957f-d314-4269-9467-708d76d29c3d" />

Le résolveur accepte maintenant la récursion pour les clients (status NOERROR, flag
`ra`). Les noms Internet et internes sont résolus, et les pings du Bug Report
aboutissent : le bug est résolu. Même test réussi sur atelier.


## Annexe – Usage de l'IA générative

**Claude AI opus 5.5 (effort élevé) :**

Q : 

Quand je ping [www.google.com](https://www.google.com/) et www.woodytoys.lab depuis direction je n'obtient "bad address" alors que normalement ça devrait plûtot me donner une erreur de resolution DNS

R : 

C'est normal, bad address veut dire la même chose : le nom n’a pas pu être traduit en adresse IP.

La différence vient du programme ping. Sur ton poste direction, ping est une version simplifiée (celle de BusyBox), qui affiche :

ping: bad address 'www.google.com'

Vérifie que c’est bien le même bug, car bad address peut aussi apparaître si le résolveur ne tourne pas du tout. Sur direction :


Q:

pour quoi quand je fais la commande : netstat -nltpu sur le resolver il me répond avec une erreur : option -p inconnu

R:

C’est parce que le netstat de cette machine est une version simplifiée (BusyBox, comme le ping qui affichait bad address). Elle ne connaît pas l’option -p, qui sert à afficher le nom du programme derrière chaque port. Ce n’est pas lié au bug, juste à l’outil.

Tu peux contourner le problème de deux façons. Essaie dans cet ordre.

Solution 1 : la commande ss, qui remplace netstat

Sur resolver :

ss -nltpu

ss est l’outil moderne qui remplace netstat, avec les mêmes options. Si la machine l’a, tu obtiens la même information, nom du programme compris (users:(("named",pid=…))).

Si tu obtiens ss: not found, passe à la solution 2.

Solution 2 : netstat sans -p, puis ps
netstat -nltu
ps -A | grep named

(si ps -A ne fonctionne pas, essaie simplement ps)

netstat -nltu te montre les ports en écoute, mais sans le nom du programme.


