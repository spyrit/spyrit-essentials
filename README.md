## Plugin SPYRIT Essentials

Contributors: paulkarampournis
Tags: spyrit, essentials  
Requires at least: 3.0
Tested up to: 6.4
License: CC BY-NC 2.0
License URI: https://creativecommons.org/licenses/by-nc/2.0/  

## Description

Improve security and add monitoring for SPYRIT customers.

## Installation

Upload the plugin folder to the `/wp-content/plugins/` directory then activate it.
You need an API Key from SPYRIT Monitoring.

## Audit de sécurité quotidien (`security-audit/`)

Point d'entrée de l'audit en lecture seule lancé par SPYRIT Monitoring. Il reçoit le script de collecte par SSH et ne
l'exécute que si sa signature correspond à `allowed_signers` (clé publique, sans secret). Sans ce fichier, tout est refusé.
Prérequis sur le serveur : OpenSSH 8.1 minimum.

Installer le paquet n'ouvre aucun accès : il faut aussi autoriser la clé SSH du monitoring sur le compte du site, bridée
à ce script. La commande est sur la page « Audit de sécurité » du monitoring.

⚠️ Ne pas modifier ces deux fichiers ici : ils sont copiés de `tools/security-audit/` (dépôt `tma_monitoring`). Changer
`allowed_signers` revient à choisir qui peut exécuter du code sur les serveurs audités.
