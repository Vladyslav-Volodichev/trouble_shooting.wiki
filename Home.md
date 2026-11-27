# Diagnostic et résolution d’une panne DNS dans le réseau WoodyToys

- **Auteur** — Vladyslav Volodichev
- **Date des tests** — 24 novembre 2026
- **Usage des IAGs** — ChatGPT a aidé à interpréter les résultats.

## 1. Bug Report

Le problème a été observé dans le projet `Labo-Admin-I-2024-troubleshooting-dns-2. Le réseau interne utilise le sous-réseau `192.168.0.0/24`. Le résolveur BIND est `resolver` (`192.168.0.2`) et le serveur faisant autorité pour `woodytoys.lab` est `soa` (`192.168.0.3`).

Après avoir obtenu une adresse IPv4 sur le poste `direction` et démarré BIND sur `resolver`, j’ai reproduit le problème avec la commande suivante depuis `direction` :

```
dig @192.168.0.2 www.woodytoys.lab. A
```

**Résultat attendu** — Le résolveur renvoie `NOERROR` et une réponse de type `A` contenant l’adresse `192.168.0.4`.

**Résultat obtenu** — Après deux délais d’attente dépassés, le résolveur a renvoyé `SERVFAIL` avec `ANSWER: 0`. Le poste client n’a donc obtenu aucune adresse pour ce nom.

## 2. Collecte des symptômes

| Outil et emplacement | Résultat attendu | Résultat obtenu et déduction |
| --- | --- | --- |
| `ip -4 addr show dev eth0` sur `direction` | Une adresse IPv4 du réseau `192.168.0.0/24` | Au départ, `eth0` n’avait pas d’adresse IPv4. Après le démarrage de `dhcpd`, le poste a obtenu `192.168.0.11/24`. |
| Wireshark sur les liens `direction ↔ Switch` et `Switch ↔ dhcp`, filtre `udp.port == 67 \|\| udp.port == 68` | Un échange DHCP avec Discover, Offer, Request et ACK | Les Discover étaient visibles jusque sur le lien du serveur. Le filtre `udp.srcport == 67 && udp.dstport == 68` n’affichait aucune réponse. La vérification s’est donc poursuivie sur `dhcp`. |
| `ps -A` et `netstat -nltpu` sur `dhcp` | Le processus `dhcpd` et un socket UDP sur le port `67` | Aucun processus `dhcpd` ni socket UDP `:67` au départ. Après démarrage manuel, `netstat` a affiché `dhcpd` sur `0.0.0.0:67`. |
| `ps -A` et `netstat -nltpu` sur `resolver` | Le processus `named` et le port DNS `53` sur `192.168.0.2` | Au départ, le processus et le socket étaient absents. Après démarrage de `named`, le port `53` était ouvert en UDP et TCP sur `192.168.0.2`. Le client a alors reçu une réponse DNS, avec le statut `SERVFAIL`. |
| `dig @192.168.0.3 www.woodytoys.lab. A +norecurse` depuis `direction` | Une réponse autoritative (`aa`) contenant `192.168.0.4` | `connection refused` sur `192.168.0.3:53`. Le test direct a orienté la recherche vers `soa`. |
| `ps -A`, `netstat -nltpu` et `ip -4 addr show dev eth0` sur `soa` | BIND en cours d’exécution et à l’écoute sur `192.168.0.3:53` | Au départ, `named` était absent. Après son démarrage, BIND écoutait sur `127.0.0.1:53` seulement. L’interface `eth0` avait bien l’adresse `192.168.0.3/24`. |

## 3. Identification et description du problème

Une fois BIND démarré sur `soa`, le port `53` était ouvert sur `127.0.0.1`, tandis que l’adresse `192.168.0.3` était bien configurée sur `eth0`. J’ai donc émis l’hypothèse que BIND était configuré pour écouter uniquement sur l’interface de boucle locale. Cette hypothèse expliquait le refus du test direct et pouvait expliquer le `SERVFAIL` du résolveur, qui dépend de `soa` pour cette zone interne.

Sur `soa`, la commande `grep -n 'listen-on' /etc/bind/named.conf` a confirmé l’hypothèse. La ligne 8 contenait :

```
listen-on { 127.0.0.1; };
```

La directive limitait l’écoute DNS à la boucle locale. Les requêtes envoyées à `192.168.0.3:53` ne pouvaient donc pas être traitées par BIND.

## 4. Proposition de solution

Sur `soa`, j’ai ajouté l’adresse de `eth0` à la directive `listen-on` dans `/etc/bind/named.conf` :

```
listen-on { 127.0.0.1; 192.168.0.3; };
```

J’ai ensuite vérifié la configuration et la capacité de BIND à charger les zones, puis appliqué la modification :

```
named-checkconf -z /etc/bind/named.conf && rndc reconfig
netstat -nltpu
```

Après application, `netstat` a montré que `named` écoutait sur **`192.168.0.3:53` en UDP et TCP**.

| Commande de validation exécutée sur `direction` | Résultat observé |
| --- | --- |
| `dig @192.168.0.3 www.woodytoys.lab. A +norecurse` | `NOERROR`, drapeau `aa` et adresse `192.168.0.4`. |
| `dig @192.168.0.2 www.woodytoys.lab. A` | `NOERROR` et adresse `192.168.0.4`. Le résolveur renvoie désormais la réponse attendue. |
| `dig www.woodytoys.lab. A` | `NOERROR`, `SERVER: 192.168.0.2#53` et adresse `192.168.0.4`. La configuration DNS habituelle du client fonctionne pour ce nom. |

**Captures à insérer** — Le `SERVFAIL` du résolveur et le `connection refused` de `soa` avant correction, le `netstat` de `soa` après application, puis les réponses `dig` avec `NOERROR`.


![](https://github.com/Vladyslav-Volodichev/trouble_shooting/blob/main/%D0%98%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5.png)


![](https://github.com/Vladyslav-Volodichev/trouble_shooting/blob/main/%D0%98%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B51.png)


![](https://github.com/Vladyslav-Volodichev/trouble_shooting/blob/main/%D0%98%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B52.png)





## Annexe — Compte rendu de l’usage de ChatGPT

ChatGPT m’a aidé à interpréter certaines sorties du terminal et m’a rappelé quelques commandes utiles pour le diagnostic.
Et aussi il m’a aidé ecrire le raport.
