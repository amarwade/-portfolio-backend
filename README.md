# API du portfolio

API REST Spring Boot de mon [portfolio](https://portfolio-frontend-azure-three.vercel.app/). Elle sert la liste des projets et reçoit les messages du formulaire de contact. L'interface est dans le dépôt [portfolio-frontend](https://github.com/amarwade/portfolio-frontend).

En production : API sur Render, base PostgreSQL sur Neon, frontend sur Vercel.

## Aperçu

![Appels à l'API en production : lecture publique d'un projet, nombre de projets, puis ajout refusé sans jeton (403)](docs/captures/api.webp)

<p align="center"><sub>Lecture publique des projets ; l'ajout d'un projet sans jeton est refusé (403)</sub></p>

## Routes

| Méthode | Route | Accès | Rôle |
| --- | --- | --- | --- |
| `GET` | `/api/projects` | public | Liste des projets |
| `POST` | `/api/projects` | rôle `ADMIN` (jeton JWT) | Ajoute un projet |
| `POST` | `/api/contact` | public | Enregistre un message de contact et prévient par e-mail et Discord |
| `POST` | `/api/auth/login` | public | Échange identifiant et mot de passe contre un jeton JWT |

Le message de contact est validé avant d'être enregistré : nom (100 caractères au plus), e-mail valide, sujet (120) et message (2 000), tous obligatoires.

## Sécurité

- Spring Security : chaque requête protégée porte un jeton JWT (`Authorization: Bearer …`), vérifié par un filtre
- Mots de passe des comptes hachés avec BCrypt, rôles lus en base (table `app_user`)
- Ajout de projets réservé au rôle `ADMIN`
- Aucun secret dans le code : base de données, clé JWT, SMTP et webhook Discord sont lus dans les variables d'environnement
- Une erreur d'envoi d'e-mail ou une limite de débit Discord n'empêche pas l'enregistrement du message

## Stack

Java 17, Spring Boot 3.3 (Web, Data JPA, Security, Validation, Mail), PostgreSQL, JWT, JUnit 5 et Mockito, Docker.

```
src/main/java/com/portfolio/backend/
├── controller/   # routes REST : projets, contact, authentification
├── service/      # logique : projets, messages, notifications
├── repository/   # accès aux données (Spring Data JPA)
├── model/        # entités Project, ContactMessage, User
├── security/     # configuration Spring Security, génération et lecture des JWT
├── composant/    # filtre JWT
├── config/       # données initiales
└── exception/    # réponses d'erreur homogènes
```

## Lancer en local

Prérequis : JDK 17 (la version visée, utilisée aussi par l’image Docker) et une base PostgreSQL.

1. Copier `.env.example` en `.env` et renseigner au moins `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` et `JWT_SECRET`.
2. Exporter ces variables dans le terminal (Spring Boot ne lit pas `.env` tout seul), puis lancer :

```bash
./mvnw spring-boot:run
```

L'API écoute sur le port `SERVER_PORT` (8081 par défaut).

| Variable | Rôle |
| --- | --- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Connexion PostgreSQL |
| `JWT_SECRET`, `JWT_EXPIRATION_MS` | Signature et durée de vie des jetons |
| `MAIL_ENABLED`, `MAIL_TO`, `MAIL_FROM`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | Envoi d'un e-mail à chaque message de contact |
| `APP_DISCORD_WEBHOOK` | Notification Discord à chaque message (facultatif) |
| `DDL_AUTO`, `SHOW_SQL` | Comportement de Hibernate |

## Tests

```bash
./mvnw test
```

Tests des services (Mockito) et du contrôleur des projets (`@WebMvcTest`), sans base de données ni service externe.

Avec un JDK plus récent que 17 (testé avec le JDK 25), Lombok et Mockito fournis par Spring Boot 3.3 ont besoin de ces options :

```bash
./mvnw test -Dlombok.version=1.18.42 -Dmaven.compiler.proc=full -DargLine="-Dnet.bytebuddy.experimental=true"
```

## Docker

```bash
docker build -t portfolio-backend .
docker run -p 8080:8080 -e SERVER_PORT=8080 -e DB_URL=… -e DB_USERNAME=… -e DB_PASSWORD=… -e JWT_SECRET=… portfolio-backend
```
