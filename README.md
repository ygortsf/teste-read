# PresenSee Backend

API REST do sistema PresenSee para gestão escolar, frequência, evasão e comunicação institucional.

O backend foi construído com **Node.js, Express 5, TypeScript e Prisma**, usando PostgreSQL como banco de dados. Atualmente, ele também oferece suporte a multi-tenancy por escola, armazenamento de fotos e atestados no Cloudinary, envio de credenciais por e-mail, assistência por IA e diagnóstico da infraestrutura.

## Funcionalidades

- Autenticação com JWT e controle de primeiro acesso.
- Perfis `ADMIN`, `MANAGER`, `TEACHER` e `MONITOR`.
- Isolamento de dados por escola para usuários não administradores.
- Gestão de escolas, usuários, turmas e alunos.
- Registro de presença, falta, falta justificada e fechamento automático da chamada.
- Configuração individual ou geral de horário limite de entrada.
- Upload biométrico e histórico de frequência.
- Justificativas médicas com sincronização automática das faltas.
- Eventos escolares com abono de presença por escola ou turma.
- Dashboard com frequência geral, risco de evasão e evolução mensal.
- Chamados de suporte, comunicados, notificações lidas e auditoria.
- Assistente de IA com Groq e contexto dos dados da instituição.
- Endpoint administrativo de saúde da aplicação e seus serviços.

## Tecnologias

- Node.js
- TypeScript
- Express 5
- Prisma 5
- PostgreSQL
- JSON Web Token
- bcryptjs
- Cloudinary
- Multer
- Nodemailer e Resend
- Groq API

## Estrutura do projeto

```text
src/
├── server.ts                 # Inicialização do Express e conexão com o banco
├── routes/index.ts           # Registro público e protegido das rotas
├── controllers/              # Regras de negócio dos módulos
├── lib/prisma.ts             # Instância compartilhada do Prisma
└── middlewares/
    ├── authMiddleware.ts     # Validação do JWT
    └── upload.ts             # Upload do Cloudinary
prisma/
├── schema.prisma             # Modelos e relacionamento dos dados
├── migrations/               # Histórico de migrations
└── seed.ts                   # Criação do administrador inicial
```

## Pré-requisitos

- Node.js 20 ou superior recomendado.
- npm.
- Banco PostgreSQL.
- Conta Cloudinary para fotos biométricas e atestados.
- Conta Groq para o assistente de IA.
- Conta de e-mail via Resend ou SMTP para o envio de credenciais.

## Variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
DATABASE_URL="postgresql://usuario:senha@host:5432/presensee"
DIRECT_URL="postgresql://usuario:senha@host:5432/presensee"

JWT_SECRET="substitua-por-um-segredo-longo-e-aleatorio"
PORT=3333

CLOUDINARY_CLOUD_NAME="cloud-name"
CLOUDINARY_API_KEY="api-key"
CLOUDINARY_API_SECRET="api-secret"

GROQ_API_KEY="gsk_..."

FRONTEND_URL="https://seu-front-presensee.com.br"
RESEND_API_KEY="re_..."
RESEND_FROM="PresenSee <no-reply@seudominio.com.br>"

SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="contato@seudominio.com.br"
SMTP_PASS="senha-ou-senha-de-aplicativo"
```

### Obrigatoriedade das variáveis

| Variável | Obrigatória | Uso |
|---|---:|---|
| `DATABASE_URL` | Sim | Conexão principal do Prisma |
| `DIRECT_URL` | Sim | Conexão direta exigida pelo `schema.prisma` |
| `JWT_SECRET` | Sim em produção | Assina e valida os tokens |
| `PORT` | Não | Porta HTTP; padrão `3333` |
| `CLOUDINARY_CLOUD_NAME` | Para uploads | Configuração do Cloudinary |
| `CLOUDINARY_API_KEY` | Para uploads | Configuração do Cloudinary |
| `CLOUDINARY_API_SECRET` | Para uploads | Configuração do Cloudinary |
| `GROQ_API_KEY` | Para IA | Autenticação no serviço Groq |
| `FRONTEND_URL` | Não | URL usada nos links de boas-vindas por e-mail |
| `RESEND_API_KEY` | Não | Prioridade de envio de e-mails |
| `RESEND_FROM` | Não | Remetente usado pelo Resend |
| `SMTP_HOST` | Não | Host SMTP; padrão `smtp.gmail.com` |
| `SMTP_PORT` | Não | Porta SMTP; padrão `587` |
| `SMTP_USER` | Não | Usuário SMTP |
| `SMTP_PASS` | Não | Senha SMTP |

O e-mail tenta primeiro o Resend. Quando ele não está configurado ou falha, tenta o SMTP. Se nenhum provedor estiver disponível, a API informa a falha e, no cadastro da escola, pode devolver temporariamente a senha provisória como fallback.

## Instalação local

```bash
npm install
npx prisma generate
npx prisma migrate deploy
npm run dev
```

A API ficará disponível em:

```text
http://localhost:3333
```

Altere a porta com `PORT`.

### Criar o administrador inicial

O seed cria ou atualiza o usuário:

```text
E-mail: admin@presensee.com
Senha: 123456
```

Execute:

```bash
npx tsx prisma/seed.ts
```

Troque essa senha imediatamente em ambiente compartilhado ou produtivo.

O seed usa `upsert`; ele atualiza o hash da senha caso o administrador já exista.

## Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor com `tsx watch` |
| `npm run build` | Gera o Prisma Client e compila para `dist/` |
| `npm start` | Aplica `prisma db push` e inicia `dist/server.js` |
| `npm run postinstall` | Gera o Prisma Client após a instalação |

Para produção com migrations versionadas:

```bash
npm run build
npx prisma migrate deploy
npm start
```

Observação: o script `npm start` executa `prisma db push`; ele é útil em ambientes que sincronizam o schema automaticamente, mas não substitui o uso de migrations versionadas em bancos que exigem controle de alterações.

## Inicialização

Na inicialização, o servidor:

1. Carrega o `.env` com `dotenv`.
2. Habilita CORS.
3. Interpreta corpos JSON.
4. Expõe arquivos locais na rota `/uploads`.
5. Conecta ao banco.
6. Executa uma consulta `SELECT 1`.
7. Só inicia o listener HTTP após a conexão funcionar.

Falhas de conexão registram o erro no console e não iniciam o servidor.

## Autenticação

Rotas públicas:

- `GET /api/status`
- `POST /api/login`
- `POST /api/setup`
- `POST /api/change-initial-password`

Todas as outras rotas são protegidas pelo middleware JWT.

Envie o token no cabeçalho:

```http
Authorization: Bearer <token>
```

Exemplo de login:

```json
{
  "email": "admin@presensee.com",
  "password": "123456"
}
```

Resposta esperada:

```json
{
  "user": {
    "id": "uuid",
    "name": "Pedro Admin",
    "email": "admin@presensee.com",
    "role": "ADMIN",
    "telefone": null,
    "avatar": null,
    "escolaId": null
  },
  "token": "<jwt>"
}
```

O token expira em **1 dia** e contém `id`, `name`, `role` e `escolaId`.

### Primeiro acesso

Usuários criados pelo cadastro de uma escola recebem `primeiroAcesso = true`.

O login, nesse caso, não retorna token. A resposta é `403` com `requirePasswordChange: true` e o `userId`. Depois, a senha deve ser alterada por:

```http
POST /api/change-initial-password
```

```json
{
  "userId": "uuid",
  "newPassword": "nova-senha-segura"
}
```

A nova senha precisa ter pelo menos 6 caracteres.

## Perfis e permissões

| Papel | Descrição |
|---|---|
| `ADMIN` | Acesso global, gestão de escolas e recursos administrativos |
| `MANAGER` | Gestor vinculado a uma escola |
| `TEACHER` | Professor vinculado a uma escola |
| `MONITOR` | Monitor vinculado a uma escola |

Regras importantes:

- Usuários não administradores têm dados filtrados pelo `escolaId` do token.
- `MANAGER` não pode ser criado isoladamente pela rota de usuários; ele é criado junto com uma escola.
- Uma escola bloqueada impede o login de usuários não `ADMIN`.
- Usuários não `ADMIN` não podem gerenciar entidades de outra escola.
- Algumas rotas possuem validações adicionais específicas de `role`.

## Isolamento multi-tenant

Matrícula e e-mail de alunos são únicos apenas dentro da mesma escola.

Os principais registros possuem `escolaId`, inclusive usuários, turmas, alunos, ocorrências, eventos e chamados. Recursos administrativos globais, como comunicados e logs de auditoria, podem ter comportamento próprio.

O perfil `ADMIN` visualiza dados globais. Demais perfis recebem apenas dados associados à escola presente no token JWT.

## Módulos e rotas

A URL base local é `http://localhost:3333`. A URL de produção pode ser configurada pelo provedor de hospedagem.

