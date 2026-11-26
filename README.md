# Sécurisation d'un serveur Linux Debian

Travail pratique réalisé en décembre 2025, dans le cadre du **BTS SIO option SISR**.

## 🎯 Objectif

Durcir un serveur Debian exposé sur le réseau : sécuriser l'accès d'administration, bloquer les attaques par force brute, chiffrer le service web, filtrer le trafic entrant et centraliser les journaux.

## 🧰 Environnement

| Élément | Détail |
|---|---|
| Serveur | Debian 13 |
| Poste d'administration | Windows 11 (PowerShell, client SSH) |
| Réseau | Laboratoire local en `192.168.111.0/24` |

## 📋 Mesures mises en place

### 1. Accès SSH par clé uniquement
- Génération d'une paire de clés sur le poste d'administration (`ssh-keygen`).
- Installation de la clé publique sur le serveur.
- Durcissement de `/etc/ssh/sshd_config` : `PasswordAuthentication no` et `PubkeyAuthentication yes`.

👉 Les connexions par mot de passe sont refusées : seul le détenteur de la clé privée peut se connecter.

### 2. Protection contre la force brute avec Fail2ban
- Prison `sshd` activée dans `/etc/fail2ban/jail.local`.
- Bannissement **1 heure** après **3 échecs en 10 minutes**, via iptables.
- Adresse du poste d'administration en liste blanche.
- **Alerte par e-mail** à chaque bannissement, avec un rapport Whois.
- Vérification avec `fail2ban-client status sshd`.

### 3. Serveur web Nginx en HTTPS
- Installation de Nginx et création d'un certificat TLS auto-signé avec OpenSSL.
- **Redirection automatique de HTTP (80) vers HTTPS (443)**.
- Paramètres TLS regroupés dans un fichier dédié (`ssl-params.conf`).

### 4. Pare-feu strict avec iptables
- **Politique par défaut : tout bloquer en entrée** (`iptables -P INPUT DROP`).
- Seuls SSH (22) et HTTPS (443) sont autorisés, et **uniquement depuis le poste d'administration**.
- Connexions déjà établies et interface locale autorisées.
- Règles rendues persistantes avec `netfilter-persistent`.

### 5. Journalisation centralisée avec rsyslog
- Installation de rsyslog et envoi de tous les journaux vers un **serveur syslog distant** (`*.* @<serveur>:514`).

## 📄 Rapport détaillé

[Rapport complet avec les commandes et les captures d'écran](rapports/securisation-serveur-debian.pdf)

## 🧠 Ce que j'ai appris

- Le principe de **moindre exposition** : n'ouvrir que les ports nécessaires, et seulement aux bonnes adresses.
- La différence entre une authentification par mot de passe et par clé, et pourquoi la clé est plus sûre.
- Défendre en profondeur : plusieurs couches (SSH, Fail2ban, pare-feu, journaux) qui se complètent.
- Vérifier chaque mesure par un test, plutôt que de supposer qu'elle fonctionne.

## 🛠️ Compétences mobilisées

`Linux Debian` · `SSH` · `Fail2ban` · `Nginx` · `TLS / OpenSSL` · `iptables` · `rsyslog` · `Durcissement système`
