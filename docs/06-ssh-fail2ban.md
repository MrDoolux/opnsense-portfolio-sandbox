# SSH et anti brute-force

Le shell sur le pare-feu ou le bastion, c'est le sésame. On le traite comme tel dès le départ, y compris en LAN.

## Choix

- Clés seulement (famille Ed25519), passphrase sur la clé privée.
- Compte dédié, pas un login générique exposé.
- Mot de passe SSH désactivé une fois les clés validées.
- Filet anti brute-force (bannissement après échecs répétés), y compris pour les maladresses.

## Effet de bord à connaître

Un outil de ban trop large, ou une IP source mal identifiée (VPN grand public du poste, NAT), peut se bannir soi-même. D'où des règles d'exception *pensées*, et un canal de secours documenté dans le journal privé — pas ici.

Pas de numéro de port, pas de jail, pas de copie de `sshd_config` dans cette vitrine.
