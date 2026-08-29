# Un site en ligne sans ouvrir le port web

## Problème

Un nom de domaine n’oblige pas à ouvrir le port du site sur la box. Pourtant c’est encore le réflexe le plus courant : ouvrir le port, pointer le DNS, mettre l’application derrière. Le résultat, c’est une porte ouverte sur l’adresse publique. Les scanners la trouvent. Les bots la testent.

Si l’application a une faille, ou si un écran d’administration est resté accessible, le problème sort de la maison.

## Choix

On peut faire sortir la machine vers un relais. Les visiteurs parlent au relais. Ton adresse publique ne reçoit pas le web. Devant les pages, un filtre. Pas l’application posée toute nue.

Les écrans d’administration et les journaux ne passent pas par cette porte. Sinon tu as seulement déplacé le trou.

Le prix : tu dépends du relais. Compte, panne, règles du prestataire. Pour une vitrine, c’est acceptable. Pour piloter le pare-feu ou un service critique, non.

Un mauvais câblage « quel dossier pour quel nom » casse un site à plusieurs noms plus sûrement qu’un attaquant. Ça se documente. Ça ne se colle pas sur un dépôt public avec les fichiers d’entrée.

Chez moi le site public n’ouvre pas de port web sur l’adresse publique. Le filtre est devant. L’administration reste ailleurs.

## Limite

Le relais peut tomber. Le prestataire peut changer ses conditions. Une configuration mal faite du côté du filtre peut exposer plus que prévu. Pour un site de production critique, on regarde aussi la redondance et le contrat. Ici c’est un lab et une vitrine. La limite est assumée.

Le matériel local doit tenir le filtre et les pages. On ne charge pas une petite machine avec tout en même temps.

## Ce qu’on ne publie pas

Les jetons d’authentification du relais, la recette exacte de configuration, les captures de logs, les noms internes des dossiers. Tout cela reste privé. Ici on parle du principe : un site visible sans ouvrir la porte sur l’adresse publique.
