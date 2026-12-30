<div align="center">

![SiteWebPerso-Server](assets/banner.svg)

# 🖥️ SiteWebPerso-Server

### Serveur de stockage, d’API et de gestion des sauvegardes pour SiteWebPerso

[![Version](https://img.shields.io/badge/version-1.0.0-2563eb?style=for-the-badge)](https://github.com/teremuhamblin/SiteWebPerso-Server/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/teremuhamblin/SiteWebPerso-Server/ci.yml?branch=main&style=for-the-badge&label=CI)](https://github.com/teremuhamblin/SiteWebPerso-Server/actions/workflows/ci.yml)

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](#)
[![Licence](https://img.shields.io/badge/licence-MIT-339933?style=for-the-badge)](LICENSE)

</div>

## 📑 Sommaire

- [🚀 Fonctionnalités](#-fonctionnalités)
- [🔄 Vue d’ensemble](#-vue-densemble)
- [📚 Documentation](#-documentation)

## 🚀 Fonctionnalités

- 🔌 API REST (upload, download, restore, status, auth)
- 💾 Sauvegardes complètes + incrémentielles
- 🛠️ Interface admin (dashboard, logs, backups)
- 📈 Monitoring et alertes
- 🤖 Scripts automatiques
- 🔐 Configuration serveur (Nginx, sécurité)

## 🔄 Vue d’ensemble

```mermaid
flowchart LR
    C[✨ SiteWebPerso] --> API[🔌 API REST]
    API --> ST[(💾 Stockage & sauvegardes)]
    API --> AD[🛠️ Interface admin]
```

## 📚 Documentation

![Documentation](assets/docs.svg)

- [Installation](docs/install.md) · [API](docs/api_reference.md) · [Structure](docs/Structure.md) · [Feuille de route](docs/ROADMAP.md)

![Déploiement](assets/deploy.svg)

## 🔗 Écosystème SiteWebPerso

Les trois projets travaillent ensemble :

```mermaid
flowchart LR
    S[✨ SiteWebPerso<br/>site vitrine] --> C[🧩 SiteWebPerso-Client<br/>client]
    C --> API[🖥️ SiteWebPerso-Server<br/>API & sauvegardes]
    S --> API
```

| Projet | Rôle | Dépôt |
| --- | --- | --- |
| ✨ SiteWebPerso | Site vitrine moderne | [teremuhamblin/SiteWebPerso](https://github.com/teremuhamblin/SiteWebPerso) |
| 🧩 SiteWebPerso-Client | Client officiel (dépendance) | [teremuhamblin/SiteWebPerso-Client](https://github.com/teremuhamblin/SiteWebPerso-Client) |
| 🖥️ SiteWebPerso-Server | Stockage, API, sauvegardes | [teremuhamblin/SiteWebPerso-Server](https://github.com/teremuhamblin/SiteWebPerso-Server) |

📖 Architecture commune : [docs/ECOSYSTEME.md](docs/ECOSYSTEME.md)
