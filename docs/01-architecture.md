# Architecture — vue portfolio

Homelab de défense derrière un pare-feu OPNsense.
Ce texte décrit des **principes**, pas le plan d'adressage du lab.

## Intention

Pas un réseau « confort ». Une défense en profondeur à échelle personnelle :

- prévention : default-deny, zones séparées, surface WAN minimale
- détection : IDS sur le pare-feu + corrélation de logs
- données : chiffrement au repos, sauvegardes restaurées au moins une fois
- accès : clés, pas de mot de passe SSH, anti brute-force
- exposition web : pas de déclenchement de port sur la box FAI

## Zones (logique)

| Zone | Rôle |
|------|------|
| WAN | Unique sortie Internet, derrière le FAI |
| LAN | Postes de confiance |
| Zone services | Machines qui hébergent WAF / tunnel / sites |
| Zone management | Administration et supervision — pas mêlée aux services |
| Zone lab isolée | Expérimentations, découplée |

Le détail d'adressage, les hostname et le schéma annoté restent dans la source privée.

## Couches

| Couche | Choix retenu (principe) |
|--------|-------------------------|
| Périmètre | OPNsense, règles explicites, pas la box FAI comme routeur unique |
| Détection réseau | IDS passif sur le pare-feu |
| Applications web | WAF / reverse-proxy |
| Publication HTTPS | Tunnel sortant, pas d'ouverture inbound |
| Accès distant admin | VPN self-hosted sur le pare-feu |
| Endpoint / corrélation | SIEM all-in-one + agent poste d'admin |
| Disque | Chiffrement système + volume de sauvegarde chiffré |

## Ce que cette page ne donne pas

Ni les interfaces nommées telles qu'en prod, ni les versions figées des paquets, ni une recette d'install. Voir `09-limites-et-hors-scope.md`.
