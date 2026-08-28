# Mettre un site en ligne sans ouvrir le port web

Un nom de domaine n’oblige pas à ouvrir le port du site sur la box.

On peut faire sortir la machine toute seule vers un relais. Les visiteurs parlent au relais. Ton adresse publique ne reçoit pas le web.

Devant le site, un filtre (WAF) : pas l’application toute nue.

L’admin du site et les tableaux de logs ne passent pas par cette porte. Sinon tu as juste déplacé le problème.

Le compromis : tu dépends du relais (compte, panne, règles du prestataire). Pour une vitrine, c’est acceptable. Pour piloter le pare-feu, non.

**Ce que je ne publie pas :** le nom du relais en recette, les fichiers d’entrée, les jetons.
