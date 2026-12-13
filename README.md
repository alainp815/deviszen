# DevisZen — MVP

## Lancer l'application
1. Décompressez le dossier.
2. Ouvrez `index.html` dans un navigateur récent (Chrome, Edge, Firefox ou Safari).
3. Ajoutez les informations de votre entreprise dans « Mon entreprise ».
4. Ajoutez un client, puis créez un devis ou une facture.
5. Le bouton « Voir » permet d'imprimer ou d'enregistrer le document en PDF via la boîte d'impression du navigateur.

## Ce que contient ce MVP
- Tableau de bord (encaissé, en attente, nombre de documents et clients)
- Carnet de clients
- Création de devis et factures simples
- Statuts : brouillon, envoyé, payée, en retard
- Impression / PDF
- Générateur de messages commerciaux
- Export JSON des données

## Limites importantes
- Version prototype locale : les données restent dans le navigateur utilisé (localStorage).
- Pas encore de comptes utilisateurs, synchronisation cloud, envoi d'e-mails, paiement en ligne ni abonnement.
- Le MVP ne calcule pas la TVA et ne garantit pas la conformité des factures aux règles belges ou à celles d'un autre pays. Faites valider les modèles et mentions obligatoires par un comptable avant usage professionnel.
- Faites régulièrement une sauvegarde JSON.

## Plan de mise en ligne à 0 €
1. Valider le besoin avec 5 à 10 indépendants et recueillir leurs retours.
2. Publier le prototype sur un hébergement statique gratuit (par exemple GitHub Pages ou Cloudflare Pages).
3. Créer une page d'attente et proposer une offre « fondateur » à 9,90 €/mois, sans encaisser avant d'avoir mis en place un vrai stockage sécurisé, des comptes et une facturation.
4. Pour une vraie version SaaS : ajouter authentification, base de données multi-utilisateurs, sauvegardes, gestion TVA configurable, conformité locale, puis paiements récurrents via un prestataire (frais possibles).
5. Ne pas promettre l'automatisation des relances tant qu'un système d'envoi avec consentement et contrôle n'est pas développé.
