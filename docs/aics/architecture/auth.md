# Authentification

## Constat

La gestion de l'authentification et des autorisations est assurée par l'application **NuxtJS** (Frontend + BFF). Elle se base sur un `access_token` récupéré de Ping Indentity (le fournisseur d'identité du groupe Adeo), mais le Backend **NestJS** ne porte **aucune logique d'autorisation métier** — la vérification des rôles et permissions est entièrement déléguée au BFF.

```mermaid
---
config:
  theme: 'light'
---
graph LR
  user([Utilisateur])
  nuxt["NuxtJS — Frontend + BFF"]
  ping["Identity Provider"]
  be["NestJS — Backend API"]
  devportal["API Gateway"]

  user --> nuxt
  nuxt <--> ping
  nuxt -->|x-gateway-apikey + userId| devportal
  devportal -->|userId| be

  style nuxt fill:#4caf50,color:#fff
  style devportal fill:#5109a9,color:#fff
  style ping fill:#881111,color:#fff
  style be fill:#4287f5,color:#fff
```

### Risques identifiés

**1. Pas de validation des autorisations**

Le principe de défense en profondeur exige que chaque couche valide ses propres prérequis de sécurité, indépendamment des couches en amont. Déléguer 100 % de la logique d'autorisation au BFF crée un single point of failure : contourner ou compromettre le BFF suffit à accéder à l'ensemble des ressources Backend.

Dans notre cas c'est le BFF qui fourni un `userId` censé correspondre à celui de l'utilisateur connecté, mais il est possible de générer un appel avec une clé d'API valide et un autre `userId` et potentiellement récupérer des données d'autres utilisateurs.

**2. Le BFF Nuxt n'est pas et ne sera pas le seul consommateur du Backend**

D'autres clients accéderont au Backend à terme (intégrations tierces et outils d'autres BU). Sans contrôle d'accès natif côté Backend, chaque nouveau client devra ré-implémenter les règles d'autorisation, ampliant le risque d'incohérences et de failles.

```mermaid
---
config:
  theme: 'light'
---
graph LR
  nuxt["NuxtJS BFF<br>(actuel)"]
  b["Client B<br>(futur)"]
  c["Agent IA<br>(futur)"]
  be["Backend API"]

  nuxt -->|"✅ contrôle accès"| be
  b --->|"⚠️ contrôle accès ?"| be
  c --->|"⚠️ contrôle accès ?"| be

  style be fill:#f9a825,color:#000
```

## Bonnes pratiques

**Chaque service doit valider lui-même les autorisations sur les ressources qu'il expose**, quelle que soit la confiance accordée aux couches en amont.

Cela implique de déplacer la vérification des rôles et permissions **dans le Backend**, au niveau de chaque endpoint pour s'assurer que l'appelant dispose d'un token valide et du bon niveau d'autorisation lui permettant de réaliser l'appel.

L'application fournira un token spécifique (`aics_token`) en échange d'un `access_token` valide fourni par l'IdP.

| | Avant | Après |
|---|---|---|
| **Sécurité** | Contrôle au BFF uniquement | Contrôle à chaque couche |
| **Nouveaux clients** | Doivent ré-implémenter les règles | Backend est la source de vérité |
| **Conformité** | Exposition au risque OWASP A01 | Conforme aux meilleures pratiques |

## Flux d'authentification cible

```mermaid
---
config:
  theme: 'light'
---
sequenceDiagram
  autonumber
  actor user as User
  participant fe as Frontend
  participant bff as BFF
  participant ping as Ping Identity
  participant devportal as DevPortal
  participant be as Backend
  participant Pgsql@{ "type" : "database" }

  user->>fe: Access the homepage
  fe->>bff: GET /api/users/me + { aics_token }
  bff->>devportal: GET /users/me + { x-gateway-apikey, aics_token }
  devportal->>be: GET /users/me + { aics_token }
  be-->>devportal: response + claims
  devportal-->>bff: response + claims
  bff-->>fe: response + claims

  alt response.http_code == 401
    fe->>bff: POST /auth/oidc
    bff->>ping: Authorization code flow
    ping-->>bff: access_token + groups
    bff->>devportal: POST /users/login + { x-gateway-apikey, access_token }
    devportal->>be: POST /users/login + { access_token }
    be->>be: verify access_token<br>(issuer, audience, expiration)
    be->>be: Generate a JWT aics_token
    be->>Pgsql: Upsert user + last_activity_at
    Pgsql-->>be: response
    be-->>devportal: aics_token + claims
    devportal-->>bff: aics_token + claims
    bff-->>fe: User is logged
  end
  fe->>fe: store claims in<br>local storage
  fe->>bff: POST /api/image + { params }
  bff-->>devportal: POST /image + { x-gateway-apikey, aics_token, params }
  devportal-->>be: POST /image + { aics_token, params }
  be-->>devportal: response
  devportal-->>bff: response
  bff-->>fe: response
```
