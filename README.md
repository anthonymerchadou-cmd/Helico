# Simulateur d'hélicoptère

Jeu 3D dans le navigateur (Three.js).

## Mettre en ligne avec GitHub Pages
1. Créer un dépôt public sur GitHub.
2. « Add file » > « Upload files » : déposer tous les fichiers du dossier à la racine, puis valider.
3. Settings > Pages > « Deploy from a branch », branche `main`, dossier `/ (root)`, puis Save.
4. Après une à deux minutes, le jeu est à l'adresse `https://VOTRE-PSEUDO.github.io/NOM-DU-DEPOT/`.

## Tester sur son ordinateur
Un double-clic sur `index.html` ne charge pas le modèle 3D. Lancer dans ce dossier `python -m http.server`, puis ouvrir http://localhost:8000.

## Commandes (clavier AZERTY)
Z/S collectif · Q/D palonniers · flèches manche cyclique · Espace larguer l'eau · C caméra · H assisté/expert · M son · R recommencer · V vent · P panne moteur · G qualité · B flou de mouvement

## Crédits
Modèle « SA.342M Gazelle » par Jeyhun1985, licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modifié (découpage des rotors, compression).

Moteur : three.js r128 (licence MIT, voir LICENSE-three.txt), réduit aux parties utilisées dans `three-lite.js`.
