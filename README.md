# E-SCHOOL

**Le savoir à portée de main** — plateforme éducative pour les élèves du Burkina Faso, de la 6e à la Terminale.

## Démarrage

- Node.js 20+
- `npm install`
- `npm run dev`
- `npm run build`

## Version actuelle sans Supabase

Cette version fonctionne en mode local dans le navigateur avec localStorage. Les comptes, cours et paramètres sont conservés uniquement sur l'appareil et le navigateur utilisés. Il ne s'agit pas d'une authentification sécurisée ni d'une base de données partagée. Ne pas y stocker de données personnelles sensibles ni utiliser le mode administrateur local en production.

L'espace administrateur de démonstration sert à tester la création et la publication des cours. Les fichiers joints sont limités à 2 Mo et stockés localement. Le quiz intégré est un exemple de démonstration, pas un contenu scolaire officiel.

## Déploiement Vercel

Framework Vite, commande de build `npm run build`, dossier de sortie `dist`. Aucun secret ou service externe n'est requis.

## Classes configurées

6e, 5e, 4e, 3e, Seconde, Première A, Première D, Terminale A et Terminale D. Les séries A et D ont des identifiants distincts. Les matières initiales sont associées uniquement aux classes concernées.

## Évolutions indispensables avant ouverture publique

Ajouter un backend avec authentification sécurisée, base de données partagée, stockage de fichiers et autorisations côté serveur. Compléter la gestion CRUD des classes/matières, les favoris, l'historique de progression et les évaluations configurables. Mettre en place des sauvegardes et une politique de confidentialité.
