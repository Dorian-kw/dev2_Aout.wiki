# Cahier des charges

## 1. Présentation du client
**Client fictif** : Vélocity Solutions, prestataire en solutions de mobilité douce, mandaté par la ville fictive de Cyclovia pour déployer un réseau de parkings vélo intelligents.  
Le besoin provient de la municipalité, préoccupée par la sécurité des vélos, l’optimisation des espaces urbains et le développement de la mobilité durable.

## 2. Présentation du Contexte du Projet
La ville de Cyclovia observe une explosion de l’usage du vélo. Les stationnements sont saturés, et les vols ou dégradations se multiplient.  
Cyclovia souhaite offrir une solution moderne, connectée et sécurisée via des parkings vélos intelligents — pour permettre la réservation, le suivi, l’accès automatisé et la gestion centralisée.

## 3. Objectifs du Projet
L'objectif principal est d'améliorer la sécurité, l’efficacité et l’accès au stationnement vélo grâce à une solution numérique intégrée.  
Le système doit permettre :
- La gestion en temps réel des places
- La sécurisation de l’accès
- Le paiement simplifié
- Le pilotage via un tableau de bord

## 4. Parties prenantes
- **Client** : Vélocity Solutions / Ville de Cyclovia  
- **Prestataires** : Équipe projet (conception, développement, exploitation)  
- **Utilisateurs** : Cyclistes (occasionnels, abonnés)  
- **Exploitants** : Techniciens, agents de maintenance  
- **Fournisseurs** : Matériel smart-parking, prestataires paiement  
- **Autorités** : Collectivité (règlementation), assurances

## 5. Fonctionnalités

### Gestion des places
**Priorité : Très haute**  
**Objectif** : Visualiser en temps réel les places libres, réservées ou occupées.  
- Affichage clair sur carte mobile  
- Couleurs distinctes (vert libre, orange réservé, rouge occupé)  
- Mise à jour en direct < 30 s

### Suivi des entrées / sorties
**Priorité : Très haute**  
**Objectif** : Enregistrer précisément les accès aux emplacements.  
- Logs des ouvertures (app, QR, NFC)  
- Historique consultable

### Réservation d’emplacement
**Priorité : Très haute**  
**Objectif** : Réserver un créneau facilement (ponctuel ou abonnement).  
- Créneau horaire configurable  
- Confirmation via QR ou code PIN

### Paiements
**Priorité : Très haute**  
**Objectif** : Gérer paiement ponctuel ou abonnement.  
- Paiement sécurisé  
- Facturation / historique disponible

### Alertes & notifications
**Priorité : Très haute**  
**Objectif** : Détecter et alerter en cas de problème (saturation, effraction).  
- Notifications mobile  
- Alertes visuelles sur dashboard

### Interface utilisateur
**Priorité : Très haute**  
**Objectif** : Proposer une UX simple et intuitive.  
- Interface épurée, couleurs/icônes faciles  
- Accessible sur mobile et desktop

### Fonctionnement hors ligne / performance
**Priorité : Haute**  
**Objectif** : Assurer robustesse même sans connexion.  
- Stockage local des actions en attente  
- Interface rapide, fluide

### Sécurité des données
**Priorité : Haute**  
**Objectif** : Sécuriser les données sensibles et respecter RGPD.  
- Données chiffrées, logs d’accès, suppression sur demande

## 6. Exigences Non Fonctionnelles
- **Ergonomie & formation** : Appli simple, utilisation possible après < 2 heures de formation  
- **Sécurité** : Protection des données (RGPD), protocoles sécurisés (TLS)  
- **Maintenance** : Code modulaire, documentation technique, mises à jour faciles  
- **Performance** : Temps de réponse API < 2 s, affichage carte < 3 s  
- **Scalabilité** : Architecture cloud prête à devenir multi-sites

## 7. Budget
Budget pilote estimé à **~60 000 €**, couvrant :
- Hardware (racks, serrures, capteurs)  
- Développement (backend, mobile, admin)  
- Tests, installation et maintenance initiale

## 8. Planning
- **Conception** : 1 mois  
- **Développement / intégration** : 2 à 3 mois  
- **Tests & ajustements** : 1 mois  
- **Maintenance initiale** : 6 mois

## 9. Contraintes

### Contraintes légales
- RGPD (Règlement Général sur la Protection des Données) : consentement, droits d’accès / suppression  
- Paiements : conformité PCI-DSS (Payment Card Industry Data Security Standard)  
- Accessibilité : respect WCAG / PMR

### Contraintes techniques
- Connectivité variable, alimentation solaire possible  
- Robustesse (IP65, antivandale)  
- Compatibilité API paiement existantes

## 10. Minimum Viable Product
Le MVP inclut :
- Visualisation des emplacements (libre / occupé)  
- Réservation & déverrouillage via app (ou QR en secours)  
- Paiement ponctuel simple  
- Dashboard de base (statuts, logs)
