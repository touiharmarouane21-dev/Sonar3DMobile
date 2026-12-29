# Sonar 3D Mobile — V1

Prototype web qui émet un court balayage sonore (chirp), enregistre le microphone, cherche les échos par corrélation et affiche des points dans une scène 3D.

## Lancer avec GitHub Pages

1. Crée un dépôt GitHub, par exemple `sonar3d-mobile`.
2. Ajoute `index.html` et `README.md` à la racine.
3. Dans **Settings → Pages**, choisis **Deploy from a branch**, puis `main` et `/ (root)`.
4. Ouvre l'adresse HTTPS fournie par GitHub Pages sur ton téléphone.
5. Autorise le microphone et, si possible, les données d'orientation.
6. Tiens le téléphone à hauteur constante. Fais une mesure, tourne le téléphone, avance de 25 cm avec les boutons de déplacement, puis recommence.

## Fonctionnement

- Le navigateur joue un chirp de 4,2 à 9,8 kHz.
- Le micro enregistre le signal.
- Une corrélation avec le chirp émis repère des arrivées similaires.
- Le premier pic est pris comme son direct ; les pics suivants sont traités comme des échos.
- La distance est estimée par `d = c × Δt / 2`, avec `c = 343 m/s`.
- Les points sont placés dans la direction de visée estimée du téléphone.

## Limites à connaître

Cette V1 est un démonstrateur, pas un scanner 3D fiable. Un téléphone avec un seul haut-parleur et un seul microphone ne mesure pas à lui seul la direction d'arrivée des réflexions. Le programme suppose donc que les échos détectés sont dans l'axe du téléphone, ce qui peut créer de faux points. La position est déplacée avec les boutons : le suivi inertiel d'un téléphone seul dérive rapidement et ne suffit pas à reconstruire un trajet précis.

Les haut-parleurs et micros de téléphones filtrent parfois les fréquences, et les systèmes audio du navigateur peuvent ajouter des délais ou du traitement. Les résultats varient selon le modèle, la pièce, les surfaces et le bruit ambiant. Ne pas utiliser les distances comme mesures de sécurité ou de construction.

## Dépannage

- Le microphone exige généralement HTTPS ou `localhost`.
- Si aucun écho n'est détecté, essaie une pièce calme, vise un mur à 1–3 m et ajuste la sensibilité.
- Désactive les appareils audio Bluetooth pour éviter une mauvaise sélection de micro ou de sortie.
- Le navigateur peut limiter les mesures lorsque l'écran est verrouillé.
- La boussole dépend des autorisations et du navigateur. Les déplacements manuels restent disponibles.

## Suite possible

V2 : calibration du délai audio, filtrage des faux pics, meilleure estimation de pose, sauvegarde de sessions et export PLY/OBJ. Une vraie reconstruction géométrique nécessitera plusieurs positions connues et une méthode permettant d'estimer la direction des échos (réseau de micros, plusieurs haut-parleurs ou capteur de profondeur/AR).
