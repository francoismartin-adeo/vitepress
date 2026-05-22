# Eléments non fonctionnels

## Besoins non fonctionnels (NFR)
Les besoins non fonctionnels décrivent les contraintes de qualité et les propriétés systémiques de l'application.

| ID | Catégorie | Exigence | Métrique | Valeur cible | Contexte d'application | Priorité | ADR |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-001 | Sécurité | Le système doit permettre l'authentification via Single Sign-On (SSO) pour améliorer l'expérience utilisateur. | - | - | [FR-UPL-01](./functional_requirements.md#FR-UPL-01) | Elevée | - |

Catégories des NFR:
- Performance
- Sécurité
- Disponibilité
- Maintenabilité
- Scalabilité
- Ergonomie

## Contraintes

Le projet subit plusieurs contraintes qui imposent des choix :

| ID | Type de Contrainte | Description | Origine de la Contrainte |
| -- | -- | -- | -- |
| <a name="C-001"></a>C-001 | Technique / Imposée | Le projet doit obligatoirement utiliser le système d'authentification centralisé de l'entreprise (Ping Identity) pour gérer l'identité et les accès des utilisateurs. | Stratégie IT Groupe / Politique de Sécurité |
