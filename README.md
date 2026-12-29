# Sonar 3D Mobile V3 — scan continu

## Ce que fait cette version
- Émet des chirps répétés à cadence réglable pendant le scan.
- Écoute le microphone en continu.
- Analyse des fenêtres audio successives par corrélation normalisée.
- Ajoute des points 3D au fil des échos détectés.
- Utilise le cap du téléphone lorsque la boussole est disponible.
- Permet de régler la cadence, la sensibilité et la portée.
- Exporte le nuage en PLY et les données en CSV.

## Installation GitHub Pages
1. Décompresse l'archive.
2. Envoie `index.html` et `README.md` à la racine d'un dépôt GitHub.
3. Va dans Settings → Pages.
4. Choisis Deploy from a branch, `main`, `/(root)`.
5. Ouvre l'adresse HTTPS sur ton téléphone.
6. Autorise le micro, puis l'orientation si le navigateur le demande.

## Utilisation
1. Active microphone + audio.
2. Active l'orientation.
3. Démarre le scan continu.
4. Pivote lentement le téléphone à 360 degrés.
5. Arrête le scan et exporte le nuage de points.

## Limites scientifiques
Le son est émis de façon répétée, mais la reconstruction 3D reste approximative. Le délai entre émission et réception fournit une distance, pas une direction d'arrivée. Cette version utilise le cap du téléphone comme approximation de la direction du point, et le traitement audio du téléphone peut perturber la détection. Le premier pic de corrélation n'est pas nécessairement le trajet direct ; le délai de lecture/capture n'est pas calibré. Les points peuvent donc être faux, dupliqués ou mal placés. Un seul microphone ne suffit pas à localiser l'angle d'arrivée d'une réflexion.

Pour obtenir un vrai scanner 3D, il faudra une calibration audio, une mesure de pose plus robuste et une méthode de localisation angulaire (réseau de microphones, plusieurs haut-parleurs, ou capteur de profondeur/AR). Ce projet est un prototype expérimental, pas un instrument de mesure.
