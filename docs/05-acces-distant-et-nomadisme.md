# 05 — Accès distant et nomadisme

Correspondance hygiène ANSSI : maîtriser le nomadisme, ne pas ouvrir l’admin à Internet nu.

## Enjeu

Travailler hors du LAN sans transformer le WAN en porte ouverte (RDP, SSH, 443 d’admin).

## Choix : VPN self-hosted sur le pare-feu

Terminaison VPN sur OPNsense, protocole de la famille WireGuard, pairs nominatifs, accès ensuite aux seules ressources d’admin nécessaires (pas « tout le LAN plat » par défaut).

Pourquoi pas un mesh SaaS (Tailscale et équivalents) comme *socle* :

- même famille cryptographique ;
- mise en route plus simple ;
- mais plan de contrôle chez un tiers (annuaire des nœuds, métadonnées de présence).

Pour un article grand public, le SaaS est rationnel. Pour un lab dont l’objet est la maîtrise du périmètre, le self-hosted est cohérent. Un mesh peut rester un *complément* client (téléphone) plus tard, pas le cœur.

## Ce qui a été validé en conditions réelles

Handshake depuis réseau mobile, accès aux interfaces d’admin internes une fois le tunnel monté. Les réglages fins (clamp MSS, etc.) restent dans la fiche opérateur.

## Interdit

Port-forward du bureau à distance ou de SSH vers le WAN. Outil d’assistance grand public comme *seul* canal d’admin du pare-feu.
