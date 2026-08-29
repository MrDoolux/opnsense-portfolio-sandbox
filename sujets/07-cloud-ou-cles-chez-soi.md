# Un compte chez un tiers, ou les clés chez soi

## Problème

Beaucoup de solutions d’accès distant ou de publication web te proposent un compte. Tu crées un identifiant, tu installes un client, tout se trouve tout seul. C’est confortable. Le carnet d’adresses, les certificats, parfois même le chiffrement, vivent chez quelqu’un d’autre.

Le jour où le prestataire change ses conditions, subit une panne, ou ferme le service, tu perds l’accès. Le jour où un compte est compromis, le périmètre suit.

## Choix

Chez moi le choix a été l’inverse pour le cœur du périmètre. Le tunnel d’accès s’arrête sur le pare-feu que je tiens. Les clés de machine et les certificats du tunnel restent ici. Pas de compte « pro » qui, s’il disparaît demain, coupe l’accès.

Ce n’est pas un refus du cloud. Le DNS, le mail, parfois un tunnel de publication pour le site, passent par des tiers. C’est un métier de frontières : ce qui doit rester signé par moi, et ce qui peut être délégué sans perdre le contrôle du périmètre.

La question n’est pas « cloud ou pas cloud ». La question est : où sont les clés qui ouvrent mon cœur de réseau, et qui peut les révoquer.

## Limite

Une personne seule ne remplace pas un service managé avec des équipes de garde. Si le disque du pare-feu meurt et que la procédure de restauration n’a pas été testée, le confort du compte tiers revient d’un coup. Gérer ses propres clés demande de la discipline : sauvegarde des clés, rotation, test de restauration.

Le matériel local doit tenir le service. On ne charge pas une petite machine avec tout en même temps.

## Ce qu’on ne publie pas

Les détails de configuration du tunnel, la liste des points de terminaison, les clés, les captures. Tout cela reste privé. Ici on parle du métier de frontières, pas de la configuration opérationnelle.
