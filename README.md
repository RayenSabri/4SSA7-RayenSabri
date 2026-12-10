# Projet DevOps : Gestion des Projets

**Étudiant :** Rayen Sabri · **Classe :** 4SSA7 · **Module :** DevOps (ESPRIT, UP ASI) · **Année :** 2026-2027

Mise en place d'une chaîne DevOps complète autour d'une application **Spring Boot + MySQL** (gestion d'entreprises, d'équipes et de projets), depuis le code source jusqu'à la livraison continue et la supervision.

---

## 🏗️ Architecture

```
                         ┌──────────────────────────── VM Ubuntu 22.04 (Vagrant + VirtualBox) ─────────────────────────────┐
                         │                                                                                                  │
 ┌────────┐   git push   │  ┌─────────┐  build/test  ┌───────┐                                                             │
 │ GitHub │ ───────────► │  │ Jenkins │ ───────────► │ Maven │                                                             │
 └────────┘  pull code   │  └────┬────┘              └───────┘                                                             │
                         │       │ analyse                                                                                  │
                         │       ├────────────► SonarQube (conteneur, :9000) ── Quality Gate                                │
                         │       │                                                                                          │
                         │       │ docker build / push        ┌────────────┐                                                │
                         │       ├──────────────────────────► │ Docker Hub │                                                │
                         │       │                            └────────────┘                                                │
                         │       │ docker compose up                                                                        │
                         │       └────────────► Spring Boot (:8089) ◄──► MySQL 8 (volume persistant)                        │
                         │                                                                                                  │
                         │  Monitoring : Prometheus (:9090) ──► Grafana (:3000)                                             │
                         │               ▲ métriques : Spring Boot (Actuator), Jenkins, VM (node-exporter)                  │
                         └──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

| Outil | Rôle | Accès |
|---|---|---|
| Vagrant + VirtualBox | VM Ubuntu 22.04 (6 CPU, 6 Go RAM), IP `192.168.33.10` | `vagrant up` / `vagrant ssh` |
| Git / GitHub | Gestion du code source | ce dépôt |
| Maven | Build, tests, packaging du backend | `backend/pom.xml` |
| Jenkins | Orchestration du pipeline CI/CD | http://192.168.33.10:8080 |
| SonarQube | Analyse statique, Quality Gate | http://192.168.33.10:9000 |
| Docker / Docker Compose | Conteneurisation et déploiement | `backend/Dockerfile`, `docker-compose.yml` |
| Docker Hub | Registre d'images | [`rayensabri/sabrirayen-4ssa7-projet-devops`](https://hub.docker.com/r/rayensabri/sabrirayen-4ssa7-projet-devops) |
| Prometheus | Collecte des métriques | http://192.168.33.10:9090 |
| Grafana | Tableaux de bord de supervision | http://192.168.33.10:3000 |

---

## 🔄 Pipeline Jenkins (CI/CD)

Défini dans le [`Jenkinsfile`](Jenkinsfile) (job **Pipeline-SonarQube**, *Pipeline script from SCM*, branche `main`) :

| # | Stage | Commande / action |
|---|---|---|
| 1 | **GIT** | Récupération du code depuis GitHub |
| 2 | **Build** | `mvn clean compile` |
| 3 | **Tests** | `mvn test` (rapports JUnit publiés dans Jenkins) |
| 4 | **SonarQube** | Analyse avec `sonar-maven-plugin` (`withSonarQubeEnv('SonarQube')`) |
| 5 | **Quality Gate** | `waitForQualityGate` : le pipeline s'arrête si le Quality Gate échoue (webhook SonarQube → Jenkins) |
| 6 | **Package** | `mvn package -DskipTests`, archivage du `.jar` |
| 7 | **Docker Build** | Image taguée `:<numéro de build>` et `:latest` |
| 8 | **Docker Push** | Publication sur Docker Hub (identifiants via Jenkins Credentials) |
| 9 | **Deploy** | `docker compose up -d` : Spring Boot + MySQL |

**Sécurité :** aucun mot de passe ni token n'est écrit dans le code. Jenkins utilise ses *Credentials* :

| ID Jenkins | Type | Usage |
|---|---|---|
| `sonar-token` | Secret text | Token d'analyse SonarQube |
| `dockerhub` | Username with password | Token d'accès Docker Hub |

Outils configurés dans Jenkins (*Administrer Jenkins → Tools*) : JDK `JAVA_HOME` (Java 21) et Maven `M2_HOME`.

---

## 🐳 Livraison continue avec Docker

- **[`backend/Dockerfile`](backend/Dockerfile)** : image légère `eclipse-temurin:17-jre-alpine` contenant le `.jar`.
- **Nom de l'image** (format `nomprenom-classe-nomProjet`) : `rayensabri/sabrirayen-4ssa7-projet-devops`
- **[`docker-compose.yml`](docker-compose.yml)** :
  - `mysqldb` : MySQL 8, volume persistant `mysql_data`, healthcheck
  - `backend` : démarre après MySQL (`depends_on` + `service_healthy`), exposé sur le port **8089**
  - réseau dédié `projet-net` : le backend joint la base par le nom de service `mysqldb`

```bash
docker compose up -d     # déployer
docker compose ps        # état des conteneurs
docker compose down      # arrêter
```

---

## 📊 Supervision continue (Prometheus + Grafana)

Dossier [`monitoring/`](monitoring) :

- Le backend expose ses métriques grâce à **Spring Boot Actuator + Micrometer** : `/actuator/health`, `/actuator/prometheus`.
- **Prometheus** ([`prometheus.yml`](monitoring/prometheus.yml)) collecte toutes les 15 s :

| Job | Cible | Métriques |
|---|---|---|
| `spring-boot-backend` | `:8089/actuator/prometheus` | JVM, requêtes HTTP, pool de connexions MySQL |
| `jenkins` | `:8080/prometheus/` (plugin *Prometheus metrics*) | builds, durées, échecs |
| `node-exporter` | `node-exporter:9100` | CPU, RAM, disque, réseau de la VM |
| `prometheus` | `localhost:9090` | Prometheus lui-même |

- **Grafana** est provisionné automatiquement (datasource + dashboards dans le dossier *Projet DevOps*) :
  - **JVM (Micrometer)** : application Spring Boot
  - **Node Exporter Full** : VM Ubuntu
  - **Jenkins: Performance and Health Overview**

```bash
cd monitoring
docker compose up -d
```

---

## 🧩 Application

Application de gestion de projets pour une organisation composée d'entreprises, d'équipes et de projets.

| Entité | Description |
|---|---|
| `Entreprise` | Nom et adresse, regroupe plusieurs équipes |
| `Equipe` | Appartient à une entreprise, a un nom et une spécialité, travaille sur plusieurs projets |
| `Projet` | Sujet de travail partagé entre plusieurs équipes |
| `ProjetDetaille` | Détails techniques d'un projet : technologie, coût provisoire, date de début |

```
4SSA7-RayenSabri/
├── backend/            # API REST Spring Boot 4 (Java 17, Maven) + Dockerfile
├── frontend/           # Application Angular 22
├── monitoring/         # Prometheus, Grafana, node-exporter
├── docker-compose.yml  # Déploiement Spring Boot + MySQL
└── Jenkinsfile         # Pipeline CI/CD
```

### Commandes Maven

```bash
cd backend
mvn clean      # supprime le dossier target/
mvn compile    # compile le code source
mvn test       # exécute les tests unitaires (nécessite MySQL sur localhost:3306)
mvn package    # génère target/backend-1.0.0.jar
mvn install    # installe le .jar dans le dépôt local ~/.m2
```

### Endpoints REST

| Ressource | Endpoints |
|---|---|
| `/entreprise` | `GET /all`, `GET /get/{id}`, `POST /add`, `PUT /update`, `DELETE /delete/{id}` |
| `/equipe` | idem + `PUT /assign-entreprise/{equipeId}/{entrepriseId}`, `PUT /assign-projet/{equipeId}/{projetId}` |
| `/projet` | `GET /all`, `GET /get/{id}`, `POST /add`, `PUT /update`, `DELETE /delete/{id}` |
| `/projet-detaille` | idem + `PUT /assign-projet/{pdId}/{projetId}` |

Exemple :

```bash
curl -X POST http://192.168.33.10:8089/entreprise/add \
     -H "Content-Type: application/json" \
     -d '{"nom":"ESPRIT","adresse":"Tunis"}'

curl http://192.168.33.10:8089/entreprise/all
```
