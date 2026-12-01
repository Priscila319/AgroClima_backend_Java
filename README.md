# Backend Java — AgroClima API

API Spring Boot responsável por autenticação JWT, RBAC, usuários, variedades, plantações, configurações, auditoria e persistência em **MySQL Server**. O ORM continua sendo JPA/Hibernate; MySQL Workbench é opcional e serve como cliente gráfico para administrar o servidor, não como banco ou ORM. O serviço Python consome esta API e não acessa o banco diretamente.

## Requisitos locais

- JDK 21;
- Maven 3.9+;
- MySQL Server 8.4+ em `localhost:3306`;
- MySQL Workbench opcional.

Docker não é necessário para iniciar ou desenvolver a API.

## Criar o banco e configurar localmente

No MySQL Workbench, conecte-se ao servidor local e execute no SQL Editor (como usuário administrativo):

```sql
CREATE DATABASE agroclima
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'agroclima'@'localhost' IDENTIFIED BY 'DEFINA_UMA_SENHA_LOCAL';
GRANT ALL PRIVILEGES ON agroclima.* TO 'agroclima'@'localhost';
```

Depois de copiar `backend/java/.env.example` para `backend/java/.env`, configure:

- `DATABASE_URL=jdbc:mysql://localhost:3306/agroclima`, `DATABASE_USER` e `DATABASE_PASSWORD` para o servidor local;
- `JWT_SECRET` e `INTERNAL_API_KEY` como segredos aleatórios independentes com pelo menos 32 bytes;
- `FIELD_ENCRYPTION_KEY`: chave AES-256 (Base64 de 32 bytes, `openssl rand -base64 32`) que cifra o telefone dos usuários no banco. Guarde-a fora do Git; sem ela a API não sobe e, se for perdida, os telefones cifrados não podem ser recuperados;
- `INITIAL_ADMIN_EMAIL` e `INITIAL_ADMIN_PASSWORD` para criar o primeiro Administrador;
- `DATABASE_SSL_MODE` (`PREFERRED` por padrão; use `REQUIRED` ou `VERIFY_CA` em produção) e `SWAGGER_ENABLED` (`false` por padrão);
- `CORS_ALLOWED_ORIGINS` com as origens locais permitidas, sem wildcard;
- `SERVER_ADDRESS=127.0.0.1` para o processo local e `PORT=8080`.

O Spring Boot não lê `.env` automaticamente. Use `bash backend/java/run-local.sh` em Linux/macOS ou `backend/java/run-local.ps1` no PowerShell; os scripts carregam as variáveis e iniciam `mvn spring-boot:run`. Também é possível exportar as variáveis manualmente.

A senha administrativa deve ter pelo menos 8 caracteres, conter letra e número e obedecer ao limite de tamanho. Não versione o `.env` real. O Workbench sozinho não substitui o MySQL Server: ambos precisam estar instalados/iniciados para abrir uma conexão.

A migration `src/main/resources/db/migration/V1__create_agroclima_schema.sql` cria as tabelas da aplicação, os papéis/permissões e as cinco variedades existentes no frontend. Flyway aplica a migration no startup e Hibernate valida o schema (`ddl-auto=validate`). Após iniciar a API, atualize os schemas no Workbench para conferir as tabelas. O projeto não migra dados já existentes em PostgreSQL; use um schema MySQL limpo e trate uma eventual transferência de dados separadamente.

## Executar e verificar

```bash
bash backend/java/run-local.sh
```

A API local fica em `http://localhost:8080`:

- Swagger UI: `/swagger-ui.html` (somente com `SWAGGER_ENABLED=true`);
- OpenAPI JSON: `/v3/api-docs` (somente com `SWAGGER_ENABLED=true`);
- Health: `/actuator/health`.

## Prefixos e proteção

- `/api/auth/login`: público (emite JWT). `/api/auth/me`: autenticado; devolve o perfil e as permissões efetivas (`permissionKeys`). **Cadastro público removido** — não existe `/api/auth/register`;
- `/api/users/**`: exige `users.manage` (criação de contas é exclusiva do administrador). Telefones são validados e normalizados para dígitos com DDI 55;
- `/api/roles/**`, `/api/permissions`: exigem `rbac.manage`;
- `/api/settings`: leitura/escrita exigem `settings.manage`. `/api/settings/public`: qualquer usuário autenticado (identidade visual, tema e tokens de design);
- `/api/audit-events`: leitura exige `logs.read`; registro de evento próprio exige autenticação;
- `/api/plantations/**`: escopo por proprietário, papel e permissões aplicados no servidor; datas controladas pela API;
- `/api/varieties/**`: consulta autenticada; inclusão e desativação somente pelo Administrador;
- `/api/climate/readings/**`: consulta autenticada;
- `/api/internal/climate-readings/**`: integração Python → Java autenticada por `X-Internal-Api-Key`.

A sessão usa JWT stateless; senhas são armazenadas com BCrypt. O logout remove o token do cliente; a validade é controlada por `JWT_TTL_MINUTES`. Falhas consecutivas podem bloquear a conta temporariamente.

## Testes

```bash
cd backend/java
mvn test
```

