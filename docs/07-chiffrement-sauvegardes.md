# Chiffrement et sauvegardes

Si quelqu'un part avec le SSD, le disque ne doit pas se lire comme une clé USB.

## Disque système

Chiffrement de volume (LUKS ou équivalent) sur le bastion. Les secrets posés sur le disque (identifiants de tunnel, clés, configs) ne sont plus du clair au repos.

Le déverrouillage distant au boot existe dans le lab pour ne pas devoir être assis devant la machine. La *procédure* reste privée : trop facile à transformer en mode d'emploi.

## Sauvegardes

- Copie hors de la machine qui produit les données.
- Volume de sauvegarde lui-même chiffré.
- Rotation (quotidien court + hebdo plus long).
- Au moins une restauration testée. Une sauvegarde jamais relue n'existe pas.

Scripts, labels de volume, planning cron : source privée.
