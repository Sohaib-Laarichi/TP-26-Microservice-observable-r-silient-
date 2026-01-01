# TP 26 : Microservice observable & résilient avec MySQL + Actuator + Profiles + Wait Strategy + Resilience4j + Multi-instances

## 📋 Vue d'ensemble

Ce projet démontre une architecture microservices **observable** et **résiliente** avec :
- **2 microservices** : `book-service` (3 instances) et `pricing-service`
- **MySQL partagé** pour la cohérence des données entre instances
- **Spring Boot Actuator** pour l'observabilité
- **Resilience4j** (Circuit Breaker + Retry) pour la résilience
- **Spring Profiles** (`dev`, `docker`) pour les différents environnements
- **Wait Strategy** avec healthchecks pour orchestration Docker
- **Verrouillage pessimiste** pour gérer la cohérence du stock

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Docker Compose                          │
│                                                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐       │
│  │ Book Service│ │Book Service │ │Book Service │       │
│  │ Instance 1  │ │ Instance 2  │ │ Instance 3  │       │
│  │  :8081      │ │  :8083      │ │  :8084      │       │
│  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘       │
│        │                │                │              │
│        └────────────────┴────────────────┘              │
│                         │                               │
│                    ┌────▼─────┐                        │
│                    │  MySQL   │                        │
│                    │  :3306   │                        │
│                    └──────────┘                        │
│                         │                               │
│        ┌────────────────┴────────────────┐             │
│        │                                  │             │
│  ┌─────▼──────┐                          │             │
│  │  Pricing   │◄─────────────────────────┘             │
│  │  Service   │  (Circuit Breaker + Retry)             │
│  │   :8082    │                                        │
│  └────────────┘                                        │
└─────────────────────────────────────────────────────────┘
```

---

## 🚀 Technologies utilisées

### Backend & Frameworks
- **Spring Boot 3.2.1** (book-service) / **4.0.1** (pricing-service)
- **Java 17**
- **Spring Data JPA** - Persistence et gestion des entités
- **MySQL 8.4** - Base de données partagée
- **H2** - Base de données en mémoire pour développement

### Résilience & Observabilité
- **Resilience4j 2.2.0** - Circuit Breaker, Retry patterns
- **Spring Boot Actuator** - Health checks, métriques, info endpoints

### Conteneurisation
- **Docker & Docker Compose** - Orchestration multi-conteneurs
- **Maven** - Build et gestion des dépendances
- **Eclipse Temurin 21** - JRE pour conteneurs

---

## 📦 Microservices

### 1️⃣ Book Service (3 instances)
Service principal pour gérer les livres avec support multi-instances.

**Port(s)** :
- Instance 1 : `8081`
- Instance 2 : `8083`
- Instance 3 : `8084`

**Fonctionnalités** :
- ✅ CRUD des livres (Create, Read)
- ✅ Emprunt de livres avec décrémentation du stock
- ✅ Verrouillage pessimiste (`PESSIMISTIC_WRITE`) pour éviter les conflits de stock
- ✅ Communication résiliente avec le pricing-service
- ✅ Profils Spring : `dev` (H2) et `docker` (MySQL)

**Endpoints** :
- `GET /api/books` - Lister tous les livres
- `POST /api/books` - Créer un nouveau livre
- `POST /api/books/{id}/borrow` - Emprunter un livre
- `GET /actuator/health` - Health check
- `GET /actuator/info` - Informations du service

**Features clés** :
- **Circuit Breaker** : Protection contre les défaillances du pricing-service
- **Retry** : 3 tentatives avec 300ms de délai entre chaque
- **Fallback** : Retourne un prix de 0.0 si pricing-service est indisponible
- **Stockage MySQL partagé** : Les 3 instances partagent la même base de données

### 2️⃣ Pricing Service
Service de tarification avec simulation de pannes aléatoires.

**Port** : `8082`

**Fonctionnalités** :
- ✅ Calcul de prix par bookId
- ✅ Simulation de pannes aléatoires (30% de probabilité)
- ✅ Param `?fail=true` pour forcer une panne (tests de résilience)

**Endpoints** :
- `GET /api/prices/{bookId}` - Obtenir le prix d'un livre
- `GET /api/prices/{bookId}?fail=true` - Forcer une erreur
- `GET /actuator/health` - Health check

---

## ⚙️ Configuration Resilience4j

### Circuit Breaker
```yaml
resilience4j:
  circuitbreaker:
    instances:
      pricing:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50          # Ouvre si >50% d'échecs
        waitDurationInOpenState: 10s      # Attend 10s avant half-open
        permittedNumberOfCallsInHalfOpenState: 2
