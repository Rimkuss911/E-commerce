# SneakVerse - E-commerce de Sneakers

## Description

SneakVerse est un projet scolaire fictif d'application e-commerce spécialisée dans la vente de sneakers. Cette application démontre les fonctionnalités complètes d'un site e-commerce moderne avec gestion des utilisateurs, catalogue de produits, panier d'achat et interface d'administration.

**⚠️ Important : Il s'agit d'un projet éducatif fictif. Aucune transaction réelle n'est effectuée.**

## Fonctionnalités

### 🏠 Pages principales
- **Accueil** : Page d'accueil avec section héros et produits populaires
- **Catalogue** : Grille de tous les produits disponibles
- **Produit** : Page détaillée avec sélection de taille et ajout au panier
- **Panier** : Gestion des articles avec modification des quantités
- **Commande** : Processus de checkout avec formulaire de livraison
- **Dashboard** : Interface d'administration pour la gestion des produits

### 🔐 Authentification
Système d'authentification simulé avec 3 rôles :
- **Admin** : Accès complet (Dashboard + tout le site)
- **Vendeur** : Accès catalogue + Dashboard (CRUD produits)
- **Client** : Accès uniquement au parcours d'achat

### 📦 Gestion des produits
- Récupération des produits depuis Supabase
- Gestion du stock par taille (hommes 38-46, femmes 36-42, enfants 28-35)
- CRUD complet via le Dashboard
- Mise à jour automatique du stock après achat

### 🛒 Parcours d'achat
- Ajout au panier depuis le catalogue ou la page produit
- Modification des quantités dans le panier
- Processus de checkout avec formulaire de livraison
- Confirmation de commande avec simulation d'email

### 🍪 RGPD
- Bandeau de cookies avec acceptation/refus
- Page de politique de confidentialité complète
- Stockage des préférences en localStorage

## Technologies utilisées

- **Frontend** : Next.js 15, React, TypeScript
- **Styling** : Tailwind CSS v4, shadcn/ui
- **Base de données** : Supabase (PostgreSQL)
- **Authentification** : Simulation locale avec localStorage
- **Déploiement** : Vercel

## Installation

### Prérequis
- Node.js 18+ 
- npm ou yarn
- Compte Supabase (pour la base de données)

### Étapes d'installation

1. **Cloner le projet**
\`\`\`bash
git clone [URL_DU_REPO]
cd sneakverse
\`\`\`

2. **Installer les dépendances**
\`\`\`bash
npm install
\`\`\`

3. **Configuration Supabase**
Les variables d'environnement Supabase sont déjà configurées dans le projet v0.

4. **Lancer le serveur de développement**
\`\`\`bash
npm run dev
\`\`\`

5. **Accéder à l'application**
Ouvrir [http://localhost:3000](http://localhost:3000) dans votre navigateur.

## Comptes de test

### Connexion
- **Admin** : admin@sneakverse.com / password
- **Vendeur** : vendeur@sneakverse.com / password  
- **Client** : client@sneakverse.com / password

### Fonctionnalités par rôle
- **Admin** : Accès complet, gestion des produits, statistiques
- **Vendeur** : Gestion des produits, accès au catalogue
- **Client** : Navigation, ajout au panier, commandes

## Structure du projet

\`\`\`
sneakverse/
├── app/                    # Pages Next.js App Router
│   ├── auth/              # Pages d'authentification
│   ├── api/               # Routes API
│   ├── cart/              # Page panier
│   ├── catalog/           # Page catalogue
│   ├── checkout/          # Page commande
│   ├── dashboard/         # Interface admin
│   ├── privacy/           # Politique de confidentialité
│   └── product/           # Pages produits
├── components/            # Composants React réutilisables
│   ├── ui/               # Composants shadcn/ui
│   ├── navbar.tsx        # Navigation principale
│   ├── footer.tsx        # Pied de page
│   ├── product-card.tsx  # Carte produit
│   └── cookie-banner.tsx # Bandeau RGPD
├── lib/                  # Utilitaires et configuration
│   ├── supabase/         # Configuration Supabase
│   ├── auth.ts           # Authentification simulée
│   ├── products.ts       # Gestion des produits
│   └── types.ts          # Types TypeScript
└── hooks/                # Hooks React personnalisés
    ├── use-auth.ts       # Hook d'authentification
    └── use-cart.ts       # Hook de gestion du panier
\`\`\`

## Base de données

### Tables Supabase
- **Products** : Catalogue des produits avec stock par taille
- **cart** : Panier des utilisateurs (non utilisé dans cette version)
- **profiles** : Profils utilisateurs (non utilisé dans cette version)

### Schéma Products
\`\`\`sql
- id: bigint (PK)
- name: text
- description: text  
- price: numeric
- image_url: text
- category: text
- stock: jsonb (format: {"38": 10, "39": 5, ...})
\`\`\`

## Checklist des fonctionnalités

### ✅ Fonctionnalités implémentées
- [x] Page d'accueil avec section héros et produits populaires
- [x] Catalogue de produits avec grille responsive
- [x] Pages produits détaillées avec sélection de taille
- [x] Système d'authentification avec 3 rôles
- [x] Panier d'achat avec gestion des quantités
- [x] Processus de checkout avec formulaire
- [x] Dashboard admin avec CRUD produits
- [x] Gestion du stock par taille
- [x] Mise à jour du stock après achat
- [x] Bandeau de cookies RGPD
- [x] Politique de confidentialité
- [x] Design responsive
- [x] Intégration Supabase
- [x] Navigation avec état utilisateur
- [x] Confirmation de commande

### 🎨 Design
- [x] Charte graphique noir/blanc/gris avec accents orange
- [x] Logo texte "SneakVerse"
- [x] Interface responsive et moderne
- [x] Composants shadcn/ui cohérents

## Déploiement

L'application peut être déployée sur Vercel :

1. Connecter le repository GitHub à Vercel
2. Les variables d'environnement Supabase sont automatiquement configurées
3. Déploiement automatique à chaque push

## Limitations et améliorations possibles

### Limitations actuelles
- Authentification simulée (pas de vrai backend auth)
- Paiement fictif (pas d'intégration Stripe/PayPal)
- Images de produits en placeholder
- Pas de système de notifications email réel

### Améliorations possibles
- Authentification Supabase Auth réelle
- Intégration de paiement (Stripe)
- Upload d'images pour les produits
- Système de notifications email
- Gestion des commandes et historique
- Système de reviews et notes
- Recherche et filtres avancés

## Support

Pour toute question sur ce projet éducatif :
- Email : contact@sneakverse.com (fictif)
- Documentation : Ce README

---

**Rappel** : SneakVerse est un projet scolaire fictif créé uniquement à des fins éducatives. Aucune transaction commerciale réelle n'est effectuée.
