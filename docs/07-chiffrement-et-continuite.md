# 07 — Chiffrement et continuité

## Enjeu

Un mini-PC emporté, un SSD revendu, une saisie : sans chiffrement au repos, le lab livre ses secrets (identifiants de tunnel, clés, configs, journaux).

Une sauvegarde jamais restaurée n’existe pas. L’ANSSI range sauvegarde et reprise dans le DAT au même titre que le filtrage.

## Choix

- Chiffrement système du bastion (volume LUKS ou équivalent).
- Volume de sauvegarde **lui-même** chiffré, distinct du disque système.
- Copie hors machine (externe) en plus du volume interne.
- Rotation écrite (quotidien court + hebdomadaire plus long), pas « un dossier qui grossit ».
- Au moins une restauration réelle déjà tentée.
- Sauvegarde de la config pare-feu dans la même discipline.

Le déverrouillage distant au boot existe pour l’exploitation (pas besoin d’être assis devant la machine). C’est une commodité à surface propre : elle élargit le moment « machine allumée mais disque encore fermé ». La procédure détaillée reste hors de ce dossier.

## Preuves

Chaîne de backup opérationnelle, incidents de maintenance (multi-volumes au reboot) traités par correctif de montage, pas par désactivation du chiffrement.

## Limites / PRA

Pas de site de secours. RTO/RPO non contractualisés (lab solo). Objectif réaliste : reconstruire le bastion et le pare-feu depuis sauvegardes + docs, en heures / journée, pas en minutes.
