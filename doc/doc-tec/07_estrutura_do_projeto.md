# Estrutura do Projeto (Monorepo)

Gerada com `serverpod create mevns` (Serverpod CLI 3.4.6 + Flutter 3.41.5 + Dart 3.11.3).

## Visão Geral

```
app-mevns/
├── doc/                        # Documentação Lean Inception e Técnica
├── mevns/                      # Monorepo do Projeto Principal
│   ├── pubspec.yaml            # Workspace Dart (raiz do monorepo)
│   ├── pubspec.lock
│   ├── .github/                # CI/CD GitHub Actions (gerado pelo Serverpod)
│   ├── .vscode/                # Configurações de workspace VSCode
│   │
│   ├── mevns_server/           # [BACKEND] Servidor Dart + Serverpod
│   │   ├── bin/
│   │   │   └── main.dart       # Ponto de entrada do servidor
│   │   ├── lib/
│   │   │   └── src/            # Endpoints, models, handlers
│   │   ├── config/             # Configurações (dev, staging, production)
│   │   ├── migrations/         # Migrações de banco PostgreSQL
│   │   ├── web/                # Assets web do servidor (health checks, etc.)
│   │   ├── test/               # Testes do servidor
│   │   ├── Dockerfile          # Docker para deploy do servidor
│   │   ├── docker-compose.yaml # Sobe PostgreSQL local para desenvolvimento
│   │   └── pubspec.yaml
│   │
│   ├── mevns_client/           # [CLIENT SDK] Gerado automaticamente pelo Serverpod
│   │   ├── lib/
│   │   │   └── src/            # Classes cliente geradas (NÃO editar manualmente)
│   │   └── pubspec.yaml
│   │
│   └── mevns_flutter/          # [FRONTEND] App Flutter (Mobile + Web + Desktop)
│       ├── lib/
│       │   └── main.dart       # Ponto de entrada do app
│       ├── android/            # Plataforma Android
│       ├── ios/                # Plataforma iOS
│       ├── web/                # Plataforma Web
│       ├── windows/            # Plataforma Windows Desktop
│       ├── linux/              # Plataforma Linux Desktop
│       ├── macos/              # Plataforma macOS Desktop
│       ├── assets/             # Assets estáticos (imagens, fontes, etc.)
│       ├── test/               # Testes de widget e integração
│       └── pubspec.yaml
└── .agent/                     # Agentes e Skills do Antigravity Kit
```

## Sub-projetos

| Projeto | Responsabilidade | Dev |
|---|---|---|
| `mevns_server` | API, regras de negócio, banco de dados | `dart bin/main.dart --apply-migrations` |
| `mevns_client` | SDK Dart gerado automaticamente | Nunca editar manualmente |
| `mevns_flutter` | UI do app (Mobile/Web/Desktop) | `flutter run` |

## Como Rodar Localmente

### 1. Subir o Banco de Dados (PostgreSQL via Docker)
```bash
cd mevns/mevns_server
docker compose up --build --detach
```

### 2. Subir o Servidor
```bash
cd mevns/mevns_server
dart bin/main.dart --apply-migrations
```

### 3. Rodar o App Flutter
```bash
cd mevns/mevns_flutter
flutter run
```

## Regras de Desenvolvimento

- **Nunca editar `mevns_client/`** — é gerado automaticamente pelo `serverpod generate`.
- **Após criar/alterar endpoints** no servidor, rodar: `serverpod generate` na raiz de `mevns/`.
- **Migrações de banco**: criar com `serverpod create-migration` dentro de `mevns_server/`.
- **Estrutura de features Flutter**: seguir o padrão **feature-first** dentro de `lib/features/`.
