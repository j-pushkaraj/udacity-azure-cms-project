<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0c4a6e,50:0284c7,100:38bdf8&height=210&section=header&text=Azure%20Article%20CMS&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Cloud-Native%20Flask%20CMS%20with%20Entra%20ID%2C%20Azure%20SQL%20and%20Blob%20Storage&descAlignY=60&descSize=17&animation=fadeIn" width="100%" alt="Azure Article CMS Banner" />
  <p>
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=760&height=34&lines=Cloud-Native+Flask+CMS+Deployed+on+Microsoft+Azure+App+Service;Microsoft+Entra+ID+OAuth+2.0+SSO+with+MSAL+Auto-Provisioning;Azure+SQL+Persistence+and+Azure+Blob+Storage+Media+Pipeline" alt="Animated Highlights" />
  </p>


  <br/>

  <!-- Tech Stack Badges -->
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10" /></a>
  <a href="https://flask.palletsprojects.com/"><img src="https://img.shields.io/badge/Flask-2.2.5-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask 2.2.5" /></a>
  <a href="https://azure.microsoft.com/en-us/products/app-service"><img src="https://img.shields.io/badge/Azure_App_Service-PaaS-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure App Service" /></a>
  <a href="https://azure.microsoft.com/en-us/products/azure-sql/database"><img src="https://img.shields.io/badge/Azure_SQL-SQLAlchemy_2.0-0284c7?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="Azure SQL" /></a>
  <a href="https://azure.microsoft.com/en-us/products/storage/blobs"><img src="https://img.shields.io/badge/Azure_Blob-Media_Storage-38bdf8?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure Blob Storage" /></a>
  <a href="https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id"><img src="https://img.shields.io/badge/Microsoft_Entra_ID-OAuth_2.0_MSAL-0c4a6e?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Entra ID" /></a>

  <br/>

  <!-- GitHub Dynamic Badges -->
  <a href="https://github.com/j-pushkaraj/udacity-azure-cms-project/stargazers"><img src="https://img.shields.io/github/stars/j-pushkaraj/udacity-azure-cms-project?style=for-the-badge&color=0284c7&logo=github" alt="GitHub Stars" /></a>
  <a href="https://github.com/j-pushkaraj/udacity-azure-cms-project/network/members"><img src="https://img.shields.io/github/forks/j-pushkaraj/udacity-azure-cms-project?style=for-the-badge&color=38bdf8&logo=github" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/repo-size/j-pushkaraj/udacity-azure-cms-project?style=for-the-badge&color=0c4a6e&logo=files&logoColor=white" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/j-pushkaraj/udacity-azure-cms-project?style=for-the-badge&color=0369a1&logo=git&logoColor=white" alt="Last Commit" />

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
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="overview"></a>
## 🌟 Executive Overview

**Azure Article CMS** is a full-stack, cloud-native Content Management System engineered with **Python, Flask, and SQLAlchemy** and deployed end-to-end on **Microsoft Azure**. It combines a sleek dark-mode **Glassmorphism UI** with enterprise-grade **Microsoft Entra ID (OAuth 2.0 / MSAL)** single sign-on, persistent article metadata in **Azure SQL Database**, and scalable image hosting on **Azure Blob Storage**.

Beyond core CRUD workflows, the platform incorporates stand-out production enhancements—including dynamic article subtitles, cascading blob cleanup on post deletion, automatic Microsoft identity provisioning from ID token claims, and real-time Gunicorn authentication audit logging streamed directly in Azure App Service. A companion architectural trade-off study (**Azure App Service vs. Azure VM**) is documented in [`WRITEUP.md`](WRITEUP.md).

