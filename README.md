# Site 1re Enseignement Scientifique — Joris Caccamo

## Contenu du dossier
- `index.html` : page principale du site (autonome et synchronisée avec `cours.json`).
- `cours.json` : données des thèmes, chapitres, PDF de cours dédiés par chapitre, couleurs et séances.
- `assets/logo.png` : ton logo intégré dans l'en-tête et le pied de page.

## Personnalisation rapide dans `cours.json`
1. **Nom & établissement :** modifie `"professeur"` et `"etablissement"` en haut de `cours.json` pour indiquer le nom exact de ton lycée.
2. **PDF de cours d'un chapitre :** renseigne `"coursPdf"` dans l'objet du chapitre concerné. Ils s'affichent dans l'encadré dédié **« Cours du chapitre »**, séparés des documents de chaque séance.
3. **Couleurs par chapitre :** chaque chapitre utilise `"couleur"`, `"couleurSoft"` et `"couleurBordure"` pour appliquer une identité chromatique distincte.
4. **Mise en ligne :** dépose `index.html`, `cours.json` et le dossier `assets/` sur GitHub Pages ou Netlify.
