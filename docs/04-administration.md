# 04 — Administration du SI

Référence d’esprit : ANSSI-PA-022 (administrer depuis un contexte durci, comptes à privilèges maîtrisés, journaliser l’admin).

## Enjeu

Compromettre le compte d’admin du pare-feu ou du bastion, c’est compromettre le SI. L’administration n’est pas un flux parmi d’autres.

## Choix retenus

- Authentification SSH par clés uniquement (Ed25519, clé privée protégée par phrase).
- Compte nominatif / dédié, pas d’usage quotidien du compte root à distance.
- Anti brute-force devant SSH.
- Interface d’administration des services et tableaux de supervision **non publiés** sur Internet.
- Séparation plan services / plan management sur le bastion (règles distinctes).

## Écarts assumés par rapport au niveau renforcé ANSSI

| Attendu niveau renforcé | État du lab |
|-------------------------|-------------|
| Station d’administration dédiée | Poste de travail = poste d’admin |
| Réseau d’admin physiquement séparé | Séparation logique seulement |
| Bastion d’admin « jump host » formel | La machine services/management joue ce rôle |
| MFA systématique sur tout compte à privilège | Clés + phrase de passe ; MFA console à étendre |

Ces écarts sont écrits pour qu’un lecteur pro ne croie pas à une PSSI d’État.

## Réaction connue

Un filet anti brute-force mal borné (source NAT, VPN grand public du poste) peut se fermer sur l’admin lui-même. La leçon est dans le journal privé. Ici on en tire une règle : toute jail a une exception documentée et un canal de secours testé (console, réseau local).
