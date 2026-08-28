# Un compte chez un tiers, ou les clés chez soi

Beaucoup de solutions d’accès distant ou de publication web te proposent un compte. Tu crées un identifiant, tu installes un client, tout se trouve tout seul. C’est confortable. Le carnet d’adresses, les certificats, parfois même le chiffrement, vivent chez quelqu’un d’autre.

Chez moi le choix a été l’inverse pour le cœur du périmètre. Le tunnel d’accès s’arrête sur le pare-feu que je tiens. Les clés de machine et les certificats du tunnel restent ici. Pas de compte « pro » qui, s’il disparaît demain, coupe l’accès.

Ce n’est pas un refus du cloud. Le DNS, le mail, parfois un tunnel de publication pour le site, passent par des tiers. C’est un métier de frontières : ce qui doit rester signé par moi, et ce qui peut être délégué sans perdre le contrôle du périmètre.

La limite est claire. Une personne seule ne remplace pas un service managé avec des équipes de garde. Si le disque du pare-feu meurt et que la procédure de restauration n’a pas été testée, le confort du compte tiers revient d’un coup.

Ce que je ne publie pas : les détails de configuration du tunnel, la liste des points de terminaison, ni les clés.