### Status e autenticação

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `GET` | `/api/status` | Não | Verificação básica de disponibilidade |
| `POST` | `/api/login` | Não | Login e emissão do JWT |
| `POST` | `/api/setup` | Não | Criação inicial de usuário |
| `POST` | `/api/change-initial-password` | Não | Troca da senha provisória |

### Dashboard e IA

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `GET` | `/api/dashboard?meses=6` | Sim | Indicadores gerais e evolução |
| `POST` | `/api/chat` | Sim | Assistente com dados da instituição |

`meses` aceita `3`, `6` ou `12`; outro valor usa `6`.

O corpo do chat usa:

```json
{
  "mensagem": "Qual turma tem maior risco?",
  "historico": []
}
```

O administrador recebe contexto global. Os demais usuários recebem dados filtrados pela sua escola.

### Escolas

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `POST` | `/api/escolas` | Sim | Cadastrar escola e gestor |
| `GET` | `/api/escolas` | Sim | Listar escolas |
| `PATCH` | `/api/escolas/:id/status` | Sim | Alterar situação da escola |
| `POST` | `/api/escolas/:id/reenviar-acesso` | Sim | Gerar nova senha e reenviar acesso |
| `DELETE` | `/api/escolas/:id` | Sim | Excluir escola e dados relacionados |

Somente `ADMIN` pode gerenciar escolas.

Ao cadastrar uma escola, informe pelo menos:

```json
{
  "nome": "Escola Municipal Teste",
  "municipio": "Recife",
  "rede": "Municipal",
  "status": "Ativa",
  "gestorNome": "Ana Silva",
  "gestorEmail": "ana@escola.com",
  "telefone": "81999999999",
  "uf": "PE"
}
```

A operação cria a escola e um usuário `MANAGER` com senha provisória.

### Usuários

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `POST` | `/api/users` | Sim | Criar usuário |
| `GET` | `/api/users` | Sim | Listar usuários |
| `PATCH` | `/api/users/:id` | Sim | Atualizar perfil |
| `PATCH` | `/api/users/:id/avatar` | Sim | Upload de avatar |
| `DELETE` | `/api/users/:id` | Sim | Excluir usuário |

Avatar: campo multipart `photo`, máximo de 5 MB. Os formatos aceitos são JPG, JPEG, PNG e WEBP.

### Chamados

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `GET` | `/api/chamados` | Sim | Listar chamados |
| `POST` | `/api/chamados` | Sim | Abrir chamado |
| `PATCH` | `/api/chamados/:id` | Sim | Atualizar status, prioridade, responsável ou mensagens |

Cada chamado mantém `mensagens` e `historico` em JSON.

### Comunicados

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `GET` | `/api/comunicados` | Sim | Listar comunicados visíveis |
| `POST` | `/api/comunicados` | Sim | Criar comunicado |
| `PATCH` | `/api/comunicados/:id` | Sim | Atualizar comunicado |
| `DELETE` | `/api/comunicados/:id` | Sim | Excluir comunicado |

Somente `ADMIN` cria, edita ou exclui comunicados. Usuários comuns recebem apenas comunicados publicados e direcionados à sua escola ou a todas as escolas.