> 🌐 **Azure App Service Deployment:** [`https://udacity-cms-app-1777880114.azurewebsites.net/`](https://udacity-cms-app-1777880114.azurewebsites.net/)

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="features"></a>
## ✨ Key Features Matrix

| Domain | Capability | Implementation Highlights |
| :--- | :--- | :--- |
| 🎨 **Modern Dark-Mode UI** | Glassmorphism Card Dashboard | Responsive dark-themed article feed and editor forms built with custom CSS3, Bootstrap, and Flask Jinja2 templates |
| 🔐 **Enterprise Identity** | Dual Auth + Microsoft Entra ID SSO | Supports local Werkzeug hashed credentials alongside multi-tenant OAuth 2.0 Authorization Code flow via **MSAL 1.25** |
| 👤 **Auto User Provisioning** | Microsoft Account Claims Sync | Extracts `name` / `preferred_username` from `id_token_claims` to auto-provision and track Entra ID users in Azure SQL |
| ☁️ **Azure Blob Media Pipeline** | Secure Upload & Orphan Cleanup | Uploads randomized `.jpg`/`.png` filenames directly to Blob Storage and automatically deletes old/orphaned blobs on update or deletion |
| 📝 **Full Article Lifecycle** | Create, Edit, Subtitle & Delete | Extended `POSTS` schema with `subtitle` support, expanded `VARCHAR(MAX)` bodies (`/migrate`), and one-click article + blob deletion |
| 📜 **Real-Time Audit Logging** | Gunicorn & Azure Log Stream | Emits structured `login successful` and `login failed` events into Azure App Service Runtime Log Stream for security auditing |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="architecture"></a>
## 🏗️ Microsoft Azure Cloud Architecture

```mermaid
flowchart LR
    User["Authenticated User Browser"] -->|HTTPS / TLS| AppSvc["Azure App Service (Gunicorn + Flask 2.2.5)"]
    User -. "OAuth 2.0 Sign-In (/getAToken)" .-> Entra["Microsoft Entra ID (MSAL Multi-Tenant)"]
    Entra -. "ID Token Claims + Access Token" .-> AppSvc

    AppSvc -->|SQLAlchemy + pymssql - Port 1433| AzureSQL[("Azure SQL Database - USERS & POSTS")]
    AppSvc -->|BlockBlobService - Upload / Delete| Blob[("Azure Blob Storage - images container")]
    User -->|Direct Image CDN Fetch| Blob
    AppSvc -->|Gunicorn Logger| Logs["Azure App Service Log Stream"]

    style User fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#ffffff
    style AppSvc fill:#0284c7,stroke:#7dd3fc,stroke-width:2px,color:#ffffff
    style Entra fill:#0369a1,stroke:#38bdf8,stroke-width:2px,color:#ffffff
    style AzureSQL fill:#075985,stroke:#bae6fd,stroke-width:2px,color:#ffffff
    style Blob fill:#0ea5e9,stroke:#e0f2fe,stroke-width:2px,color:#ffffff
    style Logs fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#ffffff
```

### Deployment Decision Summary (App Service vs. VM — [`WRITEUP.md`](WRITEUP.md))

| Dimension | Azure App Service (Chosen ✅) | Azure Virtual Machine |
| :--- | :--- | :--- |
| **Cost Efficiency** | Shared App Service Plan across apps; pay for PaaS tier | Can deallocate when idle, but carries OS/patch overhead |
| **Scalability** | Native horizontal/vertical auto-scaling built in | Requires VM Scale Sets (VMSS) and manual orchestration |
| **Developer Workflow** | Direct Git / CI deployment with zero OS maintenance | Requires manual server provisioning, reverse proxy & TLS setup |
| **When to Reconsider** | Ideal up to 14 GB RAM / 4 vCPUs | Shift to VMs only for heavy custom compute or OS-level dependencies |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="screenshots"></a>
## 📸 Live Application & Azure Portal Showcase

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
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="routes"></a>
## 📡 Application Routes & Database Schema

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
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## 🛠️ Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend** | ![Flask](https://img.shields.io/badge/Flask-2.2.5-000000?style=flat-square&logo=flask&logoColor=white) | Python 3.10 web framework, routing, sessions, and Jinja2 templating |
| **ORM & Forms** | ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-Flask--WTF_1.2.1-0284c7?style=flat-square&logo=python&logoColor=white) | Declarative models, CSRF-protected forms, and file upload validation |
| **Identity & Auth** | ![MSAL](https://img.shields.io/badge/MSAL_1.25.0-Flask--Login_0.6.3-0c4a6e?style=flat-square&logo=microsoft&logoColor=white) | Microsoft Entra ID OAuth 2.0 token acquisition & session management |
| **Database** | ![Azure SQL](https://img.shields.io/badge/Azure_SQL-pymssql_2.2.11-0078D4?style=flat-square&logo=microsoftsqlserver&logoColor=white) | Managed relational MSSQL database in Azure |
| **Object Storage** | ![Azure Blob](https://img.shields.io/badge/Azure_Blob-azure--storage_0.36.0-38bdf8?style=flat-square&logo=microsoftazure&logoColor=white) | Scalable cloud image hosting for article media |
| **Cloud Hosting** | ![App Service](https://img.shields.io/badge/Azure_App_Service-Gunicorn-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) | Managed Linux PaaS runtime with built-in TLS and Log Stream |
| **Frontend** | ![HTML5 CSS3](https://img.shields.io/badge/HTML5-CSS3_Glassmorphism-E34F26?style=flat-square&logo=html5&logoColor=white) | Dark-mode responsive layout, Bootstrap, and jQuery |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## 🚀 Getting Started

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
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="structure"></a>
## 📂 Project Structure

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
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

## 👤 Author & License

<div align="center">

Crafted with ❤️ by **[Pushkaraj Joshi](https://github.com/j-pushkaraj)**

[![GitHub Profile](https://img.shields.io/badge/GitHub-j--pushkaraj-0284c7?style=for-the-badge&logo=github&logoColor=white)](https://github.com/j-pushkaraj)

Licensed under the terms in [`LICENSE`](LICENSE).

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0c4a6e,50:0284c7,100:38bdf8&height=110&section=footer" width="100%" alt="Footer Wave" />
</div>
