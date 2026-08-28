# Périmètre OPNsense

La box FAI sait faire du NAT. Elle ne fait pas un métier de pare-feu : pas de règles lisibles, pas de journal propre, pas de zones, pas d'IDS intégré de la même façon.

## Ce qu'OPNsense change

- Point unique où on décide ce qui sort et ce qui ne rentre pas.
- Journaux exploitables (trafic, IDS) au lieu d'une page « sécurité » opaque.
- Interfaces multiples = zones, pas juste « LAN / Wi-Fi ».
- Base pour le VPN d'admin et pour envoyer les logs plus loin.

## Choix de posture

Default-deny. Ce qui n'est pas écrit n'existe pas. On journalise les refus utiles, pas tout le bruit du monde.

On n'ouvre pas de port inbound sur le WAN pour le web ou le bureau à distance. Si un besoin d'accès existe, il passe par un tunnel que *nous* prenons (VPN admin, ou publication web sortante). Voir pages 04 et 05.

## Limite honnête

Un homelab n'a pas d'astreinte 24/7. Le périmètre est tenu à jour (versions, sauvegarde de config) ; ce n'est pas un SOC.
