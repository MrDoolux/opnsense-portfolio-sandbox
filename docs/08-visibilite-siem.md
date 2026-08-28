# Visibilité

Sans logs relus, le pare-feu est un mur muet.

## Chaîne minimale

1. OPNsense produit le trafic filtré et l'IDS.
2. Ces journaux partent vers un collecteur (SIEM all-in-one à l'échelle du lab).
3. Le poste d'admin a un agent : on voit aussi l'endpoint, pas seulement le réseau.
4. Les applis (WAF, conteneurs) doivent finir dans la même vue — c'est le travail encore ouvert, pas une case cochée pour faire joli.

## Ce que ça permet

Corréler « quelqu'un a tapé à la porte » (pare-feu) et « le poste a fait ceci ». Alertes mail sur l'essentiel (ban, incident), pas un fleuve.

## Ce que ça n'est pas

Pas un SOC, pas une équipe de quart. Versions exactes, URL de dashboard, decodeurs et ports : hors vitrine.
