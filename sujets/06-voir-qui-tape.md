# Savoir qui tape à la porte

## Problème

Un pare-feu qui n’écrit rien, tu ne sais pas ce qu’il a vu. Une machine qui tourne sans journal exploitable, tu ne sais pas qui a tenté quoi. Quand quelque chose se passe, tu te retrouves à reconstruire après coup avec des informations manquantes.

Beaucoup d’installations se contentent des logs locaux qui tournent en boucle et s’effacent. Ou d’aucun log du tout.

## Choix

Chez moi les journaux du pare-feu partent vers une machine qui les range. Le poste avec lequel je pilote envoie aussi les siens. Les écrans restent à l’intérieur. Ils ne sont pas le site public.

Ce n’est pas une équipe la nuit. C’est une personne qui peut relire. Une alerte mail sur l’essentiel, pas un fleuve. Les journaux du site et des conteneurs ne sont pas encore tous dans la même vue. C’est une dette. Elle est écrite pour ne pas faire semblant.

Un collecteur de ce type tient sur une petite machine si on ne lui demande pas d’avaler tout Internet. Le matériel d’abord. On dimensionne avant d’ajouter des sources.

L’ordre reste le même : voir, puis décider. Pas couper automatiquement à la première alerte sans avoir compris.

## Limite

Une personne seule ne surveille pas 24 heures sur 24. Trop d’alertes et on les ignore. Trop peu et on rate l’essentiel. Les journaux non corrélés restent des silos. L’ingestion complète des services applicatifs est une dette assumée, pas une promesse non tenue.

Ce n’est pas un centre de supervision professionnel. C’est un lab qui garde une trace lisible de ce qui frappe à la porte.

## Ce qu’on ne publie pas

L’adresse de l’écran, les règles d’alerte exactes, les captures de tableau de bord, les identifiants. Tout cela reste privé. Ici on parle du principe : savoir qui tape, sans exposer l’outil de supervision.
