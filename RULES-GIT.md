# Règles Git — Horus AIS / Bastion

Date : 28 août 2026

## Comptes

| Compte | Mail | Rôle |
|---|---|---|
| MrDoolux | lsdoolsd@gmail.com | Privé, opérateur, ce sandbox |
| Lu-Suy | ludovic.suy@gmail.com | Portfolio public uniquement |

Le connecteur Grok de ce projet = **MrDoolux**. Il n'a pas le push sur Lu-Suy. C'est voulu.

## Qui écrit où

| Dépôt | Qui écrit | Interdit |
|---|---|---|
| Source privée (Bastion-Godmode / artifacts) | Opérateur + Grok projet | Sanitizer la source |
| `MrDoolux/opnsense-portfolio-sandbox` | Grok (connecteur) + opérateur | Y copier le journal, les captures, les IP réelles |
| `Lu-Suy/Opnsense-homelab-security` | Opérateur **sur AlphaDeck**, identité Lu-Suy | Push Grok, force-push bot, PAT collé au chat |

## Flux

```
source privée (ne pas retravailler pour le public)
    → export volontaire d'une idée / d'une page
        → ce sandbox (réécriture courte)
            → revue humaine du diff
                → push manuel Lu-Suy
```

Le bot ne merge pas. Le bot ne force-push pas `main` public.

## Interdit dans sandbox et public

- Adresses IP réelles, dual-IP, hostnames lab (G4, AlphaDeck, OPT1 nommé comme prod)
- Ports de services d'admin (dashboard SIEM, SSH non standard, etc.)
- Fiches incident, Fail2ban self-ban, VPN grand public du poste, mapper LUKS
- Captures Obsidian (`Pasted image …`), dumps console, peers VPN, tokens tunnel
- Recettes boot (dracut-sshd), decoders SIEM, scripts de backup tels quels
- `Linux_CMD`, Essence, Contexte

## Autorisé (vitrine, ~10 pages)

1. README : ce que c'est / ce que ce n'est pas
2. Architecture (schéma **sans** IP)
3. Segmentation d'interfaces (principes)
4. Périmètre OPNsense vs box FAI
5. Accès distant self-hosted vs mesh SaaS (sans la conf)
6. Exposition web sans ouvrir de port WAN (principe tunnel + WAF)
7. SSH clés + anti brute-force (principe)
8. Chiffrement disque + sauvegarde **testée** (principe)
9. Visibilité : logs firewall → corrélation (pas l'install)
10. Limites, hors scope, disclaimer homelab

## Tokens

- Pas de PAT classique `repo` pour un bot.
- Si token machine un jour : fine-grained, **ce repo seulement**, Contents R/W, pas Admin, expiration courte, jamais collé dans le chat.
- Préférer le connecteur GitHub Grok déjà authentifié MrDoolux.

## Forks

Rendre un dépôt privé **n'efface pas** un fork déjà public. Le snapshot `mr12n21` du 16/08 reste hors de portée.
