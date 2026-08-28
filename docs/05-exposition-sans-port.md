# Exposition web sans port WAN

Un site vitrine n'oblige pas à ouvrir 80/443 sur la box.

## Pourquoi éviter le port-forward

NAT fragile (box + pare-feu), IP publique scanable, certificats à bricoler, une erreur de règle et le backend se retrouve face à Internet.

## Modèle retenu

La machine interne établit un **tunnel sortant** vers un edge. Les visiteurs parlent à l'edge. Chez nous : aucun port web ouvert sur le WAN.

Devant les sites, un **WAF / reverse-proxy** (pas le CMS tout nu). Le tunnel n'arrive pas « n'importe où » sur le LAN.

## Compromis

On dépend d'un tiers pour l'edge (disponibilité, compte, règles). On gagne de ne pas être un serveur TCP sur l'IP FAI. Pour une vitrine et quelques hôtes, le marché est acceptable. Ce n'est pas une raison pour y faire passer le SSH ou le SIEM.

Noms d'hôtes de test, ingress et identifiants de tunnel : source privée uniquement.
