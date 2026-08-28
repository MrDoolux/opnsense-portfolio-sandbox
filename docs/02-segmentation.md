# Segmentation

Un seul réseau plat « tout le monde parle à tout le monde », c'est simple le jour J et pénible le jour où un poste se fait avoir.

## Pourquoi couper

- Un PC du salon n'a pas à joindre le tableau de supervision.
- Un conteneur web n'a pas à être sur le même segment que le poste d'admin.
- Une machine de test peut casser sans emporter le pare-feu.

## Règle de circulation

Default-deny entre zones. On ouvre un flux parce qu'on en a besoin (mises à jour, DNS, admin depuis le LAN), pas parce que « ça pingait ».

Les flux admin (SSH, interfaces de management) partent du LAN de confiance et s'arrêtent là où on les attend. Les flux « service web » ne servent pas de raccourci vers l'admin.

## Ce qu'on ne publie pas ici

Ni les noms d'interfaces, ni les sous-réseaux réels, ni la liste des alias. La source privée garde le plan opérable. Ici on garde le *pourquoi*.
