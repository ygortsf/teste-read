Aqui está a versão nova, completa, limpa (sem duplicação) e atualizada do `README.md` do backend do PresenSee:

```markdown
# PresenSee — Backend

API REST do sistema **PresenSee** para gestão escolar, controle de frequência, prevenção à evasão, ocorrências, eventos, suporte e assistente analítico com inteligência artificial. Implementada em **Node.js**, **Express** e **TypeScript**, com persistência em **PostgreSQL** via **Prisma ORM**, autenticação **JWT** e isolamento multi-tenant por escola.

## Arquitetura e Tecnologias

- **Runtime e servidor HTTP:** Node.js, TypeScript e Express.
- **Banco de dados e ORM:** PostgreSQL (hospedado no NeonDB) com Prisma ORM.
- **Autenticação e segurança:** JSON Web Token (`jsonwebtoken`) e hash de senhas com `bcryptjs`.
- **Upload e mídia:** Multer integrado ao Cloudinary (`presensee_biometria` e `presensee_atestados`).
- **Mensageria:** Resend (com fallback para SMTP / Nodemailer) para envio de credenciais e notificações por e-mail.
- **Assistente de IA:** endpoint `/api/chat` integrado à Groq API com contexto extraído do banco e resposta estruturada em JSON.
- **Módulo de reconhecimento facial:** terminal web em React + Vite com `@vladmandic/face-api` consumindo a API do backend para registro automático de presença (`FACIAL_WEB`).
- **Configuração:** variáveis de ambiente via `dotenv`.

Na inicialização (`src/server.ts`), o servidor carrega as variáveis de ambiente, habilita CORS e parser JSON, registra as rotas públicas antes do middleware JWT, aplica a proteção de autenticação nas rotas privadas e só inicia o listener HTTP após validar a conexão com o banco.

## Estrutura do Repositório

```text
src/
  server.ts              # Inicialização do Express, middlewares e conexão com o banco
  routes/index.ts        # Registro das rotas públicas e protegidas
  controllers/           # Regras de negócio e consultas por módulo
  middlewares/           # Autenticação JWT e upload de arquivos
  lib/prisma.ts          # Instância compartilhada do PrismaClient
prisma/
  schema.prisma          # Modelos, enums e relacionamentos do banco
  seed.ts                # Seed inicial do administrador
  migrations/            # Histórico de migrations SQL

```

## Pré-requisitos e Instalação

* **Node.js** e **npm** instalados no ambiente.
* **PostgreSQL** acessível (ex.: NeonDB), com `DATABASE_URL` e `DIRECT_URL` configuradas.
* Contas e credenciais dos serviços integrados conforme os módulos utilizados (**Cloudinary**, **Groq API**, **Resend** / SMTP).

Instalação das dependências:

```sh
npm install

```

Executar em modo de desenvolvimento:

```sh
npm run dev

```

Por padrão, o servidor sobe na porta `3333` (configurável via `PORT`).

## Variáveis de Ambiente

| Variável | Obrigatória | Finalidade |
| --- | --- | --- |
| `DATABASE_URL` | Sim | String de conexão principal do PostgreSQL para o Prisma |
| `DIRECT_URL` | Sim | Conexão direta do PostgreSQL utilizada pelo datasource do Prisma |
| `JWT_SECRET` | Sim (em produção) | Chave secreta usada para assinar e validar tokens JWT |
| `PORT` | Não | Porta HTTP da aplicação (padrão: `3333`) |
| `FRONTEND_URL` | Não | URL do front-end usada em links de acesso e configurações de origem |
| `CLOUDINARY_CLOUD_NAME` | Para uploads | Nome do cloud no Cloudinary |
| `CLOUDINARY_API_KEY` | Para uploads | Chave de API do Cloudinary |
| `CLOUDINARY_API_SECRET` | Para uploads | Segredo de API do Cloudinary |
| `GROQ_API_KEY` | Para `/api/chat` | Chave de autenticação da Groq API |
| `RESEND_API_KEY` | Não | Chave da API do Resend para envio de e-mails |
| `RESEND_FROM` | Não | Endereço/remetente padrão utilizado pelo Resend |
| `SMTP_HOST` | Não | Host SMTP alternativo (padrão: `smtp.gmail.com`) |
| `SMTP_PORT` | Não | Porta SMTP alternativa (padrão: `587`) |
| `SMTP_USER` | Não | Usuário de autenticação SMTP |
| `SMTP_PASS` | Não | Senha ou senha de aplicativo SMTP |

## Scripts Disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Executa o servidor em modo desenvolvimento com hot-reload (`tsx watch`) |
| `npm run build` | Gera o Prisma Client e compila o TypeScript para `dist/` |
| `npm start` | Sincroniza o schema e inicia o servidor compilado (`dist/server.js`) |
| `npm run postinstall` | Gera o Prisma Client após a instalação de dependências |

### Seed Inicial

Para criar ou atualizar o usuário administrador inicial (`admin@presensee.com`):

```sh
npx tsx prisma/seed.ts

