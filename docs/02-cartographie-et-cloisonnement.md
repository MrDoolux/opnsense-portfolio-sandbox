# 02 — Cartographie et cloisonnement

Correspondance hygiène ANSSI : connaître le SI (inventaire, cartographie), sécuriser le réseau (compartiments).

## Enjeu

Sans carte à jour, on ne filtre pas : on découvre les machines le jour de l’incident. L’ANSSI place l’inventaire et le schéma d’architecture en tête des mesures élémentaires.

## Choix

Quatre zones logiques derrière un unique pare-feu à interfaces multiples — pas un VLAN cosmétique sur une box.

| Zone | Fonction | Confiance |
|------|----------|-----------|
| WAN | Interconnexion FAI uniquement | Nulle |
| LAN | Postes humains de confiance | Haute pour l’humain, moyenne pour le poste |
| Services | Publication web, WAF, agent de tunnel | Basse : exposée indirectement |
| Administration / supervision | SSH, collecteur de logs, tableaux de bord | Haute, accès restreint |
| Lab isolé | Essais, futur usage non prod | Basse, blast radius volontairement petit |

Sur la machine de services, le *plan applicatif* et le *plan d’administration* sont séparés (deux portes, deux jeux de règles). C’est la version lab de « ne pas administrer un SI depuis le SI qu’il sert » (PA-022, esprit).

## Mise en œuvre (principe)

- Default-deny entre zones.
- Les seuls flux écrits : DNS/NTP/HTTP(S) sortants nécessaires, admin depuis le LAN, publication via le tunnel, syslog vers le collecteur.
- Une zone lab qui peut sortir pour se mettre à jour et qui ne parle pas au LAN ni aux services sauf exception documentée.

## Preuves de maturité

Cartographie maintenue dans la source opérateur (matériel, rôles, OS). Schéma existant — **non reproduit ici** tant qu’il porte des adresses et des noms d’interfaces de prod.

## Limites

- Pas de réseau d’administration physiquement dédié (cuivre séparé) : séparation logique seulement.
- Poste d’admin = aussi poste de travail. Écart documenté par rapport au niveau renforcé ANSSI (station d’admin dédiée).
- Inventaire logiciel type SBOM : partiel (OS, paquets majeurs, conteneurs), pas industrialisé.
