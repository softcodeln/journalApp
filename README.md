# Journal App

A **Spring Boot** REST API for a personal **journal**. Users sign up, log in with a **JWT**, and keep private journal entries, each tagged with a mood. It stores data in **MongoDB** and caches with **Redis**. A weekly **scheduled job** works out each user's most common mood and sends it to them by **email**, through **Kafka**. A weather greeting comes from an external **weather API**, and the API is documented with **Swagger / OpenAPI**.

My first Spring Boot project, built while following the *Engineering Digest* Spring Boot series.

---

## ✨ Features

| Area | Details |
|------|---------|
| **Authentication** | Sign up and log in. A successful login returns a JWT, and `JwtFilter` checks the `Authorization: Bearer <token>` header on each request. |
| **Authorization** | `/journal/**` and `/user/**` need a login, `/admin/**` needs `ROLE_ADMIN`, and `/public/**` is open. |
| **Journal entries** | Create, read, update and delete your own entries: `title`, `content`, `date`, and `sentiment` (`HAPPY`, `SAD`, `ANNOY` or `ANXIOUS`) |
| **Weekly mood email** | Every Sunday at 9 AM (`@Scheduled`), the most common mood from each opted-in user's last 7 days of entries is published to the Kafka topic `weekly-sentiments`. A consumer sends the email. If Kafka is unavailable, the email is sent directly with JavaMail. |
| **Weather greeting** | `GET /user` replies "Hi <user>, Weather feels like …". The weather comes from an external API and is cached in **Redis** for 5 minutes. |
| **App config cache** | `AppCache` loads key/value settings (such as the weather API URL) from MongoDB. It reloads every 10 minutes, or on demand through `/admin/clear-app-cache`. |
| **Custom queries** | `UserRepositoryImpl` uses `MongoTemplate` with `Criteria` to find users with a valid email who opted in to mood analysis. |
| **API docs** | Swagger UI through springdoc-openapi, with endpoints grouped into Public, User, Journal and Admin. |
| **Logging** | Logback writes to the console and to rolling files (`journalApp.log`, 10 MB per file, 10 files kept). |
| **Profiles** | `dev` and `prod` (`application-dev.yml` / `application-prod.yml`) |
| **Tests** | JUnit 5 and Mockito: parameterized tests with `@ArgumentsSource`, and tests for the services, repository, Redis, email and scheduler |

---

## ⚙️ Tech Stack

- Java 8
- Spring Boot 2.7: Web, Security, Data MongoDB, Data Redis, Mail
- Spring Kafka
- JJWT 0.12
- springdoc-openapi (Swagger UI)
- MongoDB (Atlas), Redis (Redis Cloud), Apache Kafka
- Lombok
- JUnit 5, Mockito
- Maven

---

## 📂 Project Structure

```
journalApp/src/main/java/net/engineeringdigest/journalApp/
├── controller/    PublicController, UserController, JournalEntryController, AdminController
├── service/       JournalEntryService, UserService, UserDetailsServiceImpl, WeatherService,
│                  RedisService, EmailService, SentimentAnalysisService, SentimentConsumerService
├── repository/    UserRepository, JournalEntryRepository, ConfigJournalAppRepository, UserRepositoryImpl
├── entity/        User, JournalEntry, ConfigJournalAppEntity   (MongoDB documents)
├── scheduler/     UserScheduler       (weekly mood email, cache refresh)
├── cache/         AppCache            (config loaded from MongoDB)
├── filter/        JwtFilter
├── utils/         JwtUtil
├── config/        SpringSecurity, RedisConfig, SwaggerConfig
├── dto/ model/ enums/ api/response/
└── JournalApplication.java
```

---

## 📡 API Endpoints

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| `GET` | `/public/health-check` | Public | Returns `Ok` |
| `POST` | `/public/signup` | Public | `{ userName, password, email, sentimentAnalysis }` |
| `POST` | `/public/login` | Public | `{ userName, password }`. Returns a JWT. |
| `GET` | `/user` | User | Greeting with the weather |
| `PUT` | `/user` | User | Change your username or password |
| `DELETE` | `/user` | User | Delete your account |
| `GET` | `/journal` | User | List your entries |
| `POST` | `/journal` | User | Create an entry |
| `GET` | `/journal/id/{id}` | User | Get an entry |
| `PUT` | `/journal/id/{id}` | User | Update an entry |
| `DELETE` | `/journal/id/{id}` | User | Delete an entry |
| `GET` | `/admin/all-users` | Admin | List all users |
| `POST` | `/admin/create-admin-user` | Admin | Create an admin |
| `GET` | `/admin/clear-app-cache` | Admin | Reload `AppCache` |

**Swagger UI:** http://localhost:8080/swagger-ui.html

### Example
```bash
curl -X POST localhost:8080/public/signup -H "Content-Type: application/json" \
  -d '{"userName":"lucky","password":"pass","email":"lucky@example.com","sentimentAnalysis":true}'

TOKEN=$(curl -s -X POST localhost:8080/public/login -H "Content-Type: application/json" \
  -d '{"userName":"lucky","password":"pass"}')

curl -X POST localhost:8080/journal -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"Day 1","content":"Learned Spring Boot!","sentiment":"HAPPY"}'
```

---

## 🚀 Running Locally

**Prerequisites:** JDK 8 or later, MongoDB, Redis, and Kafka on `localhost:9092`. Kafka is only needed for the weekly mood email.

1. **Set the environment variables** that the `dev` profile reads:
   ```bash
   export REDIS_HOST=localhost
   export REDIS_PASSWORD=...
   export JAVA_EMAIL=you@gmail.com
   export JAVA_EMAIL_PASSWORD=<gmail-app-password>
   export WEATHER_API_KEY=<weather-api-key>
   ```
2. **Point MongoDB at your instance** with `spring.data.mongodb.uri`. The database is `journaldb`.
3. **Add the weather API URL** to the `config_journal_app` collection, as a document with `key: "weather_api"` and a `value` that uses the `<city>` and `<apiKey>` placeholders.
4. **Start the app:**
   ```bash
   cd journalApp
   mvn spring-boot:run
   ```

### Tests
```bash
mvn test
```

---

## 📝 Notes

- JWTs expire after 5 hours. `JwtUtil`'s comment says "5 minutes", but the code sets `1000 * 60 * 60 * 5` ms.
- Keep the MongoDB URI and the JWT signing key out of source control, and supply them through environment variables.
