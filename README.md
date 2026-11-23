# Éval EPS

Application web pour créer des grilles d'évaluation en EPS à partir des programmes (cycle 3 et cycle 4), noter les élèves par degré d'acquisition et exporter les notes vers Pronote.

- Site statique : un seul fichier `index.html`, sans étape de build.
- Comptes et données : Supabase (projet `eval-eps`, région Paris). Chaque enseignant n'accède qu'à ses propres données (Row Level Security sur la table `public.items`).
- Hébergement : Vercel (aucune configuration particulière, `vercel.json` ajoute seulement des en-têtes de sécurité).

## Après le premier déploiement

Dans Supabase → Authentication → URL Configuration, renseigner l'adresse du site comme **Site URL** (et l'ajouter aux **Redirect URLs**), pour que les liens de confirmation et de mot de passe oublié reviennent sur le site.
