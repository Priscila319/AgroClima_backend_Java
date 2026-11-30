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

---

## Arquitetura em Nuvem e CI/CD (Entrega de Computação em Nuvem)

### 1. URLs públicas em produção

| Serviço | Provedor (Modelo) | URL pública | Health Check |
| --- | --- | --- | --- |
| **Frontend SPA** | Netlify (PaaS / CDN) | `https://agroclimacloud.netlify.app` | HTTP `200 /` |
| **API de Domínio (Java 21)** | Render (PaaS Docker) | `https://agroclima-backend-java-1.onrender.com` | `/actuator/health` |
| **API Analítica (Python 3.11)** | Render (PaaS Docker) | `https://agroclima-backend-python.onrender.com` | `/health` |
| **Banco de Dados (MySQL 8)** | Railway / Cloud MySQL (DBaaS / PaaS) | Rede TLS privada (`DATABASE_SSL_MODE=REQUIRED`) | Conexão HikariCP + Flyway |
| **Telemetria IoT (ESP + ThingSpeak)** | MathWorks ThingSpeak (SaaS) | `https://api.thingspeak.com` (Canal `3499301`) | `/api/v1/integrations/thingspeak/status` |

### 2. Repositórios oficiais do projeto

- **Frontend:** `https://github.com/Priscila319/AgroClima_frontend`
- **Backend Java:** `https://github.com/Priscila319/AgroClima_backend_Java`
- **Backend Python:** `https://github.com/Priscila319/AgroClima_Backend_Python`

### 3. Infraestrutura como Código (IaC)

- `netlify.toml` (no repositório Frontend): define comando de build (`npm run build`), diretório `dist`, cabeçalhos de segurança HTTP e proxy reverso same-origin (`/api/java/*` e `/api/python/*`).
- `render.yaml` (nos repositórios Java e Python): declara os Web Services Docker sem root (`USER 10001` / `USER 10002`), `healthCheckPath`, variáveis não sensíveis e `autoDeploy: false` para que toda publicação passe obrigatoriamente pelo pipeline de CI/CD.

### 4. Pipeline de CI/CD (GitHub Actions)

- **API Java (`.github/workflows/ci-cd.yml`):** executa `mvn -B verify` (testes unitários + integração Testcontainers MySQL 8.4) e `docker build` em todo *push* e *Pull Request*. Em *push* na `main`, aciona o *Deploy Hook* do Render (`RENDER_DEPLOY_HOOK_URL`) e valida `/actuator/health`.
- **API Python (`.github/workflows/ci.yml`):** executa `ruff`, `mypy`, `pytest` (matriz Python 3.11 e 3.12) e teste de container Docker com checagem de `/health`; na `main`, dispara o *Deploy Hook* do Render e verifica `/health` em produção.
- **Frontend (`.github/workflows/ci-cd.yml`):** executa `npm ci`, `npm test` (73 testes automatizados) e `npm run build`; na `main`, publica no Netlify via CLI oficial (`NETLIFY_AUTH_TOKEN` e `NETLIFY_SITE_ID`) e confere HTTP 200 na URL pública.

### 5. Segurança em Nuvem

- Tráfego 100% HTTPS/TLS nas bordas (Netlify e Render) e conexão JDBC cifrada com o MySQL (`DATABASE_SSL_MODE=REQUIRED`).
- Autenticação JWT stateless (assinatura HMAC-SHA256 com `JWT_SECRET` >= 32 bytes), senhas com hash BCrypt e bloqueio temporário após tentativas inválidas.
- Controle de acesso baseado em papéis e permissões granulares (RBAC: `PRODUCER`, `ANALYST`, `ADMIN`) revalidado no backend a cada requisição.
- Criptografia de dados pessoais sensíveis em repouso (telefones cifrados no MySQL com `AES-256-GCM` via `FIELD_ENCRYPTION_KEY`).
- Isolamento de rede e serviço: a API Python não acessa o MySQL diretamente; consome apenas a rota interna `/api/internal/climate-readings` autenticada por `X-Internal-Api-Key`.
- Containers executados com usuários sem privilégio de root (`uid 10001` no Java e `uid 10002` no Python) e segredos gerenciados exclusivamente via *GitHub Secrets* e *Environment Variables* das plataformas.

### 6. Backup e Recuperação

- Workflow `.github/workflows/backup-db.yml` agendado semanalmente (`cron: '0 3 * * 0'`) e disponível sob demanda (`workflow_dispatch`), gerando dump consistente (`mysqldump --single-transaction --routines --triggers | gzip -9`) com retenção de 30 dias em artefatos privados do GitHub Actions.

### 7. Secrets necessários no GitHub (`Settings → Secrets and variables → Actions`)

- **Neste repositório (`AgroClima_backend_Java`):**
  - `RENDER_DEPLOY_HOOK_URL`: URL do *Deploy Hook* copiada no painel do Render (*Service → Settings → Deploy Hook*).
  - `MYSQL_BACKUP_HOST`, `MYSQL_BACKUP_PORT`, `MYSQL_BACKUP_DATABASE`, `MYSQL_BACKUP_USER`, `MYSQL_BACKUP_PASSWORD`: credenciais do banco MySQL em nuvem para o job semanal de backup.
- **No `AgroClima_Backend_Python`:**
  - `RENDER_DEPLOY_HOOK_URL`: URL do *Deploy Hook* do serviço Python no Render.
- **No `AgroClima_frontend`:**
  - `NETLIFY_AUTH_TOKEN`: Personal Access Token gerado no Netlify (*User Settings → Applications → Personal access tokens*).
  - `NETLIFY_SITE_ID`: *Project ID / Site ID* copiado em *Project configuration → General → Project details*.