### Notificações e auditoria

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `GET` | `/api/notificacoes-lidas` | Sim | Retornar chaves já lidas pelo usuário |
| `POST` | `/api/notificacoes-lidas` | Sim | Marcar uma ou várias notificações |
| `GET` | `/api/health` | Sim | Diagnóstico da infraestrutura |
| `GET` | `/api/auditoria` | Sim | Últimos 500 registros de auditoria |
| `POST` | `/api/auditoria` | Sim | Registrar evento de auditoria |

Para marcar notificações:

```json
{
  "chaves": ["comunicado-uuid", "chamado-uuid"]
}
```



Somente `ADMIN` pode listar ou criar registros de auditoria pela lógica atual.

### Turmas

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `POST` | `/api/classes` | Sim | Criar turma |
| `GET` | `/api/classes` | Sim | Listar turmas |
| `PATCH` | `/api/classes/:id` | Sim | Atualizar turma |
| `DELETE` | `/api/classes/:id` | Sim | Excluir turma vazia |

Exemplo:

```json
{
  "name": "1º Ano A",
  "year": 2026,
  "course": "Ensino Médio",
  "shift": "Manhã"
}
```

Uma turma não pode ser criada com nome, ano e turno duplicados na mesma escola. Também não pode ser excluída enquanto houver alunos vinculados.

### Alunos

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `POST` | `/api/students` | Sim | Cadastrar aluno e ficha complementar |
| `GET` | `/api/students` | Sim | Listar alunos com frequência e risco |
| `GET` | `/api/students/:id` | Sim | Perfil completo |
| `PATCH` | `/api/students/:id` | Sim | Atualizar dados do aluno |
| `DELETE` | `/api/students/:id` | Sim | Excluir aluno e registros associados |
| `PATCH` | `/api/students/:id/biometry` | Sim | Enviar foto biométrica |
| `GET` | `/api/students/:id/attendance-history` | Sim | Consultar histórico |

Exemplo de cadastro:

```json
{
  "registration": "2026001",
  "name": "João da Silva",
  "email": "joao@escola.com",
  "birthDate": "2010-05-15",
  "classId": "uuid-da-turma",
  "gender": "Masculino",
  "cpf": "00000000000",
  "guardianName": "Maria da Silva",
  "guardianPhone": "81999999999",
  "guardianRelationship": "Responsável",
  "phone": "81988888888",
  "notes": "",
  "cep": "50000000",
  "rua": "Rua Teste",
  "numero": "100",
  "bairro": "Centro",
  "cidade": "Recife",
  "estado": "PE"
}
```

Quando `email` não é informado, o backend cria um e-mail técnico no formato `<matricula>@aluno.presensee.com`.

A listagem inclui `frequency` e `risk` calculados sem retirar os registros de dados do aluno:

- `Alto`: frequência menor que 75% ou pelo menos 2 alertas pendentes.
- `Médio`: frequência menor que 90% ou 1 alerta pendente.
- `Baixo`: demais casos.

Sem chamadas anteriores, a frequência do aluno é inicialmente `100`.

Histórico mensal:

```http
GET /api/students/:id/attendance-history?month=9&year=2026
```

O filtro mensal só é aplicado quando `month` e `year` são enviados.

### Frequência e alertas

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `GET` | `/api/attendances` | Sim | Listar chamadas |
| `POST` | `/api/attendances` | Sim | Registrar presença/falta |
| `GET` | `/api/attendances/schedule-config` | Sim | Consultar horário limite |
| `POST` | `/api/attendances/schedule-config` | Sim | Salvar horário limite |
| `POST` | `/api/attendances/close-daily` | Sim | Fechar chamada do dia |
| `GET` | `/api/alerts` | Sim | Listar alertas de evasão |

Filtros disponíveis em `GET /api/attendances`:

- `classId`
- `date` no formato `YYYY-MM-DD`
- `studentId`
- `TODAS` em `classId` ignora o filtro de turma

