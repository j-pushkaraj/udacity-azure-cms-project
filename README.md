<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:090a0f,55:111827,100:1e293b&height=175&section=header&text=Azure%20Article%20CMS&fontSize=38&fontColor=f8fafc&fontAlignY=42&desc=Cloud-Native%20Flask%20CMS%20with%20Entra%20ID,%20Azure%20SQL%20and%20Blob%20Storage&descColor=94a3b8&descAlignY=66&descSize=15&animation=fadeIn" width="100%" alt="Azure Article CMS Banner" />

  <br/>

  <!-- Tech Stack Badges -->
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10-1E293B?logo=python&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Python 3.10" /></a>
  <a href="https://flask.palletsprojects.com/"><img src="https://img.shields.io/badge/Flask-2.2.5-1E293B?logo=flask&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Flask 2.2.5" /></a>
  <a href="https://azure.microsoft.com/en-us/products/app-service"><img src="https://img.shields.io/badge/Azure_App_Service-PaaS-1E293B?logo=microsoftazure&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Azure App Service" /></a>
  <a href="https://azure.microsoft.com/en-us/products/azure-sql/database"><img src="https://img.shields.io/badge/Azure_SQL-SQLAlchemy_2.0-1E293B?logo=microsoftsqlserver&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Azure SQL" /></a>
  <a href="https://azure.microsoft.com/en-us/products/storage/blobs"><img src="https://img.shields.io/badge/Azure_Blob-Media_Storage-1E293B?logo=microsoftazure&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Azure Blob Storage" /></a>
  <a href="https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id"><img src="https://img.shields.io/badge/Microsoft_Entra_ID-OAuth_2.0_MSAL-1E293B?logo=microsoft&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Microsoft Entra ID" /></a>

  <br/>

  <!-- GitHub Dynamic Badges -->
  <a href="https://github.com/j-pushkaraj/udacity-azure-cms-project/stargazers"><img src="https://img.shields.io/github/stars/j-pushkaraj/udacity-azure-cms-project?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="GitHub Stars" /></a>
  <a href="https://github.com/j-pushkaraj/udacity-azure-cms-project/network/members"><img src="https://img.shields.io/github/forks/j-pushkaraj/udacity-azure-cms-project?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/repo-size/j-pushkaraj/udacity-azure-cms-project?logo=files&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/j-pushkaraj/udacity-azure-cms-project?logo=git&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="Last Commit" />

  <br/><br/>

  <p>
    <a href="#overview"><b>Overview</b></a> •
    <a href="#features"><b>Features</b></a> •
    <a href="#architecture"><b>Cloud Architecture</b></a> •
    <a href="#screenshots"><b>Screenshots</b></a> •
    <a href="#routes"><b>Routes & Schema</b></a> •
    <a href="#tech-stack"><b>Tech Stack</b></a> •
    <a href="#getting-started"><b>Getting Started</b></a> •
    <a href="#structure"><b>Structure</b></a>
  </p>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="overview"></a>
## Executive Overview

**Azure Article CMS** is a full-stack, cloud-native Content Management System engineered with **Python, Flask, and SQLAlchemy** and deployed end-to-end on **Microsoft Azure**. It combines a sleek dark-mode **Glassmorphism UI** with enterprise-grade **Microsoft Entra ID (OAuth 2.0 / MSAL)** single sign-on, persistent article metadata in **Azure SQL Database**, and scalable image hosting on **Azure Blob Storage**.

Beyond core CRUD workflows, the platform incorporates stand-out production enhancements—including dynamic article subtitles, cascading blob cleanup on post deletion, automatic Microsoft identity provisioning from ID token claims, and real-time Gunicorn authentication audit logging streamed directly in Azure App Service. A companion architectural trade-off study (**Azure App Service vs. Azure VM**) is documented in [`WRITEUP.md`](WRITEUP.md).

