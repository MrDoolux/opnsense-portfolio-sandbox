# Séparer l’admin et les services

## Problème

Une machine peut servir des pages et se faire piloter. Ce n’est pas une raison pour que les deux usent la même porte. Quand l’administration et les services partagent la même adresse et les mêmes règles, un incident sur le site devient un incident sur l’admin. Un scan qui trouve le service trouve aussi la porte d’administration.

C’est encore courant dans les petits environnements : une seule adresse, tout dessus, on verrouille après coup.

## Choix

Chez moi les services ont une porte. L’administration a une autre porte. Les règles ne sont pas les mêmes. Le site public ne voit pas l’écran de supervision.

L’accès machine se fait avec une clé, pas avec un mot de passe envoyé à chaque connexion. Un filet ferme les essais répétés. Ce filet, mal réglé, peut se fermer sur toi. Il faut un autre chemin pour rentrer (la pièce, le réseau local). C’est arrivé. C’est écrit dans le journal privé, pas ici.

Sur un vrai site professionnel on irait plus loin : un poste rien que pour l’admin, un câble rien que pour l’admin. Ici une personne, un lab. La séparation est logique. Elle n’est pas cachée.

Le matériel compte. Deux adresses logiques sur la même machine demandent de la clarté dans les règles. On documente avant d’empiler.

## Limite

La séparation logique n’est pas une séparation physique. Un compromis de la machine elle-même traverse les deux portes. Une mauvaise règle de filtrage peut reconnecter ce qu’on avait séparé. Une personne seule ne surveille pas en continu. Les alertes doivent rester actionnables.

Ce n’est pas un centre de supervision. C’est un lab qui tient une séparation claire entre ce qui sert le public et ce qui sert l’opérateur.

## Ce qu’on ne publie pas

Les deux adresses, les ports d’administration, les règles exactes, les captures de session. Le journal d’incident reste privé. Ici on parle du principe de séparation, pas de la configuration opérationnelle.
