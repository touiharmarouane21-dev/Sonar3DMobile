# Sonar 3D Mobile — V2

Prototype web mobile qui émet un balayage sonore (chirp), enregistre le microphone, détecte des retours par corrélation et affiche un nuage de points 3D approximatif.

## Mise en ligne sur GitHub Pages

1. Décompresse `sonar3d-mobile-v2.zip`.
2. Crée un dépôt GitHub nommé `Sonar3D-Mobile`.
3. Ajoute `index.html` et `README.md` à la racine du dépôt.
4. Dans **Settings → Pages**, choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`.
5. Ouvre l'adresse HTTPS générée depuis ton téléphone.
6. Autorise le microphone. La boussole est facultative.

## Nouveautés de la V2

- Corrélation normalisée avec réduction des pics très rapprochés.
- Bande de balayage 1,8–6,5 kHz, plus accessible à de nombreux haut-parleurs de téléphone que les ultrasons.
- Réglage du seuil et de la portée maximale.
- Réglage manuel du cap et lecture de la boussole lorsque disponible.
- Position manuelle en 3D.
- Nuage de points et traits reliant chaque point à sa position de mesure.
- Sauvegarde/chargement d'une session dans le navigateur (`localStorage`).
- Export CSV et export PLY (nuage de points 3D).

## Méthode d'utilisation

1. Active le micro.
2. Place-toi dans une pièce calme et vise une surface réfléchissante.
3. Lance « Émettre + écouter ».
4. Tourne le téléphone d'environ 30 à 45 degrés et recommence.
5. Pour changer de position, utilise les boutons de déplacement manuel.
6. Répète les mesures, puis exporte en CSV ou PLY.

## Limites importantes

Le temps aller-retour d'un écho permet d'estimer une distance : `d = c × Δt / 2`, avec `c ≈ 343 m/s`. Mais le délai ne donne pas la direction d'arrivée. Cette version place donc les retours sur l'axe du téléphone : c'est une hypothèse, pas une localisation mesurée. La boussole donne un cap, pas une pose 3D complète. La position reste manuelle. Les haut-parleurs, micros, filtres audio du système, réverbération et bruit peuvent provoquer des erreurs ou des faux retours.

Ce prototype n'est ni un télémètre certifié, ni un scanner architectural, ni un dispositif de sécurité. Les données PLY représentent un nuage de points estimés, pas un modèle de murs fermé.

## Pour une V3 plus scientifique

Il faudra notamment :
- mesurer/calibrer le délai entre lecture et capture audio ;
- distinguer la réponse directe des échos avec une méthode robuste ;
- collecter des mesures à plusieurs poses connues ;
- estimer la direction d'arrivée (plusieurs microphones ou plusieurs récepteurs) ;
- intégrer une vraie estimation de pose par ARKit/ARCore ou une autre source de tracking.
