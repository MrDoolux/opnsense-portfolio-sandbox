# Si quelqu’un part avec le disque

## Problème

Un mini-PC se range dans un sac. Un SSD se revend. Sans chiffrement, tout part avec : configurations, clés, mails de service, journaux, historiques. Le vol physique n’est pas rare. Le disque qui part avec un technicien ou qui se retrouve sur une marketplace non plus.

Beaucoup de machines tournent encore sans chiffrement du système. On se dit que la pièce est fermée. Jusqu’au jour où elle ne l’est plus.

## Choix

Chez moi le système est chiffré. La sauvegarde est sur un volume lui aussi chiffré. Une copie existe ailleurs que sur la machine. Le déverrouillage distant a été pensé pour les redémarrages, sans laisser la clé en clair sur un support non protégé.

Une sauvegarde jamais rouverte ne compte pas. On l’a rouverte au moins une fois. La procédure de restauration a été testée. Il n’y a pas de deuxième maison en secours. Si ça brûle, on reconstruit en heures ou en une journée, pas en trois minutes. C’est écrit et accepté.

Le matériel de récupération suffit si on ne multiplie pas les volumes inutiles. Chaque volume chiffré supplémentaire demande une procédure claire.

## Limite

Le chiffrement protège le disque au repos. Il ne protège pas une session ouverte ni une clé déjà en mémoire. Une mauvaise gestion des clés (copie non chiffrée, mot de passe faible) annule l’intérêt. Une personne seule ne peut pas garantir une restauration en quelques minutes comme un centre de données avec redondance.

Le volume de sauvegarde peut devenir un point de friction au démarrage s’il n’est pas correctement déclaré. Ça s’apprend, ça se documente, ça ne se laisse pas au hasard.

## Ce qu’on ne publie pas

La procédure de déverrouillage, les scripts, les emplacements exacts des volumes, les captures. Tout cela reste dans le journal privé. Ici on parle du principe : un disque qui part ne doit pas emporter les données en clair.
