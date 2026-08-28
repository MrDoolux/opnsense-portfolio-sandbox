# 06 — Exposition applicative

## Enjeu

Un nom de domaine et une vitrine n’obligent pas à être un serveur TCP sur l’IP FAI.

## Choix

1. **Pas de redirection 80/443** sur la box ni sur le WAN du pare-feu.
2. **Tunnel sortant** depuis la zone services vers un edge tiers : les clients parlent à l’edge, pas à l’origine.
3. **WAF / reverse-proxy** devant les hôtes (multisite), pas l’application à nu.
4. L’agent de tunnel tourne avec un compte non privilégié.
5. Les tableaux d’admin et le SIEM ne passent pas par ce canal public.

## Compromis assumé

Dépendance de disponibilité et de politique à l’edge (compte, règles, incident côté tiers). En échange : surface inbound WAN nulle pour le web. Acceptable pour une vitrine. Inacceptable pour y faire circuler l’administration.

## Leçons déjà tirées (sans la recette)

- Un mauvais câblage « racine document » / nom d’hôte casse un multisite plus sûrement qu’un attaquant.
- L’IP source vue par le WAF n’est pas l’IP du client si on oublie la chaîne edge → proxy. Ça se traduit par des 403 et des bans stupides. À traiter comme une exigence d’archi, pas un ticket cosmétique.

Noms d’hôtes de test, fichiers d’ingress, identifiants d’agent : hors dossier.
