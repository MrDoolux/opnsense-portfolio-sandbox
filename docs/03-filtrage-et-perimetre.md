# 03 — Filtrage et périmètre

## Enjeu

L’interconnexion Internet est le premier nerf. La box FAI fait du NAT grand public. Elle n’offre pas un filtrage explicite, journalisable, segmenté.

## Choix

Pare-feu OPNsense en point unique :

- politique écrite, déni par défaut ;
- alias pour ne pas durcir des IP éparses dans les règles ;
- IDS passif sur les interfaces pertinentes (détection, pas blocage agressif tant que la bascule n’est pas validée) ;
- **aucun** port métier (web, bureau à distance, SSH) ouvert en inbound WAN.

La publication web et l’admin distant passent par d’autres canaux (fiches 05 et 06), pas par une redirection de port « pour que ça marche ».

## Pourquoi pas « mode block » IDS partout

Un IDS qui coupe au premier faux positif casse le lab et, pire, habitue à désactiver la détection. Le niveau actuel : voir, journaliser, corréler. Le passage en prévention se décide après stabilité des règles — ce n’est pas un oubli, c’est un ordre.

## Preuves

Jeux de règles documentés dans la source. Sauvegarde de configuration pare-feu prévue dans la chaîne de backup. Journaux de filtrage remontés vers le collecteur (fiche 08).

## Limites

- Dépendance FAI (box devant ou en pont selon l’offre) : le WAN du pare-feu n’est pas un transit opérateur.
- Pas de filtrage applicatif L7 sur tous les flux internes, seulement là où un WAF a du sens (HTTP publié).
