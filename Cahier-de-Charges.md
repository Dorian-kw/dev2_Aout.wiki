# Cahier des charges

## 1. Présentation du client
**Client fictif** : Vélocity Solutions : entreprise spécialisée dans les solutions pour augmenter/encourager l’utilisation des vélos en ville.

Elle a été choisie par la ville de Cyclovia pour installer et gérer un réseau de parkings à vélos modernes et bien sur sécurisés.

La ville souhaite offrir à tous ses habitants un service qui aide au stationnement des vélos, tout en limitant les risques de vol et de dégradation.

## 2. Présentation du Contexte du Projet
Ces dernières années, de plus en plus d’habitants de Cyclovia se déplacent à vélo.

Résultat : les places de stationnement classiques sont souvent pleines et les vols de vélos augmentent.
Pour répondre à ce problème, la ville veut mettre en place des parkings à vélos intelligents, reliés à une application mobile.

Cette solution permettra aux cyclistes de savoir en temps réel où il y a de la place, de réserver un emplacement et de sécuriser leur vélo plus facilement.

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

### 4.1 Profil des utilisateurs
- **Cyclistes occasionnels** :  
  Utilisent le service de manière ponctuelle, généralement pour se rendre dans des zones spécifiques (gares, centres commerciaux, universités).  
  Ils recherchent un stationnement disponible rapidement et un paiement simple sans inscription complexe.

- **Cyclistes abonnés** :  
  Utilisent le service régulièrement, souvent dans le cadre de leurs trajets domicile-travail.  
  Ils souhaitent disposer d’un emplacement garanti, d’une sécurité renforcée et d’un suivi de leur usage.

Ces profils partagent un besoin commun : sécuriser leur vélo et gagner du temps, tout en profitant d’une interface simple et rapide à utiliser.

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

# 8 Gestion du projet
Le projet sera mené selon une approche inspirée de la méthode Agile.  
Les étapes de conception, de développement et de tests seront réalisées par itérations courtes, permettant de présenter régulièrement des versions intermédiaires au client pour validation.

**Principes clés :**
- Réunions hebdomadaires avec le client pour suivre l’avancement et ajuster les priorités.
- Démonstrations à la fin de chaque itération pour obtenir des retours concrets.
- Documentation mise à jour en continu pour assurer la traçabilité.
- Livraison rapide d’un Minimum Viable Product (MVP) afin de tester la solution sur le terrain le plus tôt possible.


## 9. Planning
- **Conception** : 1 mois  
- **Développement / intégration** : 2 à 3 mois  
- **Tests & ajustements** : 1 mois  
- **Maintenance initiale** : 6 mois

## 10. Contraintes

### Contraintes légales
- RGPD (Règlement Général sur la Protection des Données) : consentement, droits d’accès / suppression  
- Paiements : conformité PCI-DSS (Payment Card Industry Data Security Standard)  
- Accessibilité : respect WCAG / PMR

### Contraintes techniques
- Connectivité variable, alimentation solaire possible  
- Robustesse (IP65, antivandale)  
- Compatibilité API paiement existantes

## 11. Minimum Viable Product
Le MVP inclut :
- Visualisation des emplacements (libre / occupé)  
- Réservation & déverrouillage via app (ou QR en secours)  
- Paiement ponctuel simple  
- Dashboard de base (statuts, logs)
