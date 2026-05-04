# Azure Article CMS

A premium Content Management System (CMS) for articles, built with Python and Flask, and fully deployed on Azure. This project demonstrates robust cloud infrastructure integration, including automated database migrations, media storage, and enterprise-grade authentication.

## 🚀 Live Demo
**URL:** [https://udacity-cms-app-1777880114.azurewebsites.net/](https://udacity-cms-app-1777880114.azurewebsites.net/)

## 🌟 Key Features
- **Modern UI/UX**: A sleek, dark-themed interface utilizing **Glassmorphism**, premium typography (Outfit), and responsive grid layouts.
- **Enterprise Authentication**: Fully integrated with **Microsoft Entra ID (OAuth 2.0)** for secure, single sign-on capabilities.
- **Cloud Infrastructure**: 
    - **Azure App Service**: Host for the Flask web application.
    - **Azure SQL Database**: Relational storage for articles and user metadata.
    - **Azure Blob Storage**: Scalable storage for article images.
- **Enhanced Functionality (Stand Out Features)**:
    - **Dynamic Subtitles**: Added support for article subtitles across the DB, forms, and UI.
    - **Full Deletion Support**: Integrated logic to delete articles and their associated blobs from storage.
    - **Personalized User Tracking**: Automatically creates and identifies users based on their Microsoft account claims.
    - **Robust Logging**: Real-time logging of authentication successes and failures.

## 🛠️ Technology Stack
- **Backend**: Python 3.10, Flask, SQLAlchemy, MSAL.
- **Frontend**: HTML5, Vanilla CSS3 (Custom Design System), jQuery.
- **Database**: Azure SQL (MSSQL) with `pymssql` driver.
- **Storage**: Azure Blob Storage.
- **Authentication**: Microsoft Entra ID (Multi-tenant).

## 📂 Project Structure
- `FlaskWebProject/`: Main application package.
- `sql_scripts/`: SQL initialization scripts for the database.
- `application.py`: WSGI entry point for the application.
- `config.py`: Centralized configuration and environment management.
- `WRITEUP.md`: Detailed analysis of deployment strategies (VM vs. App Service).

## 🔧 Local Setup
1. Clone the repository.
2. Create a virtual environment: `python -m venv venv`.
3. Install dependencies: `pip install -r requirements.txt`.
4. Configure environment variables in `.env` (see `config.py` for required keys).
5. Run the app: `python application.py`.

## 📜 License
This project is licensed under the MIT License.