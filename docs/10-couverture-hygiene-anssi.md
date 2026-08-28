# 10 — Couverture du guide d’hygiène ANSSI (42 mesures)

Lecture de référence : ANSSI, *Guide d’hygiène informatique*, 42 mesures, 8 + 1 axes (sensibiliser, connaître le SI, authentifier, postes, réseau, administration, nomadisme, MCS, superviser).

**Ceci n’est pas une attestation de conformité.** C’est un tableau d’auto-évaluation de lab, à montrer à un pair pour qu’il voie ce qui est tenu et ce qui ne l’est pas.

Légende : **T** tenu à l’échelle du lab · **P** partiel · **N** non tenu ou non applicable · **Privé** détail seulement dans la source opérateur.

## I — Sensibiliser et former

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| Former l’exploitant | P | Une personne, auto-formation + titre pro AIS. Pas d’équipe à former |
| Sensibiliser des utilisateurs | P | Pas d’organisation tierce. Le « utilisateur » = le foyer / le futur client |
| Maîtriser l’infogérance | T | Pas d’infogérance opaque. Tiers limités (FAI, edge web, mail) |

## II — Connaître le SI

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| Cartographie / inventaire | T | Matériel + rôles écrits ; schéma détaillé = privé |
| Identifier les services exposés | T | Vitrine via tunnel + WAF seulement |
| Identifier les admin / privilèges | P | Peu de comptes, pas encore un registre IAM |

## III — Authentifier et contrôler les accès

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| Auth forte sur l’admin | T | Clés, pas de mot de passe SSH |
| Gestion des droits | P | Least privilege réseau ; IAM applicatif simple |
| Secrets protégés | P | Disque chiffré ; coffre secret formalisé à renforcer |

## IV — Sécuriser les postes

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| Durcissement poste admin | P | Agent SIEM posé ; poste = aussi bureau |
| Protection malveillante poste | P | Outils grand public + agent ; pas un EDR SOC |

## V — Sécuriser le réseau

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| Cloisonnement | T | Zones + déni par défaut |
| Filtrage interconnexion Internet | T | Pas de port métier WAN |
| Chiffrement des flux exposés | T | HTTPS côté edge ; VPN pour l’admin distant |
| Détection réseau | T | IDS passif + remontée |

## VI — Sécuriser l’administration

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| Admin depuis un contexte distinct | P | Plans séparés ; pas de station dédiée |
| Journaliser l’admin | P | SSH + SIEM ; revue pas quotidienne |

## VII — Nomadisme

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| Accès distant maîtrisé | T | VPN self-hosted, pas RDP nu |
| Poste nomade durci | P | Téléphone / laptop : à formaliser |

## VIII — Maintenir à jour

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| MCS OS / applis | T | Fenêtres de maintenance vécues |
| Veille vulnérabilités | P | Revue manuelle, pas d’usine à tickets |

## IX — Superviser, auditer, réagir

| Mesure (esprit) | État | Commentaire |
|-----------------|------|-------------|
| Journalisation centralisée | T | Pare-feu + agent poste |
| Détection / alerte | P | Mail sur l’essentiel ; pas de quart |
| Sauvegardes + test | T | Rotation + au moins un essai de restore |
| Gestion d’incident | P | Fiches privées, pas de cellule |

## Lecture utile pour un pair

Le lab est **solide sur le réseau, le périmètre, le chiffrement, la publication discrète**. Il est **volontairement incomplet** sur l’organisation (une personne), la station d’admin dédiée, l’IAM, l’EDR et la veille industrialisée. C’est le bon écart à écrire. Le mauvais écart, c’était de prétendre le contraire en collant 44 captures.
