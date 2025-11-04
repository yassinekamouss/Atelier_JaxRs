# Atelier 5 – Backend JAX‑RS (Compte rendu)

Ce dépôt contient un backend RESTful réalisé avec Jakarta EE (JAX‑RS), JPA/Hibernate et CDI. Il expose des endpoints pour gérer des Stations, des Carburants et l’historique des prix (HistoCarb).

## Sommaire
- Présentation et objectifs
- Pile technologique
- Architecture (couches et design)
- Modèle de données (entités JPA)
- API REST (endpoints et exemples)
- Configuration de la persistence (JPA/Hibernate)
- Build et déploiement
- Tests rapides (curl)
- Qualité et vérifications
- Limites et pistes d’amélioration

---

## Présentation et objectifs
L’application fournit une API REST CRUD pour:
- gérer les stations-service (Station)
- gérer les types de carburant (Carburant)
- enregistrer et consulter l’historique des prix par station et par carburant (HistoCarb)

Racine de l’API: `/api` (définie par `HelloApplication` via `@ApplicationPath("/api")`).

## Pile technologique
- Langage: Java 21 (Maven compiler target/source 21)
- Spécifications Jakarta:
  - JAX‑RS (jakarta.ws.rs-api 4.0.0)
  - CDI (jakarta.enterprise.cdi-api 4.1.0)
  - Servlet (jakarta.servlet-api 6.1.0)
  - Transactions (jakarta.transaction-api 2.0.1)
  - JSON-B (jakarta.json.bind-api 3.0.1)
- JPA Provider: Hibernate ORM 7.0.4.Final
- Validation: Hibernate Validator 9.0.1.Final
- Build: Maven, packaging `war`

Remarque: les APIs Jakarta sont déclarées en portée `provided` (attendues du serveur d’application). Choisissez un serveur compatible avec ces versions (Jakarta EE 11, ex.: JAX‑RS 4.0, Servlet 6.1, CDI 4.1). Si vous utilisez un serveur Jakarta EE 10, abaissez les versions d’APIs vers 3.x ou utilisez un serveur compatible EE 11.

## Architecture (couches et design)
- Couche REST (JAX‑RS):
  - `HelloResource` (ping simple)
  - `CarburantResource` (CRUD carburants)
  - `StationResource` (CRUD stations + gestion des prix)
- Couche Service (CDI):
  - `CarburantService`, `StationService`, `HistoCarbService`
  - Gestion de la logique métier et des transactions (`@Transactional`)
- Couche Persistence (JPA):
  - Entités: `Station`, `Carburant`, `HistoCarb`
  - `@PersistenceContext(unitName = "atelier-pu")` pour injecter l’EntityManager

Sérialisation JSON: JSON‑B. Pour éviter la récursion JSON côté relations bi‑directionnelles, `@JsonbTransient` est utilisé (ex.: `Station.historiques`).

## Modèle de données (entités JPA)
- Station
  - `id: Long` (PK)
  - `nom: String`
  - `ville: String`
  - `adresse: String`
  - `historiques: List<HistoCarb>` (OneToMany, LAZY, masqué en JSON via `@JsonbTransient`)
- Carburant
  - `id: Long` (PK)
  - `nom: String`
  - `description: String`
  - `historiques: List<HistoCarb>` (OneToMany, LAZY, `@JsonbTransient`)
- HistoCarb
  - `id: Long` (PK)
  - `date: LocalDate`
  - `prix: double`
  - `station: Station` (ManyToOne)
  - `carburant: Carburant` (ManyToOne)

## API REST (endpoints et exemples)
Base: `/api`

- Hello
  - GET `/hello-world` → 200 OK
    - Réponse: `{ "message": "Hello, World!" }`

- Carburants `/carburants`
  - GET `/` → 200: liste des carburants
  - GET `/{id}` → 200 ou 404 si non trouvé
  - POST `/` → 201: crée un carburant
    - Body JSON minimal: `{ "nom": "Gazole", "description": "Diesel" }`
  - PUT `/{id}` → 200 ou 404
    - Body JSON: `{ "nom": "SP98", "description": "Sans Plomb 98" }`
  - DELETE `/{id}` → 204

- Stations `/stations`
  - GET `/` → 200: liste des stations
  - GET `/{id}` → 200 ou 404
  - POST `/` → 201: crée une station
    - Body JSON: `{ "nom": "Station A", "ville": "Fès", "adresse": "Bd Hassan II" }`
  - PUT `/{id}` → 200 ou 404
    - Body JSON: `{ "nom": "Station A+", "ville": "Fès", "adresse": "Centre" }`
  - DELETE `/{id}` → 204

