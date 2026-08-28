# Accès distant

Besoin réel : joindre l'admin (pare-feu, bastion) hors de la maison, sans ouvrir le bureau à distance sur Internet.

## Deux écoles

**VPN self-hosted sur le pare-feu (choix du lab).**  
Les pairs et les clés restent chez nous. Le plan de contrôle n'est pas un SaaS. Plus de travail (pairs, MSS, tests 4G), plus de maîtrise.

**Mesh SaaS type Tailscale.**  
Même famille de chiffrement (WireGuard sous le capot), mise en route rapide, identité déléguée (GitHub, Microsoft…). Le trafic peut être pair-à-pair. Un tiers voit la *topologie* (qui est en ligne, depuis où), pas le contenu. Très bien pour un article magazine. Ce n'est pas le socle qu'on a choisi.

## Ce qu'on refuse

- Port 3389 / 22 / 443 ouverts sur la box « pour que ça marche en voyage ».
- TeamViewer / équivalent comme *seul* canal d'admin du pare-feu.

## Ce qu'on ne met pas ici

Pas de fichier de pair, pas de plage VPN, pas de capture de handshake. La fiche opérateur reste privée.
