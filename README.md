# RentalSystem

API REST Spring Boot pour une application de **location de voitures** : gestion du parc de véhicules, des clients et des réservations, avec une authentification déléguée à **Keycloak** (OAuth2 / JWT).

Ce dépôt contient le **backend**. Le frontend Angular qui consomme cette API se trouve dans [RentalSystemAngular](https://github.com/SaadEssfali/RentalSystemAngular).

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.0-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-OAuth2%20%2F%20JWT-6DB33F?logo=springsecurity&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-OAuth2-4D4D4D?logo=keycloak&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

## Fonctionnalités

- **Véhicules** : consultation du catalogue et du détail d'une voiture (accès public), ajout, modification et suppression.
- **Réservations** : création (statut initial `pending`), consultation, mise à jour, liste des réservations d'un client identifié par son ID Keycloak.
- **Statistiques client** : nombre total de réservations et nombre de réservations `canceled`, `pending` et `scheduled`.
- **Clients** : consultation et mise à jour du profil (par ID ou par ID Keycloak), suppression logique (l'état du client passe à `supprimé`).
- **Inscription** : enregistrement en base d'un utilisateur déjà créé dans Keycloak (`/user/register`).
- **Administration** : nombre total de réservations et de clients, chiffre d'affaires total, montant dépensé par client, mise à jour du statut d'une réservation, ajout/modification de véhicules.
- **Sécurité** : API stateless protégée par des JWT émis par Keycloak ; les rôles sont extraits de `resource_access` (client `springboot-app`) ou de `realm_access` et préfixés par `ROLE_`.

## Stack technique

| Domaine | Technologie |
|---|---|
| Langage | Java 17 |
| Framework | Spring Boot 3.3.0 (Web, Data JPA, Validation) |
| Sécurité | Spring Security, OAuth2 Resource Server (JWT), Keycloak |
| Base de données | MySQL (driver `mysql-connector-j`), Hibernate (`ddl-auto=update`) |
| Documentation API | springdoc-openapi 2.1.0 |
| Outils | Lombok, Maven Wrapper |

## Architecture

Architecture en couches classique : `controllers` → `services` → `repository` (Spring Data JPA) → MySQL.

```
src/main/java/com/system/RentalSystemSpringboot/
├── RentalSystemSpringbootApplication.java
├── config/          # SecurityConfig, CorsConfig, JwtConverter (rôles Keycloak)
├── controllers/     # Voiture, Reservation, Client, User, Admin (+ Test)
├── services/        # Logique métier
├── repository/      # Interfaces JPA + requêtes JPQL (comptages, sommes)
├── models/          # Utilisateur (héritage JOINED) → Client, Admin ; Voiture ; Reservation
├── DTO/             # UserDTO
└── exceptions/      # GlobalExceptionHandler
```

Modèle de données :
- `Utilisateur` (nom, prénom, email, téléphone, `keycloakId`, état…) avec la sous-classe `Client` (CIN, numéro de permis, adresse, ville, code postal).
- `Voiture` (immatriculation, marque, modèle, prix par jour, statut, kilométrage, carburant, carrosserie, transmission, nombre de sièges/portes…).
- `Reservation` liée à une `Voiture` et à un `Client` (dates de début/fin, statut, kilométrage, prix total).

## Endpoints API

Toutes les routes sont préfixées par le context path **`/api/v1`** (ex. `http://localhost:8080/api/v1/voiture/voitures`).

Sauf mention contraire, un jeton JWT Keycloak (`Authorization: Bearer <token>`) est requis.

### Véhicules — `/voiture` (public)

| Méthode | Route | Description |
|---|---|---|
| GET | `/voiture/voitures` | Liste des voitures |
| GET | `/voiture/{voitureid}` | Détail d'une voiture |
| POST | `/voiture` | Ajouter une voiture |
| PUT | `/voiture/{idvoiture}` | Modifier une voiture |
| DELETE | `/voiture/{idvoiture}` | Supprimer une voiture |

### Réservations — `/reservation`

| Méthode | Route | Description |
|---|---|---|
| GET | `/reservation` | Toutes les réservations |
| GET | `/reservation/{id}` | Détail d'une réservation |
| POST | `/reservation` | Créer une réservation (statut `pending`) |
| PUT | `/reservation/{idreservation}` | Modifier une réservation |
| GET | `/reservation/client/{keycloakId}` | Réservations d'un client |
| GET | `/reservation/client/{keycloakId}/reservation/count` | Nombre de réservations du client |
| GET | `/reservation/client/{keycloakId}/reservation/countcanceled` | Nombre de réservations annulées |
| GET | `/reservation/client/{keycloakId}/reservation/countpending` | Nombre de réservations en attente |
| GET | `/reservation/client/{keycloakId}/reservation/countscheduled` | Nombre de réservations planifiées |

### Clients — `/client`

| Méthode | Route | Description |
|---|---|---|
| GET | `/client` | Liste des clients (rôle `admin`) |
| GET | `/client/{id}` | Client par ID |
| GET | `/client/keycloackid/{keycloakId}` | Client par ID Keycloak |
| POST | `/client` | Créer un client |
| PUT | `/client/{id}` | Modifier un client |
| PUT | `/client/update/{keycloakId}` | Modifier un client via son ID Keycloak |
| DELETE | `/client/{id}` | Suppression logique |

### Utilisateurs — `/user`

| Méthode | Route | Description |
|---|---|---|
| POST | `/user/register` | Enregistrer un utilisateur (public) |

### Administration — `/admin`

| Méthode | Route | Description |
|---|---|---|
| GET | `/admin/reservations` | Toutes les réservations |
| GET | `/admin/reservation/totalreservation` | Nombre total de réservations |
| GET | `/admin/reservation/totalrevenue` | Chiffre d'affaires total |
| PUT | `/admin/reservation/statutupdate` | Mettre à jour une réservation (statut) |
| GET | `/admin/clients` | Liste des clients |
| GET | `/admin/client/totalnumber` | Nombre total de clients |
| GET | `/admin/{clientId}/balance-spent` | Montant total dépensé par un client |
| POST | `/admin/voitures/add` | Ajouter une voiture |
| PUT | `/admin/voitures/update` | Modifier une voiture |

Des routes de test `/test/user` et `/test/admin` permettent de vérifier les rôles `user` et `admin`.

## Prérequis

- Java 17+
- Maven 3.9+ (ou le wrapper `mvnw` fourni)
- MySQL 8
- Keycloak, accessible sur `http://localhost:8081`, avec un realm `rental-system` et un client `springboot-app` (rôles `user` / `admin`)

## Installation et lancement

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/SaadEssfali/RentalSystem.git
   cd RentalSystem
   ```
2. Créer la base MySQL `RentalSystem` (les tables sont générées par Hibernate au démarrage) :
   ```sql
   CREATE DATABASE RentalSystem;
   ```
3. Adapter `src/main/resources/application.properties` à votre environnement :
   - `spring.datasource.url`, `spring.datasource.username`, `spring.datasource.password`
   - `spring.security.oauth2.resourceserver.jwt.issuer-uri` (par défaut `http://localhost:8081/realms/rental-system`)
   - `jwt.auth.converter.resource-id` (par défaut `springboot-app`)
4. Démarrer Keycloak sur le port 8081 avec le realm configuré.
5. Lancer l'application :
   ```bash
   ./mvnw spring-boot:run      # Linux / macOS
   mvnw.cmd spring-boot:run    # Windows
   ```
   L'API est alors disponible sur `http://localhost:8080/api/v1`.

Le CORS autorise les origines `http://localhost:4200` et `http://localhost:4202` (frontend Angular).

Tests :
```bash
./mvnw test
```

Documentation OpenAPI : springdoc est inclus, l'interface Swagger UI se trouve normalement sur `http://localhost:8080/api/v1/swagger-ui/index.html` (la configuration de sécurité actuelle ne l'exclut pas de l'authentification).

## Pistes d'amélioration

- Externaliser les identifiants de base de données (variables d'environnement ou profils Spring).
- Restreindre par rôle les routes `/admin` et les opérations d'écriture sur `/voiture`.
- Ouvrir l'accès à la documentation Swagger et ajouter des tests d'intégration.

## Auteur

**Saad Essfali** — [github.com/SaadEssfali](https://github.com/SaadEssfali)
