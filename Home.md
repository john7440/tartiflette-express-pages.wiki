# Sous le capot de Tartiflette Express

**Français** · [English](English)

[Retour à la vitrine](https://github.com/john7440/tartiflette-express-pages) · [Jouer](https://john7440.github.io/tartiflette-express-pages/)

## Le chrono décide, pas le nombre d’images

Les obstacles sont définis par leur piste, leur couloir, leur type et le moment où ils croisent la luge. Le jeu calcule les rencontres à partir du temps écoulé et les résout dans l’ordre. Si une image s’affiche en retard, un obstacle ne disparaît pas pour autant du calcul. Le temps passé en pause ne compte pas dans la descente. Le jeu se met aussi en pause quand l’onglet est masqué, et le joueur choisit quand reprendre.

## Le dessin de la piste et les règles sont séparés

React affiche la piste en SVG. Les règles suivent séparément le couloir de la luge, la hauteur du saut, les parts restantes et les points. Un rocher peut rapporter **50 points** si la luge est assez haut au moment de la rencontre. Un sapin ne peut pas être franchi en sautant : il faut changer de couloir. Les flèches, les boutons tactiles et les glissements sur la piste déclenchent les mêmes actions.

## Un cadrage qui suit l’écran

La piste est dessinée pour un cadre 3:2. Sur un téléphone en hauteur, au lieu d’étirer l’image, le jeu recalcule la zone visible du dessin : il révèle d’abord du ciel au-dessus des montagnes, puis rogne le décor sur les côtés sans jamais couper les trois couloirs. Sur un écran plus large, il rogne le haut du ciel. Les traits de vitesse s’allongent pour atteindre le bord de l’écran.

## Un record de piste n’est pas un record du parcours

Une piste débloquée peut être rejouée seule pour améliorer son record. Le total du parcours, lui, se construit en partant de la première piste et en choisissant **Continuer** entre les descentes. Le jeu enregistre les records et les déblocages dans le navigateur : ni compte ni classement partagé, et pas de synchronisation entre appareils.

## Une démo sans installation

Vite produit les fichiers statiques servis par GitHub Pages. Ce dépôt est celui de la version jouable, pas le dépôt de développement. Les morceaux, leurs licences et les adaptations des boucles sont détaillés dans les [crédits musicaux](https://github.com/john7440/tartiflette-express-pages/blob/main/CREDITS.md).
