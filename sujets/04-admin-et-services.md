# Ne pas mélanger l’admin et les services

Une machine peut servir un site et se faire piloter. Ce n’est pas une raison pour que les deux usent la même porte.

Chez moi les services ont une porte. L’admin a une autre porte. Les règles ne sont pas les mêmes. Le site public ne voit pas l’écran de supervision.

Sur un vrai datacenter on irait plus loin : un poste rien que pour admin, un câble rien que pour admin. Ici c’est un lab, une personne. La séparation est logique, pas physique. C’est écrit pour pas se raconter d’histoires.

**Ce que je ne publie pas :** les deux adresses, les ports d’admin.
