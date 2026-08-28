# OPNsense portfolio sandbox

Atelier **privé** MrDoolux.

Ce dépôt n'est **pas** :
- la source opérateur (`Bastion-Godmode` / artifacts)
- le portfolio public (`Lu-Suy/Opnsense-homelab-security`)

Il sert à reconstruire une vitrine courte (ordre de grandeur : une dizaine de pages),
avant tout push manuel vers Lu-Suy.

**Personne ne merge vers le public depuis ici.** Revue humaine obligatoire.

## État au 28 août 2026

| Dépôt | Visibilité | Rôle |
|---|---|---|
| Source opérateur | Privé | Journal complet, incidents, IP, dual-IP |
| **Ce sandbox** | Privé | Reconstruction vitrine |
| `Lu-Suy/Opnsense-homelab-security` | À passer privé (containment) | Ancienne vitrine trop large |

## Arbo cible

```
README.md
RULES-GIT.md
docs/
  00-index.md
  01-architecture.md
  02-segmentation.md
  03-perimetre-opnsense.md
  04-acces-distant.md
  05-exposition-sans-port.md
  06-ssh-fail2ban.md
  07-chiffrement-sauvegardes.md
  08-visibilite-siem.md
  09-limites-et-hors-scope.md
  10-disclaimer.md
```

Les pages 02–10 sont des stubs. Une seule page pilote est rédigée : `docs/01-architecture.md`.
