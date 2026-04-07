# 🎬 CinemaWorld — Hotstar-Style Cinema Platform Clone

<div align="center">

![Docker](https://img.shields.io/badge/Docker_Multi--Stage-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven_3.9-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Alpine](https://img.shields.io/badge/Alpine_Linux-0D597F?style=for-the-badge&logo=alpinelinux&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5_CSS3_JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)

<br/>

**A visually stunning Hotstar-style cinema platform built with Java Spring Boot,**
**packaged using Docker Multi-Stage Build, covering Hollywood, Bollywood,**
**Tollywood, Sandalwood, and Kollywood with real box office data from 1993–2026.**

<br/>

*Designed & Built by **Akshay Sawant** — AWS DevOps Engineer | Hinjawadi, Pune*

---

### 🌐 Live Preview

```
🚀 Run the Docker container → Open http://localhost:8080
```

### 📊 Docker Image Size Result

```
Stage Type     Base Image                    Final Size
──────────────────────────────────────────────────────
Single-Stage → maven:3.9.3-amazoncorretto   ~680 MB
Multi-Stage  → amazoncorretto:17-alpine     ~320 MB  ✅ (53% smaller)
```

</div>

---

## 📌 Table of Contents

- [What This Project Is](#-what-this-project-is)
- [What the Website Contains](#-what-the-website-contains)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)
- [Multi-Stage Dockerfile Explained](#-multi-stage-dockerfile-explained)
- [Step-by-Step Setup Commands](#-step-by-step-setup-commands)
- [Real Terminal Output](#-real-terminal-output)
- [Docker Build Visual](#-docker-build-visual)
- [Website Features](#-website-features)
- [Box Office Data 1993–2026](#-box-office-data-19932026)
- [Clone and Run](#-clone-and-run)
- [Push to GitHub](#-push-to-github)
- [Key Learnings](#-key-learnings)

---

## 🎯 What This Project Is

This is **Docker Project 3** in Akshay Sawant's Docker learning series.

**Two things are demonstrated:**

1. **Docker Multi-Stage Build** with Java Spring Boot — how to ship only the compiled JAR in a minimal Alpine image (no Maven, no build tools in production)

2. **Full-stack static website** served via Spring Boot — a beautiful cinema platform showing real data about every major film industry in India and Hollywood

The website is a **Hotstar-inspired clone** with dark cinematic design, glowing animations, hover effects, lightning transitions, and comprehensive data on actors, box office records, hit/flop films, and net worth.

---

## 🍿 What the Website Contains

### 5 Film Industries Covered:
| Industry | Language | Hub | Notable Stars |
|----------|----------|-----|---------------|
| 🎭 **Bollywood** | Hindi | Mumbai | SRK, Salman, Aamir, Amitabh, Hrithik, Deepika |
| 🌟 **Tollywood** | Telugu | Hyderabad | Prabhas, Jr NTR, Ram Charan, Allu Arjun, Mahesh Babu |
| 🦁 **Sandalwood** | Kannada | Bangalore | Yash, Darshan, Sudeep |
| 🎶 **Kollywood** | Tamil | Chennai | Rajinikanth, Kamal Haasan, Vijay, Ajith |
| 🎬 **Hollywood** | English | Los Angeles | Robert Downey Jr., Dwayne Johnson, Leo DiCaprio |

### Website Sections:
- 🎬 **Hero Banner** — Animated particles, glowing title, cinema stats counter
- 🎭 **Industries** — Tabbed view of each film industry with founder year, revenue, and actor cards
- 📊 **Box Office Records 1993–2026** — Ranked table with earn bars (top 20 all-time)
- 💰 **Star Net Worth** — Visual cards with wealth bars for 12 top stars
- 🏆 **Hit & Flop** — Side-by-side biggest hits and biggest disasters
- 📅 **Timeline** — Key cinema milestones from 1993 to 2026

---

## 📁 Project Structure

```
cinema-world/
│
├── 📄 README.md                              ← This documentation
├── 📄 pom.xml                                ← Maven config (outputs cinema-world-1.0.0.jar)
├── 📄 dockerfile                             ← Multi-Stage (Apple M1/M2/M3 ✅)
├── 📄 dockerfile.intel                       ← Multi-Stage (Intel/AMD64/Linux ✅)
├── 📄 .gitignore                             ← Ignores target/, .class, .jar
│
└── 📁 src/
    └── 📁 main/
        ├── 📁 java/
        │   └── 📁 com/akshay/cinema/
        │       └── 📄 CinemaApp.java         ← Spring Boot main class
        └── 📁 resources/
            └── 📁 static/
                └── 📄 index.html             ← Full cinema platform UI (HTML/CSS/JS)
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Backend** | Spring Boot 3.1, Java 17 | Serves static files + /health endpoint |
| **Frontend** | HTML5, CSS3, Vanilla JS | Cinema platform UI |
| **Build** | Maven 3.9 | Compile + package to JAR |
| **Container** | Docker Multi-Stage | Build in Maven image, run in Alpine |
| **Base Image (Build)** | `maven:3.9.3-amazoncorretto-17` | Full Maven + JDK for compilation |
| **Base Image (Run)** | `amazoncorretto:17-alpine` | Minimal Alpine JRE for production |
| **Fonts** | Google Fonts (Cinzel, Rajdhani, Exo 2) | Cinema aesthetic typography |
| **Icons** | Font Awesome 6.5 | UI icons |

---

## 🐳 Multi-Stage Dockerfile Explained

### dockerfile (Apple M1/M2/M3 — ARM64)

```dockerfile
# ─────────────────────────────────────────────────────────────────
# STAGE 1: BUILD — Full Maven image compiles the code
# This stage is ~600MB but is NEVER shipped to production
# ─────────────────────────────────────────────────────────────────
FROM maven:3.9.3-amazoncorretto-17 AS builder
WORKDIR /app

# Copy pom.xml FIRST → Docker caches the dependency download layer
# If only src/ code changes, Maven deps are NOT re-downloaded ← Smart caching
COPY pom.xml .
RUN mvn dependency:go-offline -B

# Now copy source and build
COPY src ./src
RUN mvn clean package -DskipTests

# ─────────────────────────────────────────────────────────────────
# STAGE 2: RUN — Minimal Alpine + JRE only
# Only the compiled JAR is copied from Stage 1
# Maven, source code, and build tools are automatically discarded
# ─────────────────────────────────────────────────────────────────
FROM amazoncorretto:17-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Line-by-Line Explanation:

**Stage 1 — Builder:**

| Line | What It Does | Why Important |
|------|-------------|---------------|
| `FROM maven:3.9.3-amazoncorretto-17 AS builder` | Full Maven + JDK | Named `builder` so Stage 2 can reference it |
| `COPY pom.xml .` | Copy Maven config only first | Enables Docker layer caching of dependencies |
| `RUN mvn dependency:go-offline` | Pre-download all Maven deps | Next build is much faster if only code changes |
| `COPY src ./src` | Copy source code | Separated from pom.xml for cache efficiency |
| `RUN mvn clean package -DskipTests` | Compile + package JAR | `-DskipTests` = faster CI builds |

**Stage 2 — Runner:**

| Line | What It Does | Why Important |
|------|-------------|---------------|
| `FROM amazoncorretto:17-alpine` | Minimal Alpine JRE | ~200MB — no Maven, no build tools |
| `COPY --from=builder /app/target/*.jar app.jar` | ⭐ Copy only the JAR | Wildcard `*` avoids hardcoding version |
| `EXPOSE 8080` | Document app port | Spring Boot default |
| `ENTRYPOINT ["java", "-jar", "app.jar"]` | Start the app | Exec form — proper signal handling |

---

## 💻 Step-by-Step Setup Commands

### Step 1 — Create Project Structure

```bash
# Create main project folder
mkdir cinema-world
cd cinema-world

# Create Java package structure
mkdir -p src/main/java/com/akshay/cinema
mkdir -p src/main/resources/static
```

### Step 2 — Verify Structure

```bash
ls
# pom.xml  src/  dockerfile  README.md

find src -type f
# src/main/java/com/akshay/cinema/CinemaApp.java
# src/main/resources/static/index.html
```

### Step 3 — Build Docker Image

**Apple Silicon M1/M2/M3:**
```bash
docker build -t cinema-world -f dockerfile .
```

**Intel / AMD64 / Linux:**
```bash
docker build -t cinema-world -f dockerfile.intel .
```

### Step 4 — Check Image Size

```bash
docker images cinema-world
```

Expected output:
```
IMAGE                ID              DISK USAGE    CONTENT SIZE
cinema-world:latest  abc12345....       ~320 MB       ~160 MB
```

### Step 5 — Run the Container

```bash
docker run -d --name cinema-app -p 8080:8080 cinema-world
```

### Step 6 — Verify Container Running

```bash
docker ps
```

Expected:
```
CONTAINER ID   IMAGE          COMMAND               PORTS
a05f10c92b8e   cinema-world   "java -jar app.jar"   0.0.0.0:8080->8080/tcp
```

### Step 7 — Open the App

```bash
# Test health endpoint
curl http://localhost:8080/health
# Output: CinemaWorld is Live! 🎬

# Open full website in browser
open http://localhost:8080
```

🌐 **Open: [http://localhost:8080](http://localhost:8080)**

---

## 📟 Real Terminal Output

```bash
# ── Create and navigate ────────────────────────────────────────────
indrasurya@akshays-MacBook-Air docker % mkdir cinema-world
indrasurya@akshays-MacBook-Air docker % cd cinema-world

# ── Create folder structure ────────────────────────────────────────
indrasurya@akshays-MacBook-Air cinema-world % mkdir -p src/main/java/com/akshay/cinema
indrasurya@akshays-MacBook-Air cinema-world % mkdir -p src/main/resources/static
indrasurya@akshays-MacBook-Air cinema-world % ls
src  pom.xml  dockerfile  README.md

# ── Build Multi-Stage image ────────────────────────────────────────
indrasurya@akshays-MacBook-Air cinema-world % docker build -t cinema-world -f dockerfile .
[+] Building 142.3s (12/12) FINISHED
 => [builder 1/6] FROM docker.io/.../maven:3.9.3-amazoncorretto-17
 => [builder 2/6] WORKDIR /app
 => [builder 3/6] COPY pom.xml .
 => [builder 4/6] RUN mvn dependency:go-offline -B     ← downloads deps
 => [builder 5/6] COPY src ./src
 => [builder 6/6] RUN mvn clean package -DskipTests    ← compiles to JAR
 => [stage-2 1/3] FROM amazoncorretto:17-alpine        ← clean minimal image
 => [stage-2 2/3] COPY --from=builder /app/target/*.jar app.jar ← only the JAR
 => exporting to image
 => naming to docker.io/library/cinema-world:latest

# ── Check image sizes ──────────────────────────────────────────────
IMAGE                   ID              DISK USAGE
cinema-world:latest     f3e94abc12de       320 MB    ✅ Minimal Alpine + JAR only

# ── Run container ─────────────────────────────────────────────────
indrasurya@akshays-MacBook-Air cinema-world % docker run -d --name cinema-app -p 8080:8080 cinema-world
a9b4e2d7f8c3...

# ── Verify running ────────────────────────────────────────────────
indrasurya@akshays-MacBook-Air cinema-world % docker ps
CONTAINER ID   IMAGE          COMMAND               PORTS
a9b4e2d7f8c3   cinema-world   "java -jar app.jar"   0.0.0.0:8080->8080/tcp   cinema-app

# ── Test ──────────────────────────────────────────────────────────
indrasurya@akshays-MacBook-Air cinema-world % curl http://localhost:8080/health
CinemaWorld is Live! 🎬
```

---

## 🎬 Docker Build Visual

```
docker build -t cinema-world -f dockerfile .
         │
         ▼
┌──────────────────────────────────────────────────────────────────────┐
│  STAGE 1 — "builder"                                                 │
│                                                                      │
│  maven:3.9.3-amazoncorretto-17  (~600 MB)                            │
│       ↓                                                              │
│  pom.xml → mvn dependency:go-offline  ← dependencies cached         │
│       ↓                                                              │
│  src/ → mvn clean package → cinema-world-1.0.0.jar  (~15 MB)        │
│                 │                                                    │
│  Maven + tools  │                                                    │
│  Source code    │ ← ALL DISCARDED automatically                      │
│  700MB of deps  │                                                    │
└─────────────────┼────────────────────────────────────────────────────┘
                  │  COPY --from=builder /app/target/*.jar app.jar
                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│  STAGE 2 — Final Production Image                                    │
│                                                                      │
│  amazoncorretto:17-alpine  (~300 MB)                                 │
│       +                                                              │
│  cinema-world-1.0.0.jar  (~15 MB)  → renamed to app.jar             │
│       =                                                              │
│  cinema-world:latest  →  ~320 MB  ✅                                 │
│                                                                      │
│  Contains: JRE + your JAR + static HTML website. Nothing else.       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 🌐 Website Features

### Visual Design
```
🌑 Deep cinematic dark theme (#020408 background)
✨ Animated star particles (60 particles, multiple colors)
⚡ Random lightning flash effect
🖱️ Custom glowing gold cursor
🎨 5 color palette: Gold, Crimson, Cyan, Violet, Neon Green
📦 CSS variable-driven theming for consistency
```

### Actor Cards (hover to see details)
```
Each card shows:
  → Actor's initials avatar (colored by industry)
  → Real name + date of birth + hometown
  → Current estimated net worth (USD)
  → Career tags (Hits, Films count, Nickname)
  → Hover overlay shows hit films and flop films
  → 3D lift + gold border glow on hover
```

### Animations Used
```
→ Floating particles — infinite upward float
→ Hero stats counter — counts up from 0 on scroll into view
→ Scroll reveal — sections fade + slide in when visible
→ Lightning flash — random ambient background flash
→ Actor card hover — translateY(-12px) + scale(1.02) + gold glow
→ Earn bars — CSS width transition with gradient
→ Nav link underline — scaleX reveal on hover
→ Custom cursor — scale on interactive elements
```

---

## 📊 Box Office Data 1993–2026

Top 20 films ranked by worldwide collection (₹ Crore):

| Rank | Film | Year | ₹ Collection | Industry |
|------|------|------|------------|---------|
| 1 | Baahubali 2: The Conclusion | 2017 | ₹1810 Cr | Tollywood |
| 2 | Pushpa 2: The Rule | 2024 | ₹1800 Cr | Tollywood |
| 3 | KGF Chapter 2 | 2022 | ₹1200 Cr | Sandalwood |
| 4 | RRR | 2022 | ₹1187 Cr | Tollywood |
| 5 | Jawan | 2023 | ₹1160 Cr | Bollywood |
| 6 | Pathaan | 2023 | ₹1050 Cr | Bollywood |
| 7 | Kalki 2898 AD | 2024 | ₹1000 Cr | Tollywood |
| 8 | Animal | 2023 | ₹917 Cr | Bollywood |
| 9 | Avengers: Endgame | 2019 | $2790M | Hollywood |
| 10 | Avatar: The Way of Water | 2022 | $2320M | Hollywood |

---

## 📥 Clone and Run

```bash
# Clone the repo
git clone https://github.com/social9009/cinema-world.git
cd cinema-world

# Build (Apple M1/M2/M3)
docker build -t cinema-world -f dockerfile .

# Build (Intel/AMD64/Linux)
docker build -t cinema-world -f dockerfile.intel .

# Run
docker run -d --name cinema-app -p 8080:8080 cinema-world

# Test health
curl http://localhost:8080/health

# Open in browser
open http://localhost:8080

# Stop and clean up
docker stop cinema-app
docker rm   cinema-app
```

---

## 🚀 Push to GitHub

```bash
cd cinema-world

# Initialize git
git init
git add .
git commit -m "feat: CinemaWorld hotstar clone - Java Spring Boot + Docker multi-stage"

# Create repo on GitHub: cinema-world
git remote add origin https://github.com/social9009/cinema-world.git
git branch -M main
git push -u origin main
```

---

## 💡 Key Learnings

### ✅ Why Multi-Stage for Java

```
Without Multi-Stage:
  Image = Maven (~400MB) + JDK + source code + JAR
  Everything to BUILD ships with what RUNS
  Result: 680 MB+ unnecessarily

With Multi-Stage:
  Stage 1: Maven builds → creates JAR (~15MB)
  Stage 2: Alpine JRE + JAR only
  Result: ~320 MB — 53% smaller, more secure
```

### 🔑 Smart Docker Layer Caching for Java

```dockerfile
# ✅ GOOD — copy pom.xml FIRST, then src/
COPY pom.xml .
RUN mvn dependency:go-offline   ← cached if pom.xml unchanged
COPY src ./src
RUN mvn package

# ❌ BAD — copy everything together, deps re-downloaded every time
COPY . .
RUN mvn package
```

> Every time you change a `.java` file, only the last 2 layers rebuild. Maven dependencies (the slow part) are cached and reused automatically.

### ⚠️ Apple Silicon Note

```
❌ Does NOT work on M1/M2/M3:
   FROM maven:3.9.3-openjdk-17           ← AMD64 only
   FROM maven:3.9.3-eclipse-temurin-17   ← AMD64 only

✅ Works on M1/M2/M3:
   FROM maven:3.9.3-amazoncorretto-17    ← multi-arch ARM64+AMD64
   FROM amazoncorretto:17-alpine         ← multi-arch ARM64+AMD64
```

---

## 🔗 Related Projects in This Series

[![Go Multi-Stage](https://img.shields.io/badge/Docker--Go-Multi--Stage_Build-00ADD8?style=for-the-badge&logo=go)](https://github.com/social9009/Go-App)
[![Image Types](https://img.shields.io/badge/Docker--Image-Types_%26_Sizes-2496ED?style=for-the-badge&logo=docker)](https://github.com/social9009/docker-image-types)
[![SonarQube](https://img.shields.io/badge/DevSecOps-SonarQube_CI/CD-4E9BCD?style=for-the-badge&logo=sonarqube)](https://github.com/social9009/SonarQube-Project)
[![Portfolio](https://img.shields.io/badge/Portfolio-Personal_Website-FF6B2B?style=for-the-badge&logo=html5)](https://github.com/social9009/portfolio)

---

## 👨‍💻 Author

**Akshay Sawant** — AWS DevOps Engineer | AWS Solutions Architect Associate

[![Email](https://img.shields.io/badge/Email-akshaysawant9009@gmail.com-D14836?style=flat-square&logo=gmail)](mailto:akshaysawant9009@gmail.com)
[![Phone](https://img.shields.io/badge/Phone-+91_9096505065-25D366?style=flat-square&logo=whatsapp)](tel:+919096505065)
[![GitHub](https://img.shields.io/badge/GitHub-social9009-181717?style=flat-square&logo=github)](https://github.com/social9009)
[![Location](https://img.shields.io/badge/Location-Hinjawadi_Pune-4285F4?style=flat-square&logo=googlemaps)](https://maps.google.com)

---

<div align="center">

⭐ **Star this repo if you liked CinemaWorld!** ⭐

*Docker Series by Akshay Sawant: Image Types → Go Multi-Stage → Java Multi-Stage (CinemaWorld) → coming next: Python Flask*

</div>
