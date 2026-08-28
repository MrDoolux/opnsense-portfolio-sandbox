# Homelab de défense — vue recruteur

**Ludovic Suy-Denis** — Administrateur d’infrastructures sécurisées.

Ceci n’est **pas** le journal de bord (44 fiches, captures, incidents).
Ceci est la vue montrable : ce qui a été construit, pourquoi, jusqu’où.

## En une phrase

SI personnel derrière OPNsense : zones séparées, déni par défaut, **aucun port métier ouvert sur le WAN**, publication web par tunnel sortant + WAF, admin distant par VPN self-hosted, bastion chiffré et sauvegardé, SIEM sur les logs pare-feu + agent poste.

## État

| Couche | État |
|--------|------|
| Pare-feu / cloisonnement / IDS passif | Opérationnel |
| Publication web (tunnel + WAF) | Opérationnel |
| VPN admin sur le pare-feu | Opérationnel |
| SSH clés + anti brute-force | Opérationnel |
| Chiffrement + backups testés | Opérationnel |
| SIEM + syslog pare-feu + agent | Opérationnel — dette : logs applicatifs |

Maturité socle ~90 %. Une personne. Hardware mini-PC, pas un datacenter.

## Ce que ce dépôt contient

Dossier d’architecture (`docs/01` à `docs/11`) : enjeux, cloisonnement, admin, nomadisme, exposition, chiffrement, supervision, MCS, couverture hygiène ANSSI (auto-évaluation, **pas** une homologation).

## Ce que ce dépôt ne contient pas

Adresses, ports d’admin, peers VPN, captures console, scripts, incidents nominatifs.

## Limites à dire en entretien

Pas de station d’admin dédiée. IDS encore en détection. Pas de SLA. Pas un SOC.