```

Altere a senha padrão imediatamente após o primeiro acesso em ambientes compartilhados ou produtivos.

## Banco de Dados e Multi-Tenancy

O schema do Prisma define os modelos principais do sistema em PostgreSQL, mapeados para tabelas como `escolas`, `usuarios`, `turmas`, `alunos`, `chamadas`, `alertas`, `notas`, `ocorrencias`, `eventos`, `chamados`, `comunicados`, `auditoria` e `notificacoes_lidas`, além dos enums `Role` (`ADMIN`, `MANAGER`, `TEACHER`, `MONITOR`), `AttendanceStatus` (`PRESENT`, `ABSENT`, `EXCUSED`) e `AlertStatus` (`PENDING`, `RESOLVED`).

* **Isolamento por escola (`escolaId`):** usuários não `ADMIN` têm suas consultas e operações restritas à escola vinculada ao seu token JWT, enquanto o perfil `ADMIN` possui visão global.
* **Unicidade por escola:** matrículas e e-mails de alunos respeitam o escopo da respectiva escola (`[escolaId, registration]` e `[escolaId, email]`).
* **Bloqueio de instituição:** usuários não `ADMIN` vinculados a uma escola bloqueada têm o acesso barrado no login.

## Autenticação e Perfis

As rotas protegidas exigem o cabeçalho:

```http
Authorization: Bearer <token>

```

O token JWT possui validade de **1 dia** e carrega `id`, `name`, `role` e `escolaId`. Usuários com `primeiroAcesso: true` recebem resposta `403` (`requirePasswordChange: true`) no login até concluírem a troca inicial de senha via `POST /api/change-initial-password`.

| Perfil | Papel no Sistema |
| --- | --- |
| `ADMIN` | Administração global, gestão de escolas, comunicados e auditoria |
| `MANAGER` | Gestão escolar vinculada à instituição |
| `TEACHER` | Acompanhamento docente e registros acadêmicos/de frequência na escola |
| `MONITOR` | Monitoramento de presença, entrada e risco de evasão na escola |

## Endpoints da API

Prefixo base: `/api`.

### Rotas Públicas

| Método | Rota | Finalidade |
| --- | --- | --- |
| `GET` | `/api/status` | Verifica se a API está online |
| `POST` | `/api/login` | Autentica o usuário e emite o token JWT |
| `POST` | `/api/setup` | Realiza configuração/criação inicial de usuário |
| `POST` | `/api/change-initial-password` | Atualiza a senha de usuário em primeiro acesso |

### Rotas Protegidas (JWT)

| Módulo | Endpoints Principais |
| --- | --- |
| **Dashboard e IA** | `GET /api/dashboard`, `POST /api/chat` |
| **Escolas** | `GET /api/escolas`, `POST /api/escolas`, `PATCH /api/escolas/:id/status`, `POST /api/escolas/:id/reenviar-acesso`, `DELETE /api/escolas/:id` |
| **Usuários** | `GET /api/users`, `POST /api/users`, `PATCH /api/users/:id`, `PATCH /api/users/:id/avatar`, `DELETE /api/users/:id` |
| **Turmas** | `GET /api/classes`, `POST /api/classes`, `PATCH /api/classes/:id`, `DELETE /api/classes/:id` |
| **Alunos** | `GET /api/students`, `POST /api/students`, `GET /api/students/:id`, `PATCH /api/students/:id`, `DELETE /api/students/:id`, `PATCH /api/students/:id/biometry`, `GET /api/students/:id/attendance-history` |
| **Frequência e Alertas** | `GET /api/attendances`, `POST /api/attendances`, `GET /api/attendances/schedule-config`, `POST /api/attendances/schedule-config`, `POST /api/attendances/close-daily`, `GET /api/alerts` |
| **Ocorrências e Atestados** | `GET /api/incidents`, `POST /api/incidents`, `POST /api/incidents/certificate`, `PATCH /api/incidents/:id`, `DELETE /api/incidents/:id` |
| **Eventos** | `GET /api/events`, `POST /api/events`, `PATCH /api/events/:id`, `DELETE /api/events/:id` |
| **Suporte, Comunicados e Auditoria** | `GET /api/chamados`, `POST /api/chamados`, `PATCH /api/chamados/:id`, `GET /api/comunicados`, `POST /api/comunicados`, `PATCH /api/comunicados/:id`, `DELETE /api/comunicados/:id`, `GET /api/notificacoes-lidas`, `POST /api/notificacoes-lidas`, `GET /api/auditoria`, `POST /api/auditoria`, `GET /api/health` |

## Uploads de Arquivos

Todos os envios usam `multipart/form-data` com limite de **5 MB** e armazenamento no **Cloudinary**:

* **Avatar e biometria (`photo`):** formatos `JPG`, `JPEG`, `PNG` e `WEBP`, salvos na pasta `presensee_biometria`.
* **Atestados (`file`):** formatos `PDF`, `JPG`, `JPEG` e `PNG`, salvos na pasta `presensee_atestados`.

## Deploy e Boas Práticas

* **Hospedagem:** configure as variáveis de ambiente no provedor (ex.: Render) e garanta conectividade com o PostgreSQL (ex.: NeonDB) e HTTPS/TLS ativo.
* **Segurança:** utilize um `JWT_SECRET` forte em produção, restrinja origens de CORS conforme o ambiente, proteja credenciais e dados sensíveis/biométricos de estudantes e não exponha segredos em logs ou repositórios.

```

```
