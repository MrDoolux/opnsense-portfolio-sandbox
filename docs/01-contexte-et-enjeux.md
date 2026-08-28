# 01 — Contexte et enjeux

## Enjeu

Un SI personnel qui expose un nom de domaine, du courrier professionnel et un accès d’administration à distance n’est plus « juste un homelab ». Les données concernées restent de sensibilité *interne / professionnelle légère* (identité de marque, mail, configs, journaux), pas un SI Diffusion Restreinte ni un OIV. Le niveau de documentation doit néanmoins être celui d’un petit SI : on sait ce qu’on protège, contre qui, avec quels moyens.

## Périmètre

Inclus :

- le pare-feu (point unique face au FAI) ;
- la zone des postes de confiance ;
- la zone des services (publication web, WAF, tunnel sortant) ;
- la zone d’administration et de supervision ;
- une zone lab isolée ;
- les sauvegardes chiffrées ;
- le courrier du domaine (hébergé chez un tiers mail, pas sur le bastion).

Exclus de ce dossier (autres projets, autre matériel) : offre IA souveraine, labs cloud AWS de formation, machines de simulation.

## Hypothèses de menace (simples, assumées)

| Attaquant | Ce qu’on cherche à rendre cher |
|-----------|--------------------------------|
| Scan opportuniste sur IP FAI | Pas de port métier ouvert sur le WAN |
| Compromission d’un poste LAN | Pivot filtré vers services et admin |
| Vol ou saisie du disque du bastion | Données illisibles au repos |
| Bruteforce SSH / VPN | Clés, ban, pas d’auth faible |
| Défacement du site | WAF + pas d’origine joignable en direct |

On ne prétend pas résister à un attaquant étatique ni à une 0-day chaînée. On prétend appliquer l’hygiène que l’ANSSI décrit comme le socle *sans lequel* la plupart des incidents qu’elle traite arrivent.

## Organisation

Une seule personne : architecture, exploitation, documentation, réaction. C’est une limite (pas de séparation des devoirs) et une contrainte de dimensionnement : chaque service ajouté doit passer le filtre mémoire / disque / temps d’astreinte réel.
