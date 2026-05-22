# Besoins fonctionnels (FR)

Les besoins fonctionnels décrivent ce que le système doit faire, du point de vue des acteurs qui l'utilisent.

### Catégorisation d'assets

| ID | Acteur (En tant que...) | Action (Je veux...)| Objectif (Afin de...)| Règles métier & contraintes | Résultat attendu |
| --- | --- | --- | --- | --- | --- |
| <a name="FR-UPL-01"></a>FR-UPL-01 | Utilisateur | Accéder au tableau de bord de l'application | Utiliser les fonctionnalités |
| FR-UPL-01 | Utilisateur | Sélectionner un univers cible avant de démarrer un upload | Associer les assets au bon univers dans DAMEO | Le champ univers est obligatoire ; l'upload ne peut pas démarrer si aucun univers n'est sélectionné | Le bouton « Upload » est désactivé tant qu'aucun univers n'est sélectionné |
| FR-UPL-02 | Utilisateur | Déposer des fichiers par glisser-déposer ou via le sélecteur de fichiers | Initier le traitement d'un batch d'assets | Les fichiers sont validés à l'ajout (type MIME, taille, nombre) ; un identifiant de signature unique est généré par fichier pour détecter les doublons | Les fichiers valides sont ajoutés à la file d'attente d'upload ; les fichiers invalides déclenchent un message d'erreur explicite |
| FR-UPL-03 | Utilisateur | Consulter le rapport détaillé d'un batch | Vérifier le résultat de la catégorisation IA pour chaque asset | - | Les détails de catégorisation de chaque asset du batch sont affichés (type, catégorie, sous-catégories, style, langues, personnes, description par langue) |
| FR-UPL-04 | Système | Envoyer un email de génération du rapport de catégorisation | Informer l'utilisateur que la catégirisation de ses assets est terminée | L'email est envoyé lorsque le traitement di batch est terminé. | L'utilisateur reçoit un email d'information dans sa boîte de réception. |
| FR-UPL-05 | Utilisateur | Supprimer un rapport de catégorisation | Nettoyer l'historique des batches non pertinents | La suppression n'est autorisée que si le rapport ne contient aucun asset associé (protection anti-suppression accidentelle) ; le bouton est désactivé si le statut est `pending` | Le rapport est supprimé si vide ; une erreur est retournée si des assets y sont encore rattachés |
