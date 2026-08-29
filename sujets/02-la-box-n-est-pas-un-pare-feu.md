# La box de l’opérateur n’est pas un pare-feu

## Problème

La box donne Internet. Elle partage une adresse. Elle laisse passer le trafic. Elle n’écrit pas qui a le droit de parler à qui. Elle n’écrit pas non plus ce qui est interdit par défaut.

Beaucoup de foyers et de petits bureaux s’arrêtent à la box. Ils ouvrent quelques ports pour le bureau à distance ou pour un site, ils oublient. Un scan trouve ces portes. Une faille non patchée ou un mot de passe faible fait le reste.

La box n’est pas conçue pour tenir une politique de sécurité. Elle est conçue pour connecter.

## Choix

Un vrai pare-feu, c’est une politique écrite. Par défaut personne. Ensuite tu ouvres seulement ce qui sert. Tu sépares ce qui se touche : les postes de travail, les invités, les machines qui exposent un service, Internet.

Chez moi cette séparation existe. Sur l’adresse publique il n’y a pas de porte « métier » : pas le site, pas le bureau à distance, pas l’administration. Ça n’empêche pas d’avoir un site ou de rentrer de dehors. Ça empêche qu’un scan trouve ces portes en premier.

Un détecteur regarde le trafic. Il signale. Il ne coupe pas encore à la première alerte. Couper trop tôt, c’est s’habituer à éteindre la détection. L’ordre est écrit : voir d’abord, décider ensuite.

Le matériel de récupération suffit pour tenir cette politique si on ne lui demande pas d’avaler tout Internet en même temps.

## Limite

Un pare-feu mal réglé donne une fausse impression de sécurité. Des règles trop larges, des exceptions oubliées, et la séparation n’existe plus. Une personne seule ne surveille pas 24 heures sur 24. Les alertes doivent rester rares et actionnables, sinon on les ignore.

La box reste nécessaire pour l’accès Internet. Elle n’est pas remplacée. Elle est placée devant un outil qui, lui, tient la politique.

## Ce qu’on ne publie pas

Les règles une par une, les noms internes des réseaux, les captures de journal, les adresses. Le journal complet reste privé. Ici on parle du principe, pas de la configuration opérationnelle.
