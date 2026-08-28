# 09 — Maintien en condition de sécurité et inventaire

## Enjeu

La majeure partie des incidents que l’ANSSI cite comme évitables vient d’un parc non inventorié ou non à jour. Le lab n’échappe pas à la règle.

## Choix

- Inventaire matériel écrit (pare-feu, bastion, poste, lab).
- Mises à jour OS du bastion et du pare-feu traitées comme une opération (ordre : backup, update, regen initrd si besoin, vérifier tunnel / WAF / collecteur).
- Conteneurs du WAF suivis en version, pas « latest oublié ».
- Avant d’ajouter un service : vérifier la version courante *et* la RAM/CPU réels.

## Preuves

Fenêtres de maintenance déjà vécues (noyau, regen des images de boot, upgrade WAF) avec correctifs documentés dans le journal privé.

## Trous honnêtes

- Pas de veille CVE industrialisée avec ticket systématique (rappel opérateur + revue, pas un outil SOAR).
- Pas de SBOM signé livrable à chaque build.
- Poste Windows d’admin : durcissement et patchs à maintenir au même rythme que le bastion — c’est le maillon souvent négligé.
