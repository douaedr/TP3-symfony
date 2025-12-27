Ce TP a porté sur la mise en œuvre des fonctionnalités fondamentales du framework Symfony pour la création d'une application de gestion d'événements.

1. Architecture et Routage
Mise en place d'un contrôleur principal (DefaultController) gérant les différentes sections de l'application.
Configuration de routes dynamiques pour l'affichage des listes et des détails (utilisation de slugs pour les URLs).

2. Gestion des Données (Doctrine ORM)
Modélisation et manipulation des entités Evenement, Lieu et Participant.
Récupération de données depuis la base de données via les Repositories.
Implémentation de la persistance des données pour l'ajout de nouveaux événements.

3. Interface Utilisateur (Twig)
Création d'un template de base (base.html.twig) pour assurer la cohérence visuelle.
Développement de vues spécifiques pour l'affichage des listes (événements, lieux) et des formulaires.
Intégration de composants CSS pour une interface responsive et ergonomique.

4. Formulaires
Utilisation du composant Form de Symfony pour la saisie de données.
Gestion de la soumission et de la validation des formulaires côté serveur.