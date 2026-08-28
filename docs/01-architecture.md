# Architecture — vue d'ensemble

Homelab de défense derrière OPNsense. L'objectif n'est pas le confort (« tous mes services partout »). C'est une défense en profondeur à échelle personnelle, documentée comme on documenterait un petit socle d'entreprise.

## Intention

- **Prévenir** : rien n'entre par défaut. Chaque flux a une raison écrite.
- **Détecter** : le pare-feu voit le réseau ; un SIEM relie les journaux.
- **Protéger les données** : disque chiffré, sauvegarde testée, pas seulement « ça tourne ».
- **Contrôler l'accès** : clés, pas de mot de passe SSH, administration séparée des services.
- **Publier peu** : un site peut être en HTTPS sans qu'un port soit ouvert sur la box FAI.

## Quatre zones logiques

| Zone | Rôle |
|------|------|
| WAN | Unique face à Internet, derrière le FAI |
| LAN | Postes de confiance (travail, admin) |
| Services | Machines qui servent le web / le tunnel |
| Lab isolé | Tests, futurs essais — blast radius limité |

Sur la machine qui héberge les services, le plan *application* et le plan *administration* ne se mélangent pas : ce n'est pas la même porte. Le détail d'adressage reste privé.

## Couches retenues (sans la recette)

Pare-feu OPNsense → IDS passif → WAF devant les sites → publication par tunnel sortant → VPN self-hosted pour l'admin distant → SSH durci → chiffrement + sauvegardes → SIEM pour relier les logs.

Matériel volontairement modestes (mini-PC / tours de récup). Le lab doit tenir sur ce qu'on a, pas sur un catalogue de datacenter.
