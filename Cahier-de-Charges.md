# Cahier des Charges 

Cahier des charges pour un Système de Gestion du Parking

Demande de Mr. Stationneur - Le 17/10/23

# 1. Présentation du client
M. Antoine Stationneur est le propriétaire d'un parking à plusieurs étages situé au cœur de la ville de Stationville. Depuis plusieurs années, il gère seul toutes les opérations, de la surveillance des places disponibles à la gestion des paiements, en passant par le suivi des entrées et sorties des véhicules. Suite à des problèmes logistiques, il commence à réaliser que son système pourrait être optimisé, et souhaiterait adopter une solution logicielle pour améliorer la gestion de son parking.


# 2. Présentation du Contexte du Projet
M. Antoine Stationneur est le gérant d’un parking à plusieurs étages situé à Stationville. Actuellement, il gère l’ensemble des opérations de son parking manuellement, incluant la surveillance des places disponibles, la gestion des paiements, et le suivi des entrées et sorties des véhicules. Cependant, la gestion manuelle présente des limites en termes de précision, de temps et d'efficacité. Dans cette optique, M. Stationneur souhaite déployer une solution logicielle pour automatiser et simplifier ces processus.

# 3. Objectifs du Projet
L'objectif principal de ce projet est de simplifier la gestion quotidienne du parking tout en offrant au gérant un contrôle total sur les opérations via une interface intuitive et réactive. Le système doit non seulement simplifier les tâches administratives mais aussi assurer une gestion fluide de l'occupation, des paiements et des abonnés, tout en permettant un suivi détaillé des statistiques de fréquentation.

# 4. Parties prenantes
Client : M. Antoine Stationneur

Prestataires : LADRIÈRE Guillaume - Kwizera Dorian - TRUONG Timothy (Groupe 2TL2-8)

Utilisateurs : M. Stationneur (gérant) ainsi que ses employés.


# 5. Fonctionnalités
### Gestion des places
Priorité : Très haute

Objectif : Permettre une gestion en temps réel des places disponibles, et afficher l'état d'occupation des différents niveaux du parking.
* Visualisation en temps réel de l'occupation du parking et des différents étages
* Mise en évidence des places réservées et libres (couleurs différenciées : vert pour libre, rouge pour occupée, orange pour réservée)
* Alerte en cas de saturation de l'un des étages ou du parking (80% et 95% de remplissage)

### Suivi des entrées et sorties
Priorité : Très haute

Objectif : Assurer un suivi précis des véhicules entrants et sortants afin de maintenir une gestion en temps réel de l’occupation du parking.

* Enregistrement manuel des entrées et sorties avec identification des véhicules par plaque d’immatriculation
* Mise à jour automatique de l’état des places et de la fréquentation du parking après chaque enregistrement
* Accès rapide à l’historique des entrées et sorties pour un suivi détaillé

### Gestion des paiements
Priorité : Très haute

Objectif : Calcul automatique des paiements en fonction du temps passé dans le parking et enregistrement des transactions.

* Calcul automatique du montant dû en fonction du temps de stationnement
* Saisie manuelle du paiement effectué (en espèces ou par carte)
* Affichage du montant à payer lors de la sortie d’un véhicule
* Génération d’un historique des paiements et possibilité d’exporter ces données en rapport financier

### Alertes et notifications
Priorité : Très haute

Objectif : Informer les employés et le gérant des états critiques du parking (ex : parking presque plein, places réservées).

* Alertes visuelles en temps réel pour indiquer les niveaux de remplissage du parking et des étages
* Notifications de places réservées ou occupées pour éviter toute confusion
* Bannières ou notifications contextuelles lors de la saturation de l'espace de stationnement

### Historique des véhicules
Priorité : Haute

Objectif : Permettre une traçabilité complète des véhicules pour vérifier les paiements et résoudre des incidents.

* Accès à un historique détaillé des véhicules entrants/sortants, avec possibilité de recherche par plaque d’immatriculation
* Consultation de l’historique des paiements et des erreurs potentielles dans les transactions

### Rapport financier et de fréquentation
Priorité : Haute

Objectif : Fournir des rapports statistiques sur la fréquentation et les paiements pour améliorer la gestion et les décisions à long terme.

* Génération automatique de rapports financiers quotidiens/mensuels
* Suivi des périodes de forte ou basse fréquentation pour adapter les ressources du parking

### Gestion des abonnés et réservations
Priorité : Moyenne

Objectif : Gérer les abonnés et leurs places réservées, avec des fonctionnalités automatiques pour les remises et réservations.

* Système de gestion des abonnés avec possibilité d’ajouter ou de supprimer des abonnés
* Réservation manuelle de places pour les abonnés avec indication sur l’interface
* Application automatique de remises pour les abonnés réguliers à la sortie (réduction de 20%)

