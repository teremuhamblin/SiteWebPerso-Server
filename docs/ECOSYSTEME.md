# 🔗 Écosystème SiteWebPerso

## Vue d’ensemble

```mermaid
flowchart LR
    V[🌐 Visiteur] --> S[✨ SiteWebPerso]
    V --> C[🧩 SiteWebPerso-Client]
    C -->|submodule| S
    C -->|API REST| API[🖥️ SiteWebPerso-Server]
    S -->|API REST| API
    API --> ST[(💾 Stockage & sauvegardes)]
```

## Rôles
- **SiteWebPerso** : site vitrine, design, pages.
- **SiteWebPerso-Client** : instance client, intègre SiteWebPerso en submodule, configuration dans `client-config/`.
- **SiteWebPerso-Server** : API (auth, upload, download, restore, status), sauvegardes, admin.

## Flux
1. Le client affiche le site et appelle l’API du serveur.
2. Le serveur stocke, sauvegarde et restaure les données.
3. Les workflows GitHub Actions vérifient chaque dépôt (CI + CodeQL, Ubuntu).

## Liens
- https://github.com/teremuhamblin/SiteWebPerso
- https://github.com/teremuhamblin/SiteWebPerso-Client
- https://github.com/teremuhamblin/SiteWebPerso-Server