Testes unitários não precisam de Docker. `MySqlPersistenceTest` usa Testcontainers com MySQL e é configurado para ser ignorado se Docker não estiver disponível. Sem Docker, valide o schema e a persistência executando a API contra o MySQL Server local configurado acima.
## Nuvem: publicação, CI/CD e operação

### 1. URL do sistema publicado
- Frontend: https://agroclimacloud.netlify.app
- API Java: https://agroclima-backend-java-1.onrender.com
- API Python: https://agroclima-backend-python.onrender.com

### 2. Provedores e modelo de serviço
| Componente | Serviço | Modelo |
|---|---|---|
| Frontend | Netlify (site estático + CDN) | PaaS |
| API Java (Spring Boot) | Render Web Service, Docker | PaaS |
| API Python (FastAPI) | Render Web Service, Docker | PaaS |
| Banco de dados | MySQL gerenciado no Railway | PaaS (banco gerenciado) |
| CI/CD | GitHub Actions | SaaS |
| Sensores | ThingSpeak | SaaS |

Implantação: nuvem pública com mais de um provedor. Não há armazenamento de objetos porque o sistema não recebe upload de arquivos.

### 3. Arquitetura
```mermaid
flowchart LR
  U[Usuário / navegador] -->|HTTPS| N[Netlify: frontend + proxy /api]
  N -->|/api/java| J[Render: API Java]
  N -->|/api/python| P[Render: API Python]
  P -->|chave interna| J
  J -->|JDBC + TLS| D[(Railway: MySQL)]
  J -->|HTTPS| T[ThingSpeak]
  G[GitHub Actions] -.->|netlify deploy| N
  G -.->|deploy hook| J
  G -.->|deploy hook| P
```

### 4. Pipeline
Cada repositório tem um workflow em `.github/workflows/`:
- **A cada push e pull request:** instala dependências, faz o build e roda os testes.
- **Push na `main`:** depois que a validação passa, publica automaticamente e confere a saúde do serviço.
- **Backup (repositório da API Java):** `backup-db.yml`, todo domingo, gera um dump do MySQL.

As execuções ficam na aba **Actions** de cada repositório.

### 5. Refazer o deploy do zero
1. **Banco:** criar um MySQL no Railway e anotar host, porta, banco, usuário e senha.
2. **API Java:** no Render, *New > Blueprint* apontando para o repositório (usa o `render.yaml`); preencher as variáveis marcadas como segredo; copiar a *Deploy Hook URL* do serviço.
3. **API Python:** mesmo processo, com o `render.yaml` do repositório Python.
4. **Frontend:** criar o site no Netlify (o `netlify.toml` já define build e proxy); copiar o *Site ID* e criar um *Personal Access Token*.
5. **GitHub:** em cada repositório, *Settings > Environments > production > Secrets*:
   - Frontend: `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID`
   - Java e Python: `RENDER_DEPLOY_HOOK_URL`
   - Java (backup): `BACKUP_DB_HOST`, `BACKUP_DB_PORT`, `BACKUP_DB_USER`, `BACKUP_DB_PASSWORD`, `BACKUP_DB_NAME`
6. Fazer um push na `main`; o pipeline publica tudo.

### 6. Variáveis de ambiente (sem valores reais)
Veja `.env.example` de cada repositório. Em produção, as principais são:
- **API Java:** `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_SSL_MODE=REQUIRED`, `JWT_SECRET`, `INTERNAL_API_KEY`, `FIELD_ENCRYPTION_KEY`, `INITIAL_ADMIN_EMAIL`, `INITIAL_ADMIN_PASSWORD`, `THINGSPEAK_CHANNEL_ID`, `THINGSPEAK_READ_API_KEY`, `CORS_ALLOWED_ORIGINS`, `SEED_CLIMATE_ENABLED=false`, `SWAGGER_ENABLED=false`, `SERVER_ADDRESS=0.0.0.0`
- **API Python:** `APP_ENV=production`, `JAVA_API_URL`, `INTERNAL_API_KEY`, `CORS_ALLOWED_ORIGINS`
- **Frontend:** nenhuma em produção (as chamadas `/api/*` passam pelo proxy do `netlify.toml`)

`INTERNAL_API_KEY` deve ser idêntica nas duas APIs.

### 7. Logs e verificação de saúde
- Logs: painel do Render, aba **Logs** de cada serviço (a API Python registra um `request_id` por requisição); logs de build e deploy do frontend no painel do Netlify.
- Saúde: `GET /actuator/health` (Java), `GET /health` e `GET /ready` (Python). O Render usa essas rotas como health check e o pipeline as consulta após cada deploy.

### 8. Estimativa de custos (US$/mês)
| | Uso atual | 10x usuários |
|---|---|---|
| Netlify | 0 | 0 (se dentro da franquia) |
| Render, API Java | 0 (Free) | 25 (Standard) |
| Render, API Python | 0 (Free) | 7 (Starter) |
| Railway, MySQL | aprox. 5 | aprox. 10 |
| **Total** | **aprox. 5** | **aprox. 42** |

Detalhes e premissas no relatório técnico.