> 🌐 **Azure App Service Deployment:** [`https://udacity-cms-app-1777880114.azurewebsites.net/`](https://udacity-cms-app-1777880114.azurewebsites.net/)

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="features"></a>
## Key Features Matrix

| Domain | Capability | Implementation Highlights |
| :--- | :--- | :--- |
| 🎨 **Modern Dark-Mode UI** | Glassmorphism Card Dashboard | Responsive dark-themed article feed and editor forms built with custom CSS3, Bootstrap, and Flask Jinja2 templates |
| 🔐 **Enterprise Identity** | Dual Auth + Microsoft Entra ID SSO | Supports local Werkzeug hashed credentials alongside multi-tenant OAuth 2.0 Authorization Code flow via **MSAL 1.25** |
| 👤 **Auto User Provisioning** | Microsoft Account Claims Sync | Extracts `name` / `preferred_username` from `id_token_claims` to auto-provision and track Entra ID users in Azure SQL |
| ☁️ **Azure Blob Media Pipeline** | Secure Upload & Orphan Cleanup | Uploads randomized `.jpg`/`.png` filenames directly to Blob Storage and automatically deletes old/orphaned blobs on update or deletion |
| 📝 **Full Article Lifecycle** | Create, Edit, Subtitle & Delete | Extended `POSTS` schema with `subtitle` support, expanded `VARCHAR(MAX)` bodies (`/migrate`), and one-click article + blob deletion |
| 📜 **Real-Time Audit Logging** | Gunicorn & Azure Log Stream | Emits structured `login successful` and `login failed` events into Azure App Service Runtime Log Stream for security auditing |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="architecture"></a>
## Microsoft Azure Cloud Architecture

```mermaid
flowchart LR
    User["Authenticated User Browser"] -->|HTTPS / TLS| AppSvc["Azure App Service (Gunicorn + Flask 2.2.5)"]
    User -. "OAuth 2.0 Sign-In (/getAToken)" .-> Entra["Microsoft Entra ID (MSAL Multi-Tenant)"]
    Entra -. "ID Token Claims + Access Token" .-> AppSvc

    AppSvc -->|SQLAlchemy + pymssql - Port 1433| AzureSQL[("Azure SQL Database - USERS & POSTS")]
    AppSvc -->|BlockBlobService - Upload / Delete| Blob[("Azure Blob Storage - images container")]
    User -->|Direct Image CDN Fetch| Blob
    AppSvc -->|Gunicorn Logger| Logs["Azure App Service Log Stream"]

    style User fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style AppSvc fill:#111827,stroke:#818cf8,stroke-width:1.5px,color:#f8fafc
    style Entra fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
    style AzureSQL fill:#0b1120,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc
    style Blob fill:#171c2b,stroke:#a5b4fc,stroke-width:1.5px,color:#f8fafc
    style Logs fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
```

### Deployment Decision Summary (App Service vs. VM — [`WRITEUP.md`](WRITEUP.md))

| Dimension | Azure App Service (Chosen ✅) | Azure Virtual Machine |
| :--- | :--- | :--- |
| **Cost Efficiency** | Shared App Service Plan across apps; pay for PaaS tier | Can deallocate when idle, but carries OS/patch overhead |
| **Scalability** | Native horizontal/vertical auto-scaling built in | Requires VM Scale Sets (VMSS) and manual orchestration |
| **Developer Workflow** | Direct Git / CI deployment with zero OS maintenance | Requires manual server provisioning, reverse proxy & TLS setup |
| **When to Reconsider** | Ideal up to 14 GB RAM / 4 vCPUs | Shift to VMs only for heavy custom compute or OS-level dependencies |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="screenshots"></a>
## Live Application & Azure Portal Showcase

### Application UI (Deployed on Azure App Service)

| Latest Articles Dashboard (Glassmorphism Dark UI) | Create / Edit Article Form |
| :---: | :---: |
| <img src="screenshots/Screenshot%202026-05-04%20at%203.59.37%E2%80%AFPM.png" alt="Article CMS Home Dashboard" width="460" /> | <img src="screenshots/Screenshot%202026-05-04%20at%203.59.14%E2%80%AFPM.png" alt="Create Post Form" width="460" /> |
| *Responsive article cards backed by Azure SQL & Blob Storage images* | *Article creation form supporting Title, Subtitle, Author, Body & Image upload* |

### Provisioned Azure Cloud Infrastructure

| Azure Resource Group (`cms-resource-group`) | Azure SQL Database Query Editor (`POSTS`) |
| :---: | :---: |
| <img src="screenshots/Screenshot%202026-05-04%20at%204.02.55%E2%80%AFPM.png" alt="Azure Resource Group" width="460" /> | <img src="screenshots/Screenshot%202026-05-04%20at%204.11.16%E2%80%AFPM.png" alt="Azure SQL Query Editor" width="460" /> |
| *App Service, App Service Plan, SQL Server/DB & Storage Account* | *Live SQL query verifying persisted posts, subtitles & randomized blob filenames* |

<details>
<summary><b>🔍 View Additional Azure Proofs (Blob Storage, Entra ID App Registration & Live Auth Log Stream)</b></summary>
<br/>

| Azure Blob Storage Endpoints (`cmsimages12345`) | Microsoft Entra ID App Registration |
| :---: | :---: |
| <img src="screenshots/Screenshot%202026-05-04%20at%204.13.01%E2%80%AFPM.png" alt="Azure Blob Storage Endpoints" width="460" /> | <img src="screenshots/Screenshot%202026-05-04%20at%204.15.25%E2%80%AFPM.png" alt="Microsoft Entra ID App Registration" width="460" /> |
| *Provisioned Blob service endpoint for article images* | *Multi-tenant Entra ID application registration with active client secrets* |

<br/>
<div align="center">
  <img src="screenshots/Screenshot%202026-05-04%20at%204.19.01%E2%80%AFPM.png" alt="Azure App Service Log Stream" width="850" />
  <br/>
  <em>Azure App Service live Gunicorn Log Stream capturing both failed credential attempts and successful Microsoft Entra ID logins.</em>
</div>
</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="routes"></a>
## Application Routes & Database Schema

### Flask Route Reference (`FlaskWebProject/views.py`)

| Method | Route | Auth | Description |
| :---: | :--- | :---: | :--- |
| `GET` | `/`, `/home` | Required | Renders the article feed with images sourced from Azure Blob Storage |
| `GET`, `POST` | `/new_post` | Required | Displays creation form and persists new article + uploaded image blob |
| `GET`, `POST` | `/post/<int:id>` | Required | Loads existing article for editing and replaces image blob if updated |
| `GET` | `/delete/<int:id>` | Required | Deletes the article from Azure SQL and removes its associated blob |
| `GET`, `POST` | `/login` | Public | Handles local credential login (with audit logging) or redirects to Entra ID |
| `GET` | `/getAToken` | Public | OAuth 2.0 callback exchanging auth code via MSAL and auto-provisioning user |
| `GET` | `/logout` | Authenticated | Clears Flask-Login + server-side session token cache and signs out of Entra ID |
| `GET` | `/migrate` | Public Helper | Idempotently adds `subtitle VARCHAR(150)` and expands `body` to `VARCHAR(MAX)` |

### Database Tables (`sql_scripts/`)
- **`USERS`**: `id (PK)`, `username (VARCHAR 64, UNIQUE)`, `password_hash (VARCHAR 128)`
- **`POSTS`**: `id (PK)`, `title (VARCHAR 150)`, `subtitle (VARCHAR 150)`, `author (VARCHAR 75)`, `body (VARCHAR MAX)`, `image_path (VARCHAR 100)`, `timestamp (DATETIME)`, `user_id (FK -> USERS.id)`

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend** | ![Flask](https://img.shields.io/badge/Flask-2.2.5-1E293B?logo=flask&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Python 3.10 web framework, routing, sessions, and Jinja2 templating |
| **ORM & Forms** | ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-Flask--WTF_1.2.1-1E293B?logo=python&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Declarative models, CSRF-protected forms, and file upload validation |
| **Identity & Auth** | ![MSAL](https://img.shields.io/badge/MSAL_1.25.0-Flask--Login_0.6.3-1E293B?logo=microsoft&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Microsoft Entra ID OAuth 2.0 token acquisition & session management |
| **Database** | ![Azure SQL](https://img.shields.io/badge/Azure_SQL-pymssql_2.2.11-1E293B?logo=microsoftsqlserver&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Managed relational MSSQL database in Azure |
| **Object Storage** | ![Azure Blob](https://img.shields.io/badge/Azure_Blob-azure--storage_0.36.0-1E293B?logo=microsoftazure&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Scalable cloud image hosting for article media |
| **Cloud Hosting** | ![App Service](https://img.shields.io/badge/Azure_App_Service-Gunicorn-1E293B?logo=microsoftazure&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Managed Linux PaaS runtime with built-in TLS and Log Stream |
| **Frontend** | ![HTML5 CSS3](https://img.shields.io/badge/HTML5-CSS3_Glassmorphism-1E293B?logo=html5&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Dark-mode responsive layout, Bootstrap, and jQuery |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## Getting Started

### Prerequisites
- **Python 3.10+**
- Provisioned **Azure SQL Database**, **Azure Storage Account** (Blob container), and **Microsoft Entra ID App Registration**

### 1. Clone the Repository & Install Dependencies
```bash
git clone https://github.com/j-pushkaraj/udacity-azure-cms-project.git
cd udacity-azure-cms-project
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Initialize Azure SQL Tables
Run the DDL scripts in `sql_scripts/` against your Azure SQL database in order:
1. `sql_scripts/users-table-init.sql`
2. `sql_scripts/posts-table-init.sql`

### 3. Configure Environment Variables
Export the required environment variables consumed by [`config.py`](config.py):

```bash
export SECRET_KEY="your-flask-secret-key"
export BLOB_ACCOUNT="your-storage-account-name"
export BLOB_STORAGE_KEY="your-storage-account-key"
export BLOB_CONTAINER="images"
export SQL_SERVER="your-sql-server.database.windows.net"
export SQL_DATABASE="your-database-name"
export SQL_USER_NAME="your-sql-admin"
export SQL_PASSWORD="your-sql-password"
export CLIENT_ID="your-entra-id-application-client-id"
export CLIENT_SECRET="your-entra-id-client-secret"
```

### 4. Run Locally over HTTPS (Required for Entra ID Redirects)
`application.py` runs with `ssl_context='adhoc'` on port **`5555`** by default:
```bash
python application.py
```
Open **`https://localhost:5555`** (ensure `https://localhost:5555/getAToken` is registered as a Redirect URI in Microsoft Entra ID).

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="structure"></a>
## Project Structure

```text
udacity-azure-cms-project/
├── application.py                                     # WSGI / local HTTPS (port 5555) entry point + Gunicorn logger
├── config.py                                          # Azure SQL, Blob Storage & MSAL Entra ID configuration
├── requirements.txt                                   # Pinned Python 3.10 / Flask / Azure / MSAL dependencies
├── WRITEUP.md                                         # Architectural comparison: Azure App Service vs. Virtual Machine
├── LICENSE                                            # Udacity & Microsoft MIT license notices
├── FlaskWebProject/
│   ├── __init__.py                                    # Flask app, SQLAlchemy, Session & LoginManager init
│   ├── models.py                                      # User & Post ORM models + Azure BlockBlobService upload/delete
│   ├── forms.py                                       # Flask-WTF LoginForm & PostForm (with Subtitle & image validator)
│   ├── views.py                                       # Auth, MSAL OAuth 2.0, CRUD, blob cleanup & /migrate routes
│   ├── static/                                        # Custom dark-mode CSS, Bootstrap, jQuery & MS sign-in SVG
│   └── templates/                                     # Jinja2 views (layout, index, login, post, auth_error)
├── sql_scripts/
│   ├── users-table-init.sql                           # USERS schema & default admin seed
│   └── posts-table-init.sql                           # POSTS schema & sample article seed
├── screenshots/                                       # Deployed UI & Azure Portal verification captures
└── README.md
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

## Author & License

<div align="center">

Crafted with ❤️ by **[Pushkaraj Joshi](https://github.com/j-pushkaraj)**

[![GitHub Profile](https://img.shields.io/badge/GitHub-j--pushkaraj-1E293B?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0)](https://github.com/j-pushkaraj)

Licensed under the terms in [`LICENSE`](LICENSE).

<br/>

<img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/footer.svg" width="100%" alt="Footer Wave" />
</div>
