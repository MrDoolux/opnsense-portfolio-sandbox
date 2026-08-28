# 08 — Supervision et réaction

Correspondance hygiène ANSSI : superviser, auditer, réagir.

## Enjeu

Un pare-feu sans relecture de logs est un mur sourds. La détection ne remplace pas le filtrage ; elle dit si le filtrage et les postes se comportent comme prévu.

## Choix

Chaîne minimale :

1. Journaux de filtrage et IDS du pare-feu exportés vers un collecteur.
2. Collecteur SIEM all-in-one à l’échelle du lab (une machine, pas un cluster).
3. Agent sur le poste d’administration (endpoint, pas seulement le réseau).
4. Alertes mail sur l’essentiel (bannissements, indisponibilité), pas un fleuve.
5. Tableaux de bord **internes**, jamais publiés via le tunnel vitrine.

Travail encore ouvert : ingestion propre des journaux applicatifs (WAF / conteneurs) dans la même vue. C’est écrit comme dette, pas comme « fait ».

## Réaction

Pas de CERT interne. Procédure réelle = journal d’incident privé + correctif + fiche. Le niveau « playbook SOC » n’est pas revendiqué.

## Limites

- Rétention et capacité disque du collecteur à surveiller (hardware d’abord).
- Un all-in-one sur le bastion mélange supervision et services : atténué par la séparation des plans, pas éliminé.
- Versions, URL, ports, decodeurs : hors dossier.