```

### Retry
```yaml
resilience4j:
  retry:
    instances:
      pricing:
        maxAttempts: 3
        waitDuration: 300ms
```

---

## 🗄️ Base de données

### MySQL Configuration
- **Database** : `bookdb`
- **User** : `bookuser`
- **Password** : `bookpass`
- **Port** : `3306`

### Schéma Book
```sql
CREATE TABLE book (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(120) NOT NULL UNIQUE,
  author VARCHAR(80) NOT NULL,
  stock INT NOT NULL
);
```

### Verrouillage pessimiste
Pour éviter les conditions de course lors de l'emprunt concurrent :
```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select b from Book b where b.id = :id")
Optional<Book> findByIdForUpdate(@Param("id") Long id);
```

---

## 🏃 Lancement du projet

### Prérequis
- Docker et Docker Compose installés
- Ports 3306, 8081, 8082, 8083, 8084 disponibles

### Démarrage
```bash
# Cloner le projet et naviguer dans le répertoire
cd TP-26-Microservice

# Lancer tous les services
docker-compose up --build

# Attendre que tous les healthchecks passent au vert
# Les services démarrent dans l'ordre :
# 1. MySQL
# 2. Pricing Service
# 3. Book Service (3 instances)
```

### Arrêt
```bash
docker-compose down

# Avec suppression des volumes (données MySQL)
docker-compose down -v
```

---

## 🧪 Démonstrations

### 1. Données partagées (même MySQL)

#### Créer un livre via instance 1
```bash
curl -X POST http://localhost:8081/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Clean Code","author":"Robert Martin","stock":5}'
```
![etape 4 créer un livre](https://github.com/user-attachments/assets/5bcef1e8-0b82-47a4-9bf7-12bd68fcba16)

#### Lire via instance 2
```bash
curl http://localhost:8083/api/books
```
<img width="907" height="669" alt="image" src="https://github.com/user-attachments/assets/bde602ec-d568-4e40-bedc-4ab370f3c1d4" />

#### Lire via instance 3
```bash
curl http://localhost:8084/api/books
```
![lire via instance 3](https://github.com/user-attachments/assets/8b35d7f8-48b6-4f27-a782-04c0d9058b90)

✅ **Résultat** : Toutes les instances voient les mêmes données grâce à MySQL partagé.

---

### 2. Stock cohérent (verrou DB)

Test de concurrence : emprunts simultanés sur plusieurs instances

```bash
# Emprunt via instance 1
curl -X POST http://localhost:8081/api/books/1/borrow

# Emprunt via instance 2 (concurrent)
curl -X POST http://localhost:8083/api/books/1/borrow
```

![1](https://github.com/user-attachments/assets/19478cba-f8e5-42a5-ab02-de6907df6b69)

![2](https://github.com/user-attachments/assets/55c1eba9-c423-4c3a-8888-f1a84e3c4806)

✅ **Résultat** : Le verrouillage pessimiste garantit qu'un seul emprunt est traité à la fois, évitant ainsi la survente.

---

### 3. Résilience : pricing down (fallback)

Simulation d'une panne du pricing-service :

```bash
# Forcer une erreur dans pricing-service
curl "http://localhost:8082/api/prices/1?fail=true"

# Emprunter un livre pendant que pricing est down
curl -X POST http://localhost:8081/api/books/1/borrow
```

![3](https://github.com/user-attachments/assets/379aa342-031f-44e6-b9c2-9a27fe14caeb)

✅ **Résultat** : Le Circuit Breaker active le fallback, retournant un prix de `0.0` au lieu de bloquer la requête.

---

## 🔍 Observabilité avec Actuator

### Health Checks
```bash
# Book Service
curl http://localhost:8081/actuator/health