Exemplo de check-in:

```json
{
  "studentId": "uuid-do-aluno",
  "classId": "uuid-da-turma"
}
```

O status padrão é `PRESENT`. O cliente pode enviar `PRESENT`, `ABSENT` ou `EXCUSED`.

O registro considera:

- Data atual no fuso `America/Recife`.
- Uma única chamada por aluno por dia.
- Horário limite específico da turma ou configuração geral da escola.
- Eventos escolares que abonam faltas.
- Transformação em `ABSENT` quando o check-in ocorre após o limite.
- Presença em `PRESENT` ou falta abonada em `EXCUSED`.

Configuração de horário:

```json
{
  "classId": "TODAS",
  "horaInicio": "07:00",
  "horaLimite": "07:30",
  "marcarFaltaAposLimite": true
}
```

### Ocorrências e atestados

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `GET` | `/api/incidents` | Sim | Listar ocorrências |
| `POST` | `/api/incidents` | Sim | Criar ocorrência |
| `POST` | `/api/incidents/certificate` | Sim | Enviar atestado |
| `PATCH` | `/api/incidents/:id` | Sim | Atualizar ocorrência |
| `DELETE` | `/api/incidents/:id` | Sim | Excluir ocorrência |

Exemplo:

```json
{
  "type": "Atraso",
  "description": "Chegou após o início da aula",
  "studentId": "uuid-do-aluno"
}
```

No upload de atestado, use `multipart/form-data`:

- `file`: PDF, JPG, JPEG ou PNG.
- `studentId`
- `inicio`: `YYYY-MM-DD`
- `fim`: `YYYY-MM-DD`
- `observacao`: opcional

O atestado cria uma ocorrência e altera faltas dos dias úteis do período para `EXCUSED`. Presenças já registradas como `PRESENT` não são revertidas.

### Eventos

| Método | Rota | Protegida | Finalidade |
|---|---|---|---|
| `GET` | `/api/events` | Sim | Listar eventos |
| `POST` | `/api/events` | Sim | Criar evento |
| `PATCH` | `/api/events/:id` | Sim | Atualizar evento |
| `DELETE` | `/api/events/:id` | Sim | Excluir evento |

Exemplo:

```json
{
  "title": "Reunião de responsáveis",
  "dates": ["2026-09-15", "2026-09-16"],
  "type": "Reunião",
  "allowance": "especificos",
  "audience": "1º Ano A",
  "description": "Reunião no auditório",
  "color": "#4f46e5"
}
```

Os valores de `allowance` podem indicar se o evento não abona faltas ou se o abono vale para toda a escola ou públicos específicos. Ao alterar ou excluir eventos abonadores, o backend também ajusta os registros relacionados.

## Upload de arquivos

Todos os uploads usam Cloudinary.

| Finalidade | Campo | Pasta | Limite | Formatos |
|---|---|---|---:|---|
| Foto de aluno | `photo` | `presensee_biometria` | 5 MB | JPG, JPEG, PNG, WEBP |
| Avatar | `photo` | `presensee_biometria` | 5 MB | JPG, JPEG, PNG, WEBP |
| Atestado | `file` | `presensee_atestados` | 5 MB | PDF, JPG, JPEG, PNG |

Exemplo de envio:

```bash
curl -X PATCH \
  -H "Authorization: Bearer <token>" \
  -F "photo=@foto.jpg" \
  http://localhost:3333/api/students/<id>/biometry
```

Os URLs armazenados ficam nos campos `biometricDataUrl`, `avatar` ou na descrição da ocorrência do atestado.

## Saúde da API

`GET /api/health` verifica o banco, armazenamento Cloudinary, dados biométricos, cálculo de risco, autenticação, chamadas recentes e relatórios.

A resposta inclui status, latência e detalhes de cada serviço em uma estrutura usada pelo painel administrativo. Esta rota requer autenticação, mas ainda não deve ser considerada pública em produção.

## Modelos principais