### Ergonomie et Interface
Priorité : Très haute

Objectif : Développer une interface simple, intuitive et réactive, facile à utiliser pour des employés ayant des compétences bureautiques de base.

* Interface épurée avec des informations claires et facilement accessibles
* Système de couleurs et d'icônes pour une consultation rapide des données (places libres, occupées, réservées)
* Menu simple pour une gestion rapide des entrées, sorties, et paiements
* Conception adaptée à un écran standard de PC, sans animations complexes, pour une réactivité maximale

### Performances et fonctionnement hors ligne
Priorité : Haute

Objectif : Le logiciel doit être performant, stable, et ne nécessiter aucune connexion internet.

* Fonctionnement local sans besoin d’internet
* Optimisation des ressources pour assurer la fluidité de l’application sur des ordinateurs standards
* Sauvegarde automatique des données pour éviter toute perte en cas de panne

### Sécurité des données
Priorité : Haute

Objectif : Assurer la confidentialité, l’intégrité et la disponibilité des données relatives aux véhicules, paiements, abonnés et rapports.

* Sécurisation des données sensibles avec possibilité de sauvegarde manuelle
* Respect des normes de confidentialité et conformité au RGPD pour les données des abonnés
* Mise en place d’un système de logs pour assurer la traçabilité des actions effectuées dans le système

# 6. Exigences Non Fonctionnelles
* Ergonomie et formation : L’interface doit être simple et intuitive. La formation des employés devra être rapide (moins de 2 heures).
* Sécurité et protection des données : Le système doit offrir une sécurité renforcée pour éviter toute perte ou fuite de données sensibles.
* Maintenance : Le logiciel doit être facile à maintenir et à mettre à jour, sans nécessiter de compétences avancées en informatique.

# 7. Budget
Le budget est estimé à 19 000 €, couvrant le développement, les tests et la maintenance initiale.

# 8. Planning
Conception : 1 mois

Développement : 2 à 3 mois

Tests et ajustements : 1 mois

Maintenance initiale : 6 mois

# 9. Contraintes
### Contraintes légales
**Protection des données personnelles (RGPD)** : Respecter le RGPD en obtenant le consentement des utilisateurs et en sécurisant leurs données personnelles.

**Paiements électroniques** : Respect des normes PCI-DSS pour sécuriser les informations bancaires et fournir des reçus.

**Accessibilité** : Conformité aux normes d'accessibilité pour les personnes à mobilité réduite (PMR) et aux WCAG pour les applications web/mobile.

**Conditions d’utilisation** : Rédiger des conditions générales pour les utilisateurs définissant leurs droits et obligations.

### Contraintes techniques
**Sécurité** : Utilisation de protocoles sécurisés (HTTPS), protection contre les attaques courantes et sauvegardes régulières des données.

**Interopérabilité** : Le système doit être compatible avec les équipements existants (barrières, capteurs) et les API de paiement (Stripe, PayPal).

**Scalabilité** : Le système doit supporter un nombre élevé d’utilisateurs et d’interactions sans perte de performance.

**Maintenance** : Prévoir des mises à jour régulières et une documentation technique pour faciliter la maintenance.

# 10. Minimum Viable Product
Le MVP du projet de gestion de parking permet de suivre l'occupation des places, d'enregistrer les entrées et sorties des véhicules, et de gérer les paiements de manière automatisée.

### Fonctionnalités principales :
* **Suivi des emplacements** : Les emplacements sont gérés comme "disponibles" ou "occupés". Lors de l'entrée ou de la sortie d'un véhicule, l'état des emplacements est mis à jour.

* **Entrée et sortie des véhicules** : Lors de l'entrée, un emplacement libre est assigné au véhicule, et son immatriculation est validée. Lors de la sortie, le temps de stationnement est utilisé pour calculer les frais.

* **Calcul des frais** : Les frais sont calculés en fonction de la durée de stationnement, et le paiement est enregistré avec la méthode choisie.

* **Alertes de capacité** : Le système avertit lorsque le parking atteint 80% et 95% de sa capacité.

* Rapports : Un rapport génère un aperçu des véhicules stationnés, des paiements et des méthodes de paiement utilisées.

**Interface et évolutions** :

Le MVP utilise une interface simple en ligne de commande, avec une gestion claire et intuitive des véhicules et des paiements. Les fonctionnalités futures pourraient inclure la gestion des abonnements, la réservation en ligne, et une interface graphique plus avancée.

# URL Conversation avec Client
[https://chatgpt.com/share/6710f713-4284-8004-8a5e-c42bbdaa7a50](https://chatgpt.com/share/6710f713-4284-8004-8a5e-c42bbdaa7a50)