# Pricing Service
curl http://localhost:8082/actuator/health
```

### Exemple de réponse
```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "MySQL",
        "validationQuery": "isValid()"
      }
    },
    "diskSpace": {
      "status": "UP"
    },
    "ping": {
      "status": "UP"
    }
  }
}
```

---

## 🐳 Docker Compose Features

### Wait Strategy avec Health Checks
Les services démarrent dans l'ordre grâce aux dépendances et healthchecks :

```yaml
depends_on:
  mysql:
    condition: service_healthy
  pricing-service:
    condition: service_healthy
```

### Health Check MySQL
```yaml
healthcheck:
  test: ["CMD-SHELL", "mysqladmin ping -h localhost -uroot -prootpass --silent"]
  interval: 5s
  timeout: 3s
  retries: 20
```

### Health Check Services
```yaml
healthcheck:
  test: ["CMD-SHELL", "curl -fsS http://localhost:8081/actuator/health || exit 1"]
  interval: 5s
  timeout: 3s
  retries: 20
```

---

## 📝 Profils Spring

### Profil `dev` (par défaut)
- Base de données H2 en mémoire
- Pricing service sur `localhost:8082`

### Profil `docker`
- MySQL distant sur `mysql:3306`
- Pricing service sur `pricing-service:8082`
- Activé automatiquement dans Docker via `SPRING_PROFILES_ACTIVE=docker`

---

## 📊 Patterns implémentés

| Pattern | Description | Implémentation |
|---------|-------------|----------------|
| **Circuit Breaker** | Évite la propagation des erreurs en cascade | Resilience4j avec fallback |
| **Retry** | Retente automatique sur échec temporaire | 3 tentatives avec 300ms de délai |
| **Pessimistic Locking** | Verrouillage DB pour éviter les conflits | `@Lock(PESSIMISTIC_WRITE)` |
| **Health Check** | Vérification de l'état des services | Spring Actuator |
| **Wait Strategy** | Démarrage orchestré avec dépendances | Docker Compose `depends_on` |
| **Multi-instance** | Scalabilité horizontale | 3 instances de book-service |
| **Shared Database** | Cohérence des données | MySQL partagé entre instances |

---

## 🎯 Objectifs pédagogiques

Cette TP illustre :
1. ✅ **Scalabilité horizontale** avec plusieurs instances d'un même service
2. ✅ **Cohérence des données** avec MySQL partagé et verrouillage pessimiste
3. ✅ **Résilience** avec Circuit Breaker et Retry patterns
4. ✅ **Observabilité** avec Spring Actuator
5. ✅ **Configuration multi-environnement** avec Spring Profiles
6. ✅ **Orchestration Docker** avec wait strategy et healthchecks
7. ✅ **Communication inter-services** résiliente (REST + Resilience4j)

---

## 🛠️ Structure du projet

```
TP-26-Microservice/
├── book-service/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/bookservice/
│   │       │   ├── domain/Book.java
│   │       │   ├── repo/BookRepository.java
│   │       │   ├── service/BookService.java
│   │       │   ├── service/PricingClient.java
│   │       │   ├── web/BookController.java
│   │       │   └── BookServiceApplication.java
│   │       └── resources/
│   │           ├── application.yml
│   │           ├── application-dev.yml
│   │           └── application-docker.yml
│   ├── Dockerfile
│   └── pom.xml
├── pricing-service/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/pricingservice/
│   │       │   ├── web/PricingController.java
│   │       │   └── PricingServiceApplication.java
│   │       └── resources/
│   │           └── application.yml
│   ├── Dockerfile
│   └── pom.xml
├── docker-compose.yml
└── README.md
```

---

## 📚 Références

- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [Resilience4j Documentation](https://resilience4j.readme.io/)
- [Spring Profiles](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.profiles)
- [Docker Compose Healthcheck](https://docs.docker.com/compose/compose-file/compose-file-v3/#healthcheck)
- [JPA Locking](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#locking)

---

## 👨‍💻 Auteur

TP réalisé dans le cadre du module Microservices - 5IIR