- Prix par station `/stations/{stationId}/prices`
  - GET `/` → 200: liste des `HistoCarb` d’une station
  - POST `/{stationId}/prices/{carburantId}` → 201 ou 404 (si station/carburant inexistant)
    - Body JSON: `{ "date": "2025-01-01", "prix": 14.99 }`

Codes de retour principaux:
- 200 OK, 201 Created, 204 No Content
- 404 Not Found (ressource absente ou ajout de prix avec ID invalide)

## Configuration de la persistence (JPA/Hibernate)
Fichier: `src/main/resources/META-INF/persistence.xml`
- `persistence-unit` name: `atelier-pu`, `transaction-type="JTA"`
- Provider: `org.hibernate.jpa.HibernatePersistenceProvider`
- DataSource JTA (à déclarer dans le serveur): `java:jboss/datasources/JaxRrsDB`
- Propriétés Hibernate:
  - `hibernate.dialect = org.hibernate.dialect.MySQLDialect`
  - `hibernate.hbm2ddl.auto = update` (création/MAJ automatique du schéma)
  - `hibernate.show_sql = true`, `hibernate.format_sql = true`

À faire côté serveur d’application:
1) Créer la DataSource `java:jboss/datasources/JaxRrsDB` pointant vers votre base MySQL.
2) Installer le driver MySQL (module/ressource selon serveur).
3) Déployer le `.war` généré.

Si vous n’utilisez pas un serveur Jakarta EE compatible JTA, vous pouvez basculer en `RESOURCE_LOCAL` (hors scope de ce projet) et gérer le `DataSource`/driver au sein de l’appli.

## Build et déploiement
Prérequis:
- Java 21 (JDK)
- Maven 3.9+
- Serveur d’application compatible Jakarta EE récent (de préférence compatible Jakarta EE 11: JAX‑RS 4.0, Servlet 6.1, CDI 4.1)

Build Maven:
```bash
mvn clean package -DskipTests
```
Artifact généré: `target/Atelier5_JAX_RS-1.0-SNAPSHOT.war`

Déploiement (généralités):
- Déployer le `.war` sur votre serveur (console d’admin ou dossier `deployments` selon serveur).
- Vérifier que la DataSource JTA est disponible et que les tables se créent (grâce à `hbm2ddl.auto=update`).

## Tests rapides (curl)
Assumons l’app déployée sur `http://localhost:8080/Atelier5_JAX_RS`:

- Ping
```bash
curl -s http://localhost:8080/Atelier5_JAX_RS/api/hello-world
```

- Créer un carburant
```bash
curl -s -X POST http://localhost:8080/Atelier5_JAX_RS/api/carburants \
  -H 'Content-Type: application/json' \
  -d '{"nom":"SP95","description":"Sans Plomb 95"}'
```

- Lister les carburants
```bash
curl -s http://localhost:8080/Atelier5_JAX_RS/api/carburants
```

- Créer une station
```bash
curl -s -X POST http://localhost:8080/Atelier5_JAX_RS/api/stations \
  -H 'Content-Type: application/json' \
  -d '{"nom":"Station A","ville":"Fès","adresse":"Centre"}'
```

- Ajouter un prix pour une station et un carburant (ex.: stationId=1, carburantId=1)
```bash
curl -s -X POST http://localhost:8080/Atelier5_JAX_RS/api/stations/1/prices/1 \
  -H 'Content-Type: application/json' \
  -d '{"date":"2025-01-01","prix":14.99}'
```

- Lister les prix d’une station
```bash
curl -s http://localhost:8080/Atelier5_JAX_RS/api/stations/1/prices
```

## Qualité et vérifications
- Build: Maven génère un WAR. Les API Jakarta sont `provided` et doivent être fournies par le serveur d’appli.
- Transactions: via `@Transactional` (JTA). Les ressources REST délèguent aux services pour la logique et la persistence.
- Sérialisation JSON: JSON‑B. Les relations potentiellement cycliques sont protégées par `@JsonbTransient`.

## Limites et pistes d’amélioration
- OpenAPI/Swagger: ajouter une documentation interactive.
- Validation: ajouter des contraintes Bean Validation sur les DTO/entités (ex.: `@NotNull`, `@Positive`).
- DTO / Mapping: introduire des DTO pour découpler l’API du modèle JPA.
- Filtrage/pagination: pour les listes (stations/carburants), ajouter paramètres de pagination.
- Sécurité: sécuriser les endpoints (Jakarta Security/JWT) si besoin.
- Compatibilité serveur: selon votre serveur, ajuster les versions d’APIs Jakarta (EE 10 vs EE 11).

