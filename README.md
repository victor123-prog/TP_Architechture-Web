# Compte rendu — TP : Observer HTTP, du navigateur à Wireshark

**Cours :** Architectures et applications web
**Auteur :** KOUADIO KOUAKOU VICTORIEN
**Date :** 27/11/2026

## Sommaire

1. [Environnement et préparation](#1-environnement-et-préparation)
2. [Partie 1 : observer dans le navigateur](#2-partie-1--observer-dans-le-navigateur)
3. [Partie 2 : Wireshark](#3-partie-2--wireshark)
4. [Partie 3 : capturer et analyser avec Wireshark](#4-partie-3--capturer-et-analyser-avec-wireshark)
5. [Questions](#5-questions)
6. [Partie 4 : versionner le travail](#6-partie-4--versionner-le-travail)
7. [Livrables](#7-livrables)

---

## 1. Environnement et préparation

| Élément | Valeur |
| --- | --- |
| Système | Windows (64 bits) |
| Serveur | XAMPP Control Panel v3.3.0, Apache/2.4.65 (Win64), OpenSSL/3.5.1, PHP/8.5.12 |
| Navigateurs | Microsoft Edge 158 (flux TCP) et Google Chrome 158 (DevTools) |
| Analyseur réseau | Wireshark avec Npcap (support du trafic loopback activé) |
| Pages de test | `formulaire.php` et `redirige.php`, servies sous `http://localhost/TP/` |

Apache est démarré depuis le panneau XAMPP et écoute sur les ports **80** et **443**. Les lignes rouges du journal (14:58:22) signalent des ports déjà occupés à l'ouverture du panneau ; Apache est ensuite indiqué comme démarré à 14:58:34. MySQL et FileZilla ne sont pas utilisés dans ce TP.

![XAMPP : Apache démarré sur les ports 80 et 443](images/01-xampp-apache-demarre.png)
*Figure 1 — Panneau XAMPP : Apache en fonctionnement (ports 80 et 443). À l'arrière-plan, on distingue la capture Wireshark filtrée sur `tcp.port == 80`.*

---

## 2. Partie 1 : observer dans le navigateur

Dans les DevTools (F12 > onglet **Network**), les cases **Keep log** et **Disable cache** sont cochées.

### Étape 1 — Une requête simple

![DevTools : requête GET sur formulaire.php](images/02-navigateur-devtools-formulaire.png)
*Figure 2 — Onglet Network des DevTools : requête `GET http://localhost/TP/formulaire.php`, réponse `200 OK`.*

| Élément à relever | Où le trouver | Valeur observée |
| --- | --- | --- |
| Méthode | En-têtes, ligne de requête | `GET` |
| URL complète | En-têtes | `http://localhost/TP/formulaire.php` |
| Code de statut | En-têtes, ligne de statut | `200 OK` |
| Version de HTTP | En-têtes | `HTTP/1.1` (confirmé par Wireshark, étape 4 de la partie 3) |
| `Host` | En-têtes de requête | `localhost` |
| `User-Agent` | En-têtes de requête | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 Edg/158.0.0.0` (relevé dans le flux TCP, figure 7) |
| `Content-Type` | En-têtes de réponse | `text/html; charset=UTF-8` |
| `Content-Length` | En-têtes de réponse | `370` |
| `Server` | En-têtes de réponse | `Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12` |
| Durée totale | Onglet Délais (*Timing*) | _à relever_ |

Remarques :

- La case *Disable cache* explique les en-têtes de requête `Cache-Control: no-cache` et `Pragma: no-cache`.
- Les en-têtes `Server` et `X-Powered-By` révèlent les versions d'Apache et de PHP. C'est pratique en développement, mais à masquer en production (`ServerTokens Prod`, `expose_php = Off`).
- La liste affiche 7 requêtes (955 kB transférés). La page `formulaire.php` ne contient ni feuille de style ni image : les autres lignes (`content-all.css`, `fonts.css`, `fr.json`, `logo…png`, etc.) proviennent donc probablement d'une extension du navigateur et non de la page.

### Étapes 2 à 7 — Autres observations

Ces étapes n'ont pas de capture d'écran associée ; les observations sont à compléter.

| Étape | Ce qu'on doit constater | Observé |
| --- | --- | --- |
| 2 — GET | Le nom apparaît dans l'URL (`?nom=...`) et dans *Payload* | _à compléter_ |
| 3 — POST | Méthode `POST`, données dans le corps, `Content-Type: application/x-www-form-urlencoded` (confirmé côté Wireshark, figure 8) | _à compléter_ |
| 4 — 404 | Code `404 Not Found` pour `absent.php` | _à compléter_ |
| 5 — Redirection | `302` puis `Location: formulaire.php`, suivi d'une seconde requête | _à compléter_ |
| 6 — Cache | `304 Not Modified` avec `If-Modified-Since` / `If-None-Match` | _à compléter_ |
| 7 — Vrai site | Nombre de requêtes, volume, temps de chargement, versions de HTTP | _à compléter_ |

---

## 3. Partie 2 : Wireshark

Wireshark est installé avec Npcap, option **Support loopback traffic** cochée, ce qui permet de capturer les échanges avec `localhost`. Deux interfaces sont utilisées :

- **Adapter for loopback traffic capture** pour le serveur local (parties 3.1 à 3.7), avec le filtre de capture `tcp port 80` ;
- **Wi-Fi** pour le DNS et HTTPS (parties 3.8 et 3.9), sans filtre de capture.

Les captures n'ont été faites que sur ma propre machine.

---

## 4. Partie 3 : capturer et analyser avec Wireshark

### Étapes 1 et 2 — Interface et capture

![Wireshark : capture sur l'interface loopback](images/03-wireshark-capture-loopback.png)
*Figure 3 — Capture sur « Adapter for loopback traffic capture » avec le filtre de capture `tcp port 80` (visible dans la barre de titre). La capture contient 14 paquets, tous affichés par le filtre `tcp.port == 80`. Le paquet n° 6 (`[SYN]`) est sélectionné : le panneau du bas montre les couches Null/Loopback, IPv6 et TCP.*

### Étape 3 — Filtrer

Avec le filtre `http`, il ne reste que deux lignes : la requête `GET /TP/formulaire.php HTTP/1.1` (paquet 9) et la réponse `HTTP/1.1 200 OK (text/html)` (paquet 11).

### Étape 4 — Lire les couches

![Wireshark : couches du paquet 9 et menu Suivre](images/04-wireshark-couches-http.png)
*Figure 4 — Paquet 9 (requête GET) : le panneau du bas déplie les quatre couches. Le menu contextuel **Suivre > Flux TCP** (utilisé à l'étape 6) est ouvert.*

| Couche (cours, ch. 1.4) | Ligne dans Wireshark | Information relevée |
| --- | --- | --- |
| Accès réseau | *Null/Loopback* | Trame de la boucle locale (pas d'Ethernet : le trafic ne sort pas de la machine) |
| Internet | *Internet Protocol Version 6* | Source `::1`, destination `::1` (adresse de bouclage IPv6 : `localhost` est résolu en IPv6) |
| Transport | *Transmission Control Protocol* | Port source `49400`, port destination `80` |
| Application | *Hypertext Transfer Protocol* | `GET /TP/formulaire.php HTTP/1.1`, `Host: localhost`, `Connection: keep-alive`, `Cache-Control: max-age=0`, `User-Agent`, `Accept-Language: fr-FR…`, `Cookie…` |

Le paquet fait 1619 octets, dont 1555 octets de données HTTP ; la réponse se trouve dans la trame 11 (`[Response in frame: 11]`).

### Étape 5 — La connexion TCP

![Wireshark : liste des paquets TCP](images/05-wireshark-poignee-de-main-tcp.png)
*Figure 5 — Les 14 paquets de la capture avec le filtre `tcp.port == 80`.*

Lecture de la capture :

| Paquets | Contenu |
| --- | --- |
| 1 – 2 | Fin d'une connexion précédente (port client 59499) : `[FIN, ACK]` puis `[ACK]` |
| 3 – 5 | **Poignée de main TCP** de la connexion principale (port client 49400) : `[SYN]`, `[SYN, ACK]`, `[ACK]` |
| 6 – 8 | Seconde poignée de main (port client 56050), sans requête HTTP ensuite : le navigateur a probablement ouvert cette connexion à l'avance |
| 9 | `GET /TP/formulaire.php HTTP/1.1` |
| 10 | `[ACK]` du serveur (`Ack=1556`) |
| 11 | `HTTP/1.1 200 OK (text/html)` |
| 12 | `[ACK]` du client (`Ack=626`) |
| 13 – 14 | Environ 5 secondes plus tard, le serveur envoie `[FIN, ACK]` et le client répond `[ACK]` |

Le délai d'environ 5 secondes avant la fermeture correspond à l'en-tête de réponse `Keep-Alive: timeout=5` : Apache garde la connexion ouverte (*keep-alive*), puis la ferme au bout de 5 secondes d'inactivité. Entre `[SYN]` et `[SYN, ACK]`, il s'écoule 0,115 ms (la boucle locale n'a presque pas de latence).

![Schéma UML des échanges TCP/HTTP](images/06-schema-poignee-de-main-tcp.png)
*Figure 6 — Schéma du dialogue client / serveur : poignée de main TCP, requête HTTP, fermeture.*

### Étape 6 — Suivre le flux TCP

![Wireshark : flux TCP suivi](images/07-wireshark-flux-tcp.png)
*Figure 7 — Menu **Suivre > Flux TCP** : requête (en rouge) et réponse (en bleu), 1 paquet client, 1 paquet serveur, 2180 octets au total.*

**Comparaison avec l'onglet Network du navigateur (figure 2) :**

| Élément | DevTools (partie 1) | Flux TCP (Wireshark) |
| --- | --- | --- |
| Requête | `GET /TP/formulaire.php`, `HTTP/1.1` | identique |
| Statut | `200 OK` | `HTTP/1.1 200 OK` |
| `Content-Type` | `text/html; charset=UTF-8` | identique |
| `Content-Length` | `370` | `370` (correspond à la taille du corps affiché) |
| `Server` / `X-Powered-By` | Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12 / PHP/8.5.12 | identiques |
| `Connection` | `Keep-Alive` | `Keep-Alive` |
| `Keep-Alive` | `timeout=5, max=99` | `timeout=5, max=100` |
| `Date` | `15:36:56 GMT` | `15:09:23 GMT` |
| `Cache-Control` (requête) | `no-cache` (+ `Pragma: no-cache`) | `max-age=0` |
| Navigateur | Google Chrome (`Sec-Ch-Ua`) | Microsoft Edge (`Sec-Ch-Ua`, `Edg/158`) |

Ce qu'on en retient :

- Le contenu échangé est le même : les deux outils montrent la même réponse. Les différences viennent de requêtes distinctes (dates différentes, navigateurs différents, option *Disable cache* cochée ou non) et non d'une divergence entre les outils. Le compteur `max` baisse d'une unité à chaque requête servie sur une même connexion : `100` correspond à la première requête d'une connexion, `99` à la deuxième.
- Le navigateur présente les données décodées et organisées (onglets, tableau, `Remote Address`, `Referrer Policy`). Wireshark montre le texte brut tel qu'il a circulé, avec le corps HTML complet (`<h1>Bonjour </h1>` : le nom est vide car la page est chargée sans paramètre).
- Le flux TCP révèle un en-tête `Cookie` que le navigateur a envoyé automatiquement, en clair : c'est ce qui permet de reconnaître un visiteur malgré un protocole sans état (question 1).

### Étape 7 — Voir un formulaire passer

![Wireshark : requête POST avec le nom en clair](images/08-wireshark-post-formulaire.png)
*Figure 8 — Filtre `http.request.method == POST` : un seul paquet reste affiché sur 16 (`POST /TP/formulaire.php HTTP/1.1`, `application/x-www-form-urlencoded`).*

- `Content-Type: application/x-www-form-urlencoded` et `Content-Length: 11`.
- Le corps de la requête, visible dans le panneau hexadécimal, est `nom=KOUADIO` : **les données saisies circulent en clair**. Un mot de passe envoyé de la même façon serait lisible par quiconque capture le trafic.
- Wireshark indique « 2 Reassembled TCP Segments (1714 bytes) » : les en-têtes (1703 octets) et le corps (11 octets) ont été envoyés dans deux segments TCP, puis réassemblés.
- Les en-têtes `Origin: http://localhost` et `Referer: http://localhost/TP/formulaire.php` indiquent que la requête provient du formulaire de la page.

### Étape 8 — La résolution DNS

![Wireshark : capture sur Ethernet sans paquet](images/09-wireshark-capture-ethernet-vide.png)
*Figure 9 — Première tentative sur l'interface **Ethernet** : aucun paquet capturé (le filtre d'affichage de l'étape précédente, `http.request.method == POST`, est encore en place). La capture a été refaite sur l'interface **Wi-Fi**, celle qui est réellement utilisée.*

![nslookup www.wikipedia.org dans PowerShell](images/10-nslookup-wikipedia.png)
*Figure 10 — Commande `nslookup www.wikipedia.org` dans PowerShell.*

![Wireshark : filtre dns sur l'interface Wi-Fi](images/11-wireshark-dns.png)
*Figure 11 — Capture sur **Wi-Fi** avec le filtre `dns` : requête `A www.wikipedia.org` et sa réponse. Le panneau du bas détaille la réponse : Ethernet II, IPv6, **UDP** (port 53 vers 53344), DNS.*

| Information | `nslookup` | Wireshark |
| --- | --- | --- |
| Nom demandé | `www.wikipedia.org` (alias de `dyna.wikimedia.org`) | `Standard query A www.wikipedia.org` |
| Adresse IPv4 | `185.15.59.224` | réponse `A 185.15.59.224` |
| Adresse IPv6 | `2a02:ec80:300:ed1a::1` | réponse `AAAA 2a02:ec80:300:ed1a::1` |
| Serveur DNS interrogé | `fe80::1` (affiché « UnKnown ») | `fe80::1` |

- La requête part à 8,9209 s et la réponse arrive à 8,9244 s, soit environ 3,5 ms.
- Le DNS utilise **UDP** sur le port 53, en clair : les noms de domaine demandés sont visibles pour qui capture le trafic.
- Le message `DNS request timed out` de `nslookup` s'explique probablement par la requête `PTR` (recherche inverse de l'adresse du serveur DNS) visible dans la capture : elle reçoit la réponse `No such name` environ 3 secondes plus tard. C'est pourquoi `nslookup` affiche `Serveur : UnKnown`, sans que la résolution de `www.wikipedia.org` soit affectée.

### Étape 9 — Ce que change HTTPS

![Wireshark : filtre tls](images/12-wireshark-tls-filtre.png)
*Figure 12 — Filtre `tls` sur l'interface Wi-Fi : 350 paquets affichés sur 1772. On y voit des `Client Hello` (avec le nom du site dans la colonne Info) et surtout des paquets `Application Data`.*

![Client Hello avec SNI fr.wikipedia.org](images/13-wireshark-tls-client-hello-sni.png)
*Figure 13 — Les `Client Hello` de la visite de `https://fr.wikipedia.org` : le nom du site est lisible (`SNI=fr.wikipedia.org`). Le détail du paquet sélectionné (TLSv1.3, `Handshake Protocol: Client Hello`, longueur 512) est celui d'une connexion vers `optimizationguide-pa.googleapis.com`, trafic du navigateur en arrière-plan.*

![Paquet Application Data chiffré](images/14-wireshark-tls-application-data.png)
*Figure 14 — Paquet `Application Data` (TLS 1.3) : le champ `Encrypted Application Data` est illisible. Wireshark sait seulement que le contenu est du HTTP. Ce paquet provient d'un serveur Google (`2001:4860:…`), une autre connexion TLS du navigateur.*

- **Visible :** le nom du site (SNI) dans le `Client Hello`, les adresses IP, les ports (443), la version de TLS, la taille et le rythme des paquets.
- **Caché :** l'URL complète, la méthode, les en-têtes, les cookies, les données de formulaire et le contenu de la réponse, tous contenus dans `Application Data`.

### Étape 10 — Enregistrer

La capture est enregistrée dans `captures/tp2-http.pcapng` (Fichier > Enregistrer sous). Elle contient des cookies de session visibles en clair (voir figure 7) : le dépôt doit rester privé, ou le fichier doit être nettoyé avant partage.

---

## 5. Questions

**1. Pourquoi dit-on que HTTP est sans état ? Qu'est-ce qui permet malgré tout au serveur de reconnaître un visiteur ?**
Chaque requête HTTP est indépendante : le serveur ne garde aucune mémoire des requêtes précédentes, et chaque requête contient tout ce qu'il faut pour être traitée. Pour reconnaître un visiteur, le serveur envoie un identifiant (en-tête `Set-Cookie`, par exemple l'identifiant de session PHP) que le navigateur renvoie à chaque requête dans l'en-tête `Cookie` : c'est ce qu'on voit dans le flux TCP de la figure 7. L'état (session, panier) est ainsi conservé côté serveur et rattaché au visiteur par ce cookie, ou par un jeton.

**2. Où se trouvent les données d'un formulaire envoyé en GET ? en POST ? L'une des deux est-elle sûre sans HTTPS ?**
En GET, elles sont dans l'URL (`?nom=...`), donc aussi dans l'historique, les favoris et les journaux du serveur. En POST, elles sont dans le corps de la requête (figure 8). Aucune des deux n'est sûre sans HTTPS : le corps d'un POST circule en clair, comme le montre la capture (`nom=KOUADIO`). POST évite seulement d'exposer les données dans l'URL.

**3. Que contient la réponse à une requête `HEAD` ? (Tester avec `curl -I`.)**
La réponse à `HEAD` contient la ligne de statut et les en-têtes, comme pour un `GET`, mais **pas de corps**. Elle sert à vérifier l'existence d'une ressource, sa taille (`Content-Length`) ou sa date de modification sans la télécharger.
Test : `curl.exe -I http://localhost/TP/formulaire.php` — _coller ici la sortie obtenue_.

**4. Combien de paquets faut-il pour ouvrir une connexion TCP ? À quoi sert chacun ?**
Trois (*three-way handshake*), visibles aux paquets 3 à 5 de la figure 5 :

1. `[SYN]` : le client demande l'ouverture de la connexion et propose son numéro de séquence initial ainsi que ses paramètres (MSS, taille de fenêtre) ;
2. `[SYN, ACK]` : le serveur accepte, annonce son propre numéro de séquence et acquitte celui du client ;
3. `[ACK]` : le client acquitte à son tour ; la connexion est établie et HTTP peut commencer.

**5. Quelles informations Wireshark montre-t-il pour un site en HTTPS, et lesquelles cache-t-il ?**
Il montre les adresses IP, les ports, la poignée de main TCP, le `Client Hello` TLS avec le nom du site (SNI), la version de TLS, ainsi que la taille et le rythme des paquets (figures 12 et 13). Il cache tout le contenu applicatif : URL complète, méthode, en-têtes, cookies, données de formulaire et corps de la réponse apparaissent seulement comme `Encrypted Application Data` (figure 14). Pour déboguer une application en HTTPS, on utilise donc les outils du navigateur ou les journaux du serveur.

---

## 6. Partie 4 : versionner le travail

```bash
git add formulaire.php redirige.php captures/tp2-http.pcapng compte-rendu-monitoring-httpd.md images/
git commit -m "TP : observation de HTTP (navigateur et Wireshark)"
git push
```

Arborescence du dépôt :

```text
.
├── formulaire.php
├── redirige.php
├── compte-rendu-monitoring-httpd.md
├── captures/
│   └── capture1-http.pcapng
    .
    .
    .
└── images/
    └── 01-… à 14-… (captures d'écran du compte rendu)
```
