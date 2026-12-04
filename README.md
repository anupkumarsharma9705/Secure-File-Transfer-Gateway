# 🔐 SFTG — Secure File Transfer Gateway

A full-stack secure file sharing platform built with **Java Spring Boot** and **React**. It combines JWT authentication with DB-backed token revocation, optional VirusTotal malware scanning, audit logging, and expiring share links.

> **Swagger UI:** [https://sftg-backend.onrender.com/swagger-ui/index.html](https://sftg-backend.onrender.com/swagger-ui/index.html)

> ⚠️ **Note on Live Demo:** Backend is hosted on Render free tier. First load may take 60–90 seconds to wake up. Virus scanning uses the VirusTotal API and is disabled unless `VIRUSTOTAL_API_KEY` is set — uploads still work with scanning skipped.

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Security Design](#-security-design)
- [API Endpoints](#-api-endpoints)
- [Database Schema](#-database-schema)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Docker Deployment](#-docker-deployment)
- [Cloud Deployment](#-cloud-deployment)
- [Project Structure](#-project-structure)
- [Key Engineering Decisions](#-key-engineering-decisions)
- [Portfolio & Resume Evidence](PORTFOLIO.md)
- [Author](#-author)

---

## ✨ Features

### Security
- 🔐 **JWT Authentication** with DB-backed token blacklisting (survives server restarts)
- 📧 **Email OTP Verification** via Brevo API before account activation
- 🔒 **BCrypt Password Hashing** with secure salting
- 🛡️ **Rate Limiting** on sensitive endpoints using Bucket4j token bucket algorithm
- 🦠 **Virus Scanning** — VirusTotal v3 API (hash lookup, upload only unknown files; lightweight, no local scanner)
- 🔍 **MIME Type Detection** via Apache Tika (content-based, not extension-based)
- 🚫 **Executable File Blocking** — rejects .exe, .sh, .bat uploads
- 🛡️ **Path Traversal Protection** on all file operations

### File Management
- 📁 **Secure File Upload** with size validation (max 100MB)
- ⏳ **Auto File Expiry** — files automatically deleted after 1 hour
- 🗑️ **Scheduled Cleanup** — removes expired files and all associated data every 5 minutes
- 💾 **Local Disk Storage** - configurable upload directory, persisted through the compose `uploads_data` volume

### Sharing
- 🔗 **Expiring Share Links** — UUID tokens, expire in 1 hour; the recipient must be signed in
- 📊 **Download Limits** — maximum 5 downloads per share link
- 📋 **Download Audit** — records the downloader and timestamp for each share download
- 📱 **QR Code Generation** for share links

### Monitoring & Audit
- 📊 **Audit Log** — login/logout record IP address and User-Agent; file actions record actor and timestamp
- 📈 **Global Statistics** — total users, uploads, downloads
- 👤 **User Profile Dashboard** — complete activity history

### Engineering Quality
- ✅ **127 backend tests** across 18 classes (0 skipped), **90.4% line coverage** (686/759) and **81.0% branch coverage** (149/184); JaCoCo gate set at 80% line coverage
- ✅ **5 Pact consumer contract tests** and **12/12 Docker Compose smoke assertions**
- ✅ **GitHub Actions CI** covers backend tests, contracts, integration tests, frontend lint/build, Docker image build + Trivy scan, compose smoke, and a quality gate
- ⚠️ **0 frontend unit tests** — the only documented testing gap. The 9 MySQL integration tests run in CI against the provisioned service; locally they use Testcontainers, or set `DB_URL` to an existing MySQL
- 📄 See [PORTFOLIO.md](PORTFOLIO.md) for the evidence table, interview answers, and residual-risk register

---

## 🛠 Tech Stack

### Backend
| Technology | Version | Purpose |
|---|---|---|
| Java | 21 | Core language |
| Spring Boot | 3.4.11 | Application framework |
| Spring Security | 6.4.x | Authentication & authorization |
| JJWT | 0.11.5 | JWT token generation & validation |
| Hibernate / JPA | 6.6.x | Database ORM |
| MySQL | 8.0 | Primary database |
| Bucket4j | 8.15.0 | Rate limiting |
| Apache Tika | 2.8.0 | MIME type detection |
| OkHttp | 4.9.3 | Brevo email API client |
| SpringDoc OpenAPI | 2.8.5 | Swagger documentation |
| Maven | 3.x | Build & dependency management |

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| React | 19 | UI framework |
| Vite | 8.x | Build tool |
| Material UI (MUI) | 7.x | Component library |
| React Router DOM | 7.x | Client-side routing |
| Axios | 1.x | HTTP client with interceptors |
| Tailwind CSS | 4.x | Utility CSS |
| qrcode.react | 4.x | QR code generation |

### Infrastructure
| Service | Purpose |
|---|---|
| Render | Backend hosting (Docker) |
| Railway | Frontend hosting (Docker) + MySQL database |
| Docker Hub | Container image registry |
| UptimeRobot | External uptime monitoring (optional) |
| Brevo | Transactional email (OTP) |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT (Browser)                      │
│              React + MUI + Vite (Railway)                │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS
                           ▼
┌─────────────────────────────────────────────────────────┐
│                   SPRING BOOT API                        │
│                   (Render - Docker)                      │
│                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Security   │  │  Controllers  │  │   Schedulers  │  │
│  │  JWT Filter │  │  Auth/File/  │  │  Cleanup      │  │
│  │  Rate Limit │  │  Share/Stats │  │  Blacklist    │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
│                           │                              │
│  ┌────────────────────────▼─────────────────────────┐   │
│  │                   Services                        │   │
│  │  FileService │ AuthService │ FileShareService     │   │
│  │  VirusTotal  │ Local disk  │ TokenBlacklist       │   │
│  └────────────────────────┬─────────────────────────┘   │
│                           │                              │
└──────────────────────────┬──────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
   ┌─────────────┐  ┌───────────┐  ┌──────────────┐
   │   MySQL DB  │  │Local disk │  │  VirusTotal  │
   │  (Railway)  │  │  Storage  │  │     API      │
   └─────────────┘  └───────────┘  └──────────────┘
```

### Layered Architecture
```
Controller Layer   →  Handles HTTP, validates input, returns responses
Service Layer      →  Business logic, orchestration
Repository Layer   →  Database operations via JPA
Security Layer     →  JWT filter, rate limiting, CORS
```

---

## 🔐 Security Design

### Authentication Flow
```
Register → OTP Email → Verify → Login → JWT Token → Authenticated Requests
```

### Token Blacklisting — Why DB-Backed?
Most tutorials use in-memory maps for token blacklisting. This project uses database storage because:

```
In-memory approach problem:
  Server restarts → blacklisted tokens become valid again
  Attacker with stolen token just waits for deployment

DB-backed solution:
  Token stored in blacklisted_tokens table on logout
  Every request: SELECT exists WHERE token = ?
  Index on token column → O(log n) lookup
  Hourly scheduler: DELETE WHERE expires_at < NOW()
  Tokens remain blacklisted across restarts
```

### Security Layers
```
1. BCrypt (cost factor 10)      — password hashing
2. Email OTP verification        — prevents fake registrations
3. JWT (HS256, 2hr expiry)      — stateless authentication
4. Token blacklist (DB-backed)   — logout invalidation
5. Rate limiting (Bucket4j)      — 5/min download, 15/15min login,
                                   10/15min register, 10/5min OTP (per IP)
6. MIME type detection (Tika)    — content-based file validation
7. Executable blocking           — rejects dangerous file types
8. Path traversal protection     — filename sanitization
9. Virus scanning (VirusTotal)   — malware detection
10. Ownership verification        — users only access their own files
11. CORS configuration           — locked to specific frontend origin
```

---

## 📡 API Endpoints

### Authentication (Public)
```
POST   /api/auth/register       Register with email + password
POST   /api/auth/verify-otp     Verify 6-digit OTP
POST   /api/auth/login          Login, returns JWT token
POST   /api/auth/logout         Blacklist current token (auth required)
```

### Account (JWT Required)
```
GET    /api/account/me          Profile + full audit log
```

### Files (JWT Required)
```
POST   /api/files/upload               Upload file (multipart/form-data)
GET    /api/files/download/{filename}  Download own file
GET    /api/files/my-files             List all uploaded files with details
```

### Sharing
```
POST   /api/share/generate      Generate share link (JWT required)
GET    /api/share/download/{token}  Download via share link (JWT required)
```

### Statistics (JWT Required)
```
GET    /api/stats/global        Total users, uploads, downloads
GET    /api/stats/health        Health check endpoint
```

### Documentation
```
GET    /swagger-ui/index.html   Interactive API documentation
GET    /v3/api-docs             OpenAPI JSON specification
```

---

## 🗄 Database Schema

```sql
users                    — credentials, OTP, timestamps
user_roles               — role assignments (ROLE_USER, ROLE_ADMIN)
files                    - metadata, local disk path, expiry
shared_links             — tokens, download limits, expiry
download_logs            - who downloaded and when
user_activity_logs       — full audit trail (LOGIN, LOGOUT, UPLOAD, DOWNLOAD)
blacklisted_tokens       — DB-backed JWT blacklist with cleanup
```

---

## 🚀 Getting Started

### Prerequisites
```
Java 21+
Maven 3.x
Node.js 20+
Docker + Docker Compose
```

### Option A — Local Development (Recommended)

**1. Clone the repository**
```bash
git clone https://github.com/anupkumarsharma9705/Secure-File-Transfer-Gateway.git
cd Secure-File-Transfer-Gateway
```

**2. Start dependencies (MySQL)**
```bash
docker compose up -d mysql
```
Virus scanning needs no local service: it calls the VirusTotal API. Leave
`VIRUSTOTAL_API_KEY` unset to skip scanning during local development.

**3. Configure backend**

Create `src/main/resources/application-dev.properties`:
```properties
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/SFTG?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=your_mysql_user
spring.datasource.password=your_mysql_password

jwt.secret=your_64_byte_base64_secret
jwt.expirationMs=7200000

virustotal.api.key=
virustotal.upload-unknown=true

spring.mail.host=smtp-relay.brevo.com
spring.mail.port=587
spring.mail.username=your_brevo_smtp_user
spring.mail.password=your_brevo_smtp_password

brevo.api.key=your_brevo_api_key

virustotal.api.key=your_virustotal_api_key

cors.allowed-origin=http://localhost:5173
```

**4. Start backend**
```bash
cd app/app/SFTG-backend
mvn spring-boot:run
```

**5. Start frontend**
```bash
cd app/app/SFTG-frontend
npm install
npm run dev
```

**Access:**
- Frontend: http://localhost:5173
- Backend API: http://localhost:8000
- Swagger UI: http://localhost:8000/swagger-ui/index.html

### Option B — Full Docker

```bash
cp .env.example .env      # fill in DB/JWT values
docker compose up --build -d --wait
```

- Frontend: http://localhost
- API (through the nginx proxy): http://localhost/api
- Backend direct (localhost only): http://localhost:8000

---

## ⚙️ Environment Variables

### Backend
| Variable | Description | Example |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | Active profile | `dev` |
| `DB_URL` | JDBC MySQL URL | `jdbc:mysql://host:port/SFTG?...` |
| `DB_USERNAME` | Database username | `root` |
| `DB_PASSWORD` | Database password | `strongpassword` |
| `JWT_SECRET` | 64-byte base64 secret | `openssl rand -base64 64` |
| `JWT_EXPIRATION_MS` | Token expiry in ms | `7200000` |
| `VIRUSTOTAL_API_KEY` | VirusTotal API key (blank = scans skipped) | `abc123...` |
| `VIRUSTOTAL_UPLOAD_UNKNOWN` | Upload files VirusTotal hasn't seen | `true` |
| `MAIL_HOST` | SMTP host | `smtp-relay.brevo.com` |
| `MAIL_PORT` | SMTP port | `587` |
| `MAIL_USERNAME` | SMTP username | `brevo_user` |
| `MAIL_PASSWORD` | SMTP password | `brevo_smtp_key` |
| `BREVO_API_KEY` | Brevo REST API key | `xkeysib-...` |
| `VIRUSTOTAL_API_KEY` | VirusTotal API key (blank = scanning skipped) | `abc123...` |
| `CORS_ALLOWED_ORIGIN` | Frontend URL | `https://myapp.railway.app` |

### Frontend (Build-time)
| Variable | Description | Example |
|---|---|---|
| `VITE_API_URL` | API base URL baked into the frontend | `/api` (nginx proxy) |

---

## 🐳 Docker Deployment

### Full stack (same-origin API)
```bash
cp .env.example .env      # fill in DB/JWT/etc.
docker compose up --build -d --wait
```
- Frontend: http://localhost
- API through the nginx proxy: http://localhost/api
- Backend direct (localhost only): http://localhost:8000
- MySQL (localhost only): 127.0.0.1:3306

The frontend is built with `VITE_API_URL=/api`; nginx proxies `/api/` to the
backend container. No hostname is baked into the bundle, so the same image
works on any domain.

### Build and push images manually
```bash
docker build -t yourusername/sftg-backend:latest ./app/app/SFTG-backend
docker build --build-arg VITE_API_URL=/api \
  -t yourusername/sftg-frontend:latest ./app/app/SFTG-frontend

docker push yourusername/sftg-backend:latest
docker push yourusername/sftg-frontend:latest
```

---

## ☁️ Production Deployment

The recommended target is a single Linux VM (2 vCPU / 2 GB RAM) running this
compose stack behind Caddy for automatic HTTPS. Step-by-step instructions,
backup commands, and the go-live checklist are in **[DEPLOYMENT.md](DEPLOYMENT.md)**.

```bash
# on the server
cp .env.example .env   # set DOMAIN, FRONTEND_PORT=8081, strong secrets
docker compose --profile tls up -d --build --wait
```

| Service | Platform | Notes |
|---|---|---|
| Frontend + backend + MySQL | Docker Compose on one VM | ~2 GB RAM; no local antivirus |
| TLS | Caddy (`tls` profile) | Automatic Let's Encrypt certificates |
| File storage | Local disk (Docker volume) | No external storage dependency |
| Email | Brevo | 300 emails/day free |
| Virus scan | VirusTotal API | 500 requests/day free; non-blocking |

If you deploy the frontend and backend to separate managed platforms (Render,
Railway, etc.), build the frontend with an absolute `VITE_API_URL` pointing at
the backend's public URL, and set `CORS_ALLOWED_ORIGIN` to the frontend origin.

---

## 📁 Project Structure

```
SFTG/
├── app/
│   └── app/
│       ├── SFTG-backend/
│       │   ├── src/main/java/com/securetransfer/SFTG/
│       │   │   ├── config/          # CORS, correlation ID, app config
│       │   │   ├── controller/      # Auth, File, Share, Account, Stats
│       │   │   ├── dto/             # Request/Response objects
│       │   │   ├── exception/       # Custom exceptions + global handler
│       │   │   ├── model/           # JPA entities
│       │   │   ├── repository/      # JPA repositories
│       │   │   ├── security/        # JWT filter, SecurityConfig, rate limiting
│       │   │   └── service/         # Business logic layer
│       │   ├── Dockerfile
│       │   └── pom.xml
│       │
│       └── SFTG-frontend/
│           ├── src/
│           │   ├── api/             # Axios instance with interceptors
│           │   ├── components/      # Navbar, Layout, ProtectedRoute
│           │   └── pages/           # Login, Register, Dashboard, Upload, etc.
│           ├── nginx.conf           # SPA + same-origin /api proxy
│           └── Dockerfile
│
├── deploy/
│   └── Caddyfile                    # automatic HTTPS for production
├── docker-compose.yml
├── DEPLOYMENT.md
└── README.md
```

---

## 🧠 Key Engineering Decisions

### 1. DB-Backed Token Blacklist
In-memory blacklists reset on server restart, making logged-out tokens valid again. Using MySQL with an index on the token column gives fast lookups with restart-proof persistence. A scheduled job cleans expired tokens hourly to keep the table small.

### 2. Non-Blocking Virus Scanner
VirusTotal is treated as a non-blocking service. Network failures, API errors and rate limits allow the upload to proceed with a warning log rather than failing the user request. Only a confirmed malicious verdict (`malicious > 0`) blocks the upload. A local ClamAV daemon was rejected because its signature database needs ~1 GB of RAM, which does not fit small/free cloud instances; VirusTotal's hash-lookup-first flow also keeps the free-tier quota (4 req/min) workable.

### 3. Cascade Delete Order
Deleting a file requires deleting in FK-constrained order: `download_logs → shared_links → files`. The scheduler handles this explicitly in a `@Transactional` method rather than relying on JPA cascade, giving explicit control over the deletion sequence.

### 4. DTO Pattern Throughout
No JPA entity is ever returned directly from a controller. DTOs decouple the persistence layer from the API layer, prevent accidental data leaks, and allow the database schema to evolve without breaking API consumers.

### 5. MIME Detection Over Extension Checking
File extensions are trivially spoofed (`malware.exe` renamed to `document.pdf`). Apache Tika reads the actual file bytes to determine the real content type, making extension-based attacks ineffective.

---

## 🔮 Future Improvements

- [ ] Refresh token strategy (15-min access + 7-day refresh)
- [ ] Frontend unit tests (currently 0; backend has 127)
- [ ] API versioning (`/api/v1/`)
- [ ] File encryption at rest
- [ ] Distributed rate limiting (Redis) for multi-instance deployments
- [ ] Admin dashboard for user management
- [ ] Configurable file expiry per upload

---

## 👨‍💻 Author

**Anup Kumar Sharma**  
Computer Science Engineering Graduate, 2025  
Backend Developer — Security-Focused Engineering

- GitHub: [@anupkumar9705](https://github.com/anupkumar9705)
- Docker Hub: [anupkumar9705](https://hub.docker.com/u/anupkumar9705)

---

## 📄 License

This project is developed for educational and portfolio demonstration purposes.

---

<div align="center">
  <strong>Built with tests, CI, and documented residual risk</strong><br/>
  <sub>Spring Boot · React · Docker · JWT · VirusTotal · Local disk</sub>
</div>
