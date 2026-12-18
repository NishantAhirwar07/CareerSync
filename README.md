# 🚀 CareerSync — Job Opportunity Monitoring Platform

<p align="center">
  <strong>Discover opportunities. Track companies. Stay ahead of your career.</strong>
  <br/>
  An automated job monitoring platform built with Java and Spring Boot.
</p>

<p align="center">
  <a href="https://career-sync-two-azure.vercel.app/login">Live Application</a>
  &nbsp; • &nbsp;
  <a href="https://github.com/Raunak361/CareerSync">GitHub Repository</a>
</p>

---

## 📌 Overview

**CareerSync** is a job opportunity monitoring platform that automates the process of discovering job openings across multiple company career portals.

Users can select companies they are interested in, while the backend periodically monitors their career pages, extracts job listings and identifies newly discovered opportunities.

Instead of manually visiting multiple websites, users get a centralized place to explore opportunities.

## ✨ Key Features

- **Automated Job Monitoring:** Periodically scrapes supported company career pages.
- **Multi-Company Tracking:** Allows users to select multiple companies to monitor.
- **Duplicate Detection:** Uses SHA-256 hashing to identify previously processed opportunities.
- **Centralized Job Feed:** Displays collected opportunities in one place.
- **Secure Authentication:** Integrates Supabase Authentication with Spring Security and JWT.
- **Persistent Storage:** Stores company information, user selections and opportunities in PostgreSQL.
- **Scheduled Processing:** Executes scraping tasks automatically in the background.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java | Backend development |
| Spring Boot | REST API development |
| Spring Security | API security |
| Supabase Auth | User authentication |
| JWT | Token-based authorization |
| PostgreSQL | Database |
| Hibernate / JPA | Database interaction |
| Jsoup | Web scraping and HTML parsing |
| SHA-256 | Content fingerprinting |
| Maven | Build and dependency management |
| React + TypeScript | Frontend |
| Vite | Frontend tooling |
| Render | Backend deployment |
| Neon | Managed PostgreSQL |
| Vercel | Frontend deployment |

## 🏗️ Architecture

```text
                   USER
                    |
                    v
             React Frontend
                    |
                    v
             Spring Boot API
                    |
          +---------+---------+
          |                   |
          v                   v
    Authentication       Business Logic
     Supabase Auth        Spring Boot
          |                   |
          |             +-----+------+
          |             |            |
          |             v            v
          |         Companies    Opportunities
          |             |            |
          |             +-----+------+
          |                   |
          |                   v
          |               PostgreSQL
          |                   ^
          |                   |
          |            Scheduled Scraper
          |                   |
          |                   v
          |                Jsoup
          |                   |
          |                   v
          |          Company Career Pages
          |
          v
      JWT Validation
```

## 🔄 How It Works

1. **Company Selection:** Users select companies they want to monitor.
2. **Scheduled Scraping:** The backend periodically fetches career-page data.
3. **Data Extraction:** Jsoup parses HTML and extracts available job information.
4. **Duplicate Detection:** SHA-256 fingerprints help identify previously processed opportunities.
5. **Database Storage:** Newly detected opportunities are saved in PostgreSQL.
6. **Opportunity Discovery:** Users browse the collected listings through the frontend.

### Supported Career Platforms

Greenhouse, Lever, Ashby, SmartRecruiters, Workable, Recruitee, BambooHR and Workday.

*Compatibility depends on each platform's page structure and accessibility.*

## 🔐 Authentication

CareerSync uses Supabase Authentication for user identity management and JWT-based security with Spring Security.

The frontend obtains an access token after authentication and sends it with protected API requests. The backend validates the token before allowing access to secured endpoints.

## 🌐 Live Deployment

| Component | Platform | Link |
|---|---|---|
| Frontend | Vercel | [CareerSync](https://career-sync-two-azure.vercel.app/login) |
| Backend | Render | [API Base URL](https://careersync-q6mp.onrender.com/api) |
| Database | Neon | PostgreSQL |

## ⚙️ Run Locally

### Prerequisites
- Java 21 or later
- Maven
- Node.js and npm
- PostgreSQL
- Supabase project

### Clone the backend repository

```bash
git clone https://github.com/Raunak361/CareerSync.git
cd CareerSync
```

Configure the database connection and Supabase authentication settings using your local environment configuration.

### Start the backend

```bash
mvn spring-boot:run
```

### Start the frontend

Navigate to the frontend project directory:

```bash
cd careerSync-frontend
npm install
npm run dev
```

Configure the frontend API base URL to point to your local backend.

**Note:** Never commit database credentials, authentication secrets or private environment variables.

## 🧠 Engineering Concepts

- RESTful API design
- Authentication and authorization
- Relational database management
- Scheduled background processing
- Web scraping and HTML parsing
- Content hashing and duplicate detection
- Multi-company data management
- Cloud deployment and environment configuration

## 🔮 Future Improvements

- Advanced job filtering and search
- Email notifications for new opportunities
- Resume-based job matching
- AI-powered job recommendations
- Improved scraping reliability and monitoring

## 👨‍💻 Author

**Raunak**

Java Backend Developer | Spring Boot | PostgreSQL

[GitHub Profile](https://github.com/Raunak361)

---

<p align="center">
  <strong>Making job discovery simpler through automation. ⚡</strong>
</p>