- `User`
- `Escola`
- `Class`
- `Student`
- `Attendance`
- `Alert`
- `Grade`
- `Incident`
- `Event`
- `Chamado`
- `Comunicado`
- `Auditoria`
- `NotificacaoLida`

### Status de frequência

| Status | Significado |
|---|---|
| `PRESENT` | Presente |
| `ABSENT` | Ausente |
| `EXCUSED` | Falta justificada |

### Status de alerta

| Status | Significado |
|---|---|
| `PENDING` | Pendente |
| `RESOLVED` | Resolvido |

### Enum de papéis

```text
ADMIN
MANAGER
TEACHER
MONITOR
```

## Banco de dados

O datasource usa PostgreSQL e exige `DATABASE_URL` e `DIRECT_URL`.

Para criar o cliente do Prisma:

```bash
npx prisma generate
```

Para aplicar todas as migrations existentes:

```bash
npx prisma migrate deploy
```

Para visualizar o banco:

```bash
npx prisma studio
```

O diretório `prisma/migrations` contém o histórico necessário para ambientes existentes. Os nomes dos dados são mapados para tabelas em português, como `usuarios`, `turmas`, `alunos`, `chamadas`, `escolas` e `ocorrencias`.

## Deploy

Um ambiente de produção típico recebe:

```text
Build: npm run build
Start: npx prisma migrate deploy && npm start
```

Como `npm start` também executa `prisma db push`, use `npx prisma migrate deploy && node dist/server.js` quando quiser controlar exatamente as migrations sem o `db push` adicional.

Defina todas as variáveis sensíveis no painel do provedor e configure o banco para aceitar conexões do serviço. A API tenta iniciar apenas após validar o PostgreSQL.

Exemplo alternativo de start sem o script do projeto:

```bash
npx prisma migrate deploy
npm run build
node dist/server.js
```

## Respostas de erro comuns

| Código | Significado |
|---:|---|
| `400` | Dados inválidos ou conflito de regra de negócio |
| `401` | Token ausente, malformado, inválido ou expirado |
| `403` | Usuário sem permissão ou instituição bloqueada |
| `404` | Recurso não encontrado |
| `409` | Conflito ou duplicidade de turma |
| `500` | Erro interno ou falha no banco/serviço externo |

O formato padrão é:

```json
{
  "error": "Mensagem do erro"
}
```

## Segurança e operação

Antes de publicar, revise os seguintes pontos:

- Configure um `JWT_SECRET` forte e não reutilize o fallback do código.
- Desabilite ou proteja a rota pública `/api/setup` após a configuração inicial.
- Use HTTPS no backend e no frontend.
- Configure CORS com as origens permitidas, em vez de aceitar todas em produção.
- Não exponha a senha provisória em logs ou respostas além das necessidades de recuperação.
- Revise o upload Cloudinary e os limites por conta e ambiente.
- Use credenciais separadas para desenvolvimento, homologação e produção.
- Não envie tokens do README, `api.http` ou logs para commits.

## Solução de problemas

### Servidor não inicia

- Confirme `DATABASE_URL` e `DIRECT_URL`.
- Confirme que o PostgreSQL aceita conexões externas.
- Execute `npx prisma generate`.
- Verifique migrations pendentes com `npx prisma migrate deploy`.

### Token inválido

- Confirme que o mesmo `JWT_SECRET` está configurado em todas as instâncias.
- Gere o token novamente pelo login.
- Tokens antigos expiram em 1 dia.

### Upload falha

- Confirme as três variáveis do Cloudinary.
- Confirme que o campo multipart é `photo` ou `file`, conforme a rota.
- Verifique o limite de 5 MB e o formato do arquivo.

### E-mail não enviado

- Teste primeiro `RESEND_API_KEY` e `RESEND_FROM`.
- Caso use SMTP, confirme `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER` e `SMTP_PASS`.
- Para Gmail, normalmente é necessária uma senha de aplicativo.

### Assistente de IA indisponível

- Configure `GROQ_API_KEY`.
- Confirme que o corpo contém `mensagem`.
- Verifique se o provedor Groq está acessível e se há modelos disponíveis.
