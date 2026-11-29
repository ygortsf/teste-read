# PresenSee — backend

API do PresenSee para gestão de escolas, turmas, estudantes, frequência, ocorrências, eventos e suporte. O código implementa uma API REST em Express, persistência PostgreSQL por Prisma, autenticação JWT e isolamento de dados associado à escola do usuário.

## Arquitetura e tecnologias

- **Runtime e servidor HTTP:** Node.js, TypeScript e Express 5.
- **Dados:** PostgreSQL acessado pelo Prisma Client 5.
- **Autenticação:** JWT (`jsonwebtoken`) e senhas com hash `bcryptjs`.
- **Arquivos:** Multer com armazenamento Cloudinary.
- **E-mail de primeiro acesso:** Resend, com fallback para SMTP/Nodemailer.
- **Assistente:** endpoint de chat que envia contexto consultado no banco à API Groq.
- **Configuração:** `dotenv`; o servidor carrega `.env` por `dotenv/config`.

`src/server.ts` configura CORS, parser JSON e arquivos estáticos em `/uploads`, registra as rotas e só abre a porta após conectar ao banco e executar `SELECT 1`. As rotas públicas vêm antes do middleware JWT; as demais passam pelo middleware global de autenticação.

## Estrutura do repositório

```text
src/
  server.ts
  routes/index.ts
  controllers/       # lógica dos recursos da API
  middlewares/       # autenticação JWT e upload
  lib/prisma.ts      # instância do PrismaClient
prisma/
  schema.prisma
  seed.ts
  migrations/        # scripts SQL versionados
api.http             # exemplos de requisições
```

## Pré-requisitos e instalação

É necessário ter Node.js/npm e um PostgreSQL acessível. O `package.json` não declara uma versão mínima/máxima do Node. O Prisma usa `DATABASE_URL` e `DIRECT_URL` no datasource; configure as duas URLs para o banco PostgreSQL utilizado.

```sh
npm install
```

O `postinstall` executa `prisma generate`. Para iniciar em desenvolvimento:

```sh
npm run dev
```

O servidor usa a porta `3333` por padrão. Pode-se definir `PORT` no ambiente.

## Variáveis de ambiente

| Variável | Obrigatoriedade observável no código | Uso |
|---|---|---|
| `DATABASE_URL` | Necessária para conexão do Prisma e inicialização do servidor. | URL PostgreSQL do datasource. |
| `DIRECT_URL` | Declarada no datasource Prisma; deve apontar para uma conexão PostgreSQL utilizável pelo Prisma. | Conexão direta do datasource. |
| `PORT` | Opcional. | Porta HTTP; padrão `3333`. |
| `JWT_SECRET` | Não validada na inicialização, mas necessária para que o login assine JWT corretamente. | Segredo de assinatura/verificação. O middleware possui fallback literal no código, enquanto o login usa diretamente a variável. Configure um segredo forte e consistente. |
| `CLOUDINARY_CLOUD_NAME` | Opcional para iniciar; necessária junto com as duas seguintes para upload funcionar. | Conta Cloudinary. |
| `CLOUDINARY_API_KEY` | Opcional para iniciar; necessária para operações Cloudinary. | Chave da API Cloudinary. |
| `CLOUDINARY_API_SECRET` | Opcional para iniciar; necessária para operações Cloudinary. | Segredo da API Cloudinary. |
| `GROQ_API_KEY` | Opcional para iniciar; necessária somente para `/api/chat`. | Chave da API Groq. |
| `RESEND_API_KEY` | Opcional. | Envio de e-mail via Resend; se ausente ou falhar, tenta SMTP. |
| `RESEND_FROM` | Opcional; padrão `PresenSee <onboarding@resend.dev>`. | Remetente no Resend. |
| `SMTP_USER` | Opcional para o servidor; para habilitar o fallback SMTP são necessários `SMTP_USER` e `SMTP_PASS`. | Usuário e remetente SMTP. |
| `SMTP_PASS` | Opcional para o servidor; necessário junto com `SMTP_USER` para SMTP. | Senha SMTP. |
| `SMTP_HOST` | Opcional; padrão `smtp.gmail.com`. | Host SMTP. |
| `SMTP_PORT` | Opcional; padrão `587`; `secure` é ativado quando a porta vale `465`. | Porta SMTP. |
| `FRONTEND_URL` | Opcional; padrão `https://presensee.com.br`. | URL usada para montar o link `/login` no e-mail de boas-vindas. |

O cadastro de escola continua sendo criado se o e-mail não puder ser enviado; nessa situação, a resposta inclui a senha provisória de fallback. O código também registra a senha provisória no log do servidor.

## Scripts disponíveis

| Script | Comportamento |
|---|---|
| `npm run dev` | Executa `tsx watch src/server.ts`. |
| `npm run build` | Executa `npx prisma generate && tsc`. |
| `npm start` | Executa `npx prisma db push && node dist/server.js`. |
| `npm run postinstall` | Executa `npx prisma generate` após instalação. |
| `npm test` | Não executa testes: imprime “Error: no test specified” e termina com erro. |

O `tsconfig.json` habilita modo estrito e `module: nodenext`, mas deixa `rootDir` e `outDir` comentados. Já `npm start` espera encontrar `dist/server.js`; confirme a saída da compilação no ambiente de deploy, pois o script de build não configura explicitamente esse diretório. `prisma/seed.ts` não está ligado a um script npm.

## Banco de dados, schema e migrations

O datasource Prisma é PostgreSQL e o cliente é gerado pelo provider `prisma-client-js`. Os modelos principais são:

- **Escola (`escolas`)**: tenant, dados institucionais e status.
- **User (`usuarios`)**: usuário, papel, escola, telefone, avatar e indicador `primeiroAcesso`.
- **Class (`turmas`)** e **Student (`alunos`)**: turmas e estudantes; matrícula e e-mail têm unicidade composta por escola no schema atual.
- **Attendance (`chamadas`)**, **Alert (`alertas`)** e **Grade (`notas`)**: frequência, alertas e notas.
- **Incident (`ocorrencias`)**: ocorrências e também registros internos de ficha cadastral/configuração de horário.
- **Event (`eventos`)**: calendário, público e indicação de abono de falta.
- **Chamado (`chamados`)**, **Comunicado (`comunicados`)**, **Auditoria (`auditoria`)** e **NotificacaoLida (`notificacoes_lidas`)**: suporte, comunicados, auditoria e leitura de notificações.

Enums definidos no schema: `Role` (`ADMIN`, `MANAGER`, `TEACHER`, `MONITOR`), `AttendanceStatus` (`PRESENT`, `ABSENT`, `EXCUSED`) e `AlertStatus` (`PENDING`, `RESOLVED`). O campo `escolaId` relaciona dados escolares ao tenant; algumas entidades e relações permitem valor nulo.

Há dois arquivos SQL em `prisma/migrations/`:

- `20260920174118_atualiza_tabelas_pt_e_evasao/migration.sql`: cria tabelas/enums iniciais, chaves e relações de frequência, alertas, notas e ocorrências.
- `20261112041212_isolamento_multi_tenant_final/migration.sql`: adiciona relações/colunas de escola, índices compostos de aluno e tabelas de escola, eventos, chamados, comunicados e auditoria.

O comando de inicialização de produção usa `prisma db push`, não `prisma migrate deploy`. O schema atual e os SQL versionados não são automaticamente aplicados como histórico de migrations por esse script. O schema inclui modelos adicionais, portanto verifique o alinhamento do banco antes de publicar alterações.

### Seed

`prisma/seed.ts` faz upsert do usuário `admin@presensee.com`, aplica a senha `123456` (hash bcryptjs com custo 10) e o papel `ADMIN`; na criação define `primeiroAcesso: false`. A senha é atualizada também quando o seed é executado novamente. O seed não tem script npm dedicado e não é executado automaticamente pelos scripts listados.

## Autenticação, primeiro acesso e papéis

- `POST /api/login` recebe e-mail/senha, normaliza o e-mail e retorna JWT com validade de **1 dia**. O payload contém `id`, `name`, `role` e `escolaId`; a resposta inclui dados do usuário sem a senha.
- Para usuários com `primeiroAcesso: true`, login responde `403` com `requirePasswordChange`, `userId` e mensagem, sem emitir token. `POST /api/change-initial-password` altera a senha (mínimo de seis caracteres) e desativa esse indicador.
- `POST /api/setup` é público. Cria usuário sem escola, usa `ADMIN` quando `role` não é enviado e marca `primeiroAcesso: false`; o código não exige papel ADMIN para chamar essa rota.
- Ao cadastrar escola, o sistema cria um usuário `MANAGER` ligado à escola com senha provisória e `primeiroAcesso: true`. Se o e-mail falhar, a senha provisória é devolvida no campo `senhaProvisoriaFallback`. `POST /api/escolas/:id/reenviar-acesso` gera outra senha provisória e reativa o primeiro acesso.
- O middleware exige `Authorization: Bearer <token>` nas rotas protegidas e rejeita tokens inválidos/expirados. As rotas protegidas não impõem uma matriz uniforme por papel: há verificações específicas dentro dos controllers.

Papéis previstos no enum:

| Papel | Descrição indicada no schema | Regras observáveis |
|---|---|---|
| `ADMIN` | Administrador | Pode visualizar dados globais em vários controllers; operações de escola, comunicados e leitura da auditoria têm verificações explícitas de administrador. |
| `MANAGER` | Coordenadores/Secretaria | Usuário gerado ao cadastrar escola; controllers escolares geralmente limitam resultados à escola vinculada. |
| `TEACHER` | Professores | Papel definido no schema como padrão de usuário. |
| `MONITOR` | Monitores de risco de evasão | Papel previsto no schema. |

As permissões não são uniformes para `MANAGER`, `TEACHER` e `MONITOR`: o middleware só verifica JWT; cada controller define se exige papel específico, escola vinculada ou apenas autenticação. Por exemplo, `/api/health` exige token, mas não confere se o papel é `ADMIN`.

## Multi-tenancy

`Escola` é a entidade tenant. O token carrega `escolaId`; em diversos listados e operações, usuários não-admin são filtrados ou validados contra essa escola, enquanto `ADMIN` pode ter visão global. Alunos têm índices únicos por `[escolaId, registration]` e `[escolaId, email]`. O login bloqueia usuário não-admin se o status da escola for exatamente `Bloqueada`.

O isolamento é feito nas consultas e validações dos controllers e não por políticas de banco declaradas no schema. A implementação não aplica o mesmo filtro em todos os endpoints/ações; consulte as regras de cada controller antes de conceder papéis ou expor dados entre escolas.

## API

Prefixo: `/api`. Corpos e respostas são JSON, exceto os dois uploads multipart indicados abaixo. As três primeiras rotas são públicas; todas as demais exigem JWT Bearer.

### Rotas públicas

| Método e caminho | Finalidade |
|---|---|
| `GET /api/status` | Retorna mensagem indicando que o backend está ativo. |
| `POST /api/login` | Autentica por e-mail/senha e emite token, ou solicita troca de senha inicial. |
| `POST /api/setup` | Cria o primeiro/novo usuário sem autenticação. |
| `POST /api/change-initial-password` | Altera senha de usuário em primeiro acesso usando `userId` e `newPassword`. |

### Rotas protegidas

| Método e caminho | Finalidade |
|---|---|
| `POST /api/chat` | Consulta o assistente Groq com dados do banco e pergunta enviada. |
| `GET /api/dashboard` | Resumo de alunos, risco e frequência; aceita `meses` (3, 6 ou 12; padrão 6). |
| `POST /api/escolas` | Cadastra escola e gestor inicial (somente ADMIN). |
| `GET /api/escolas` | Lista escolas (somente ADMIN). |
| `PATCH /api/escolas/:id/status` | Atualiza status da escola (somente ADMIN). |
| `POST /api/escolas/:id/reenviar-acesso` | Gera novas credenciais provisórias do gestor (somente ADMIN). |
| `DELETE /api/escolas/:id` | Exclui escola e dados vinculados pelo controller (somente ADMIN). |
| `POST /api/users` | Cria usuário, sujeito às validações de papel/escola do controller. |
| `GET /api/users` | Lista usuários; não-admin recebe usuários da própria escola vinculada. |
| `PATCH /api/users/:id` | Atualiza nome, e-mail e telefone, com validação de acesso ao usuário. |
| `PATCH /api/users/:id/avatar` | Atualiza avatar por upload do campo `photo`. |
| `DELETE /api/users/:id` | Exclui usuário, exceto gestor vinculado que só pode ser removido ao excluir a escola. |
| `GET /api/chamados` | Lista chamados; usuário não-admin vê os da sua escola. |
| `POST /api/chamados` | Abre chamado de suporte. |
| `PATCH /api/chamados/:id` | Atualiza status, prioridade, responsável, avaliação e/ou registra mensagem. |
| `GET /api/comunicados` | Lista comunicados; ADMIN vê todos e outros papéis veem publicados direcionados à escola. |
| `POST /api/comunicados` | Cria comunicado (somente ADMIN). |
| `PATCH /api/comunicados/:id` | Atualiza/publica comunicado (somente ADMIN). |
| `DELETE /api/comunicados/:id` | Exclui comunicado (somente ADMIN). |
| `GET /api/notificacoes-lidas` | Lista chaves de notificações lidas pelo usuário autenticado. |
| `POST /api/notificacoes-lidas` | Marca uma chave (`chave`) ou várias (`chaves`) como lidas. |
| `GET /api/health` | Diagnóstico de banco, infraestrutura, Cloudinary e contagens do sistema. Exige JWT; o controller não restringe a ADMIN. |
| `GET /api/auditoria` | Lista até 500 registros de auditoria (somente ADMIN). |
| `POST /api/auditoria` | Registra log de auditoria enviado no corpo; não há verificação ADMIN específica no controller. |
| `POST /api/classes` | Cria turma; aceita `name`, `year`, `course`, `shift` e, para ADMIN, `escolaId`. |
| `GET /api/classes` | Lista turmas e calcula frequência/contagens de risco. |
| `PATCH /api/classes/:id` | Atualiza dados da turma após validar escola. |
| `DELETE /api/classes/:id` | Exclui turma sem alunos matriculados. |
| `POST /api/students` | Cadastra aluno na turma (`classId`, `turmaId` ou `turma`) e pode salvar ficha complementar como ocorrência interna. |
| `GET /api/students` | Lista alunos com turma, frequência e risco calculados. |
| `GET /api/students/:id` | Retorna perfil, turma, frequência, alertas, notas e ficha complementar. |
| `PATCH /api/students/:id` | Atualiza dados do aluno e campos complementares da ficha. |
| `DELETE /api/students/:id` | Exclui aluno e registros relacionados removidos pelo controller. |
| `PATCH /api/students/:id/biometry` | Envia imagem biométrica no campo `photo`. |
| `GET /api/students/:id/attendance-history` | Lista histórico de frequência; aceita `month` e `year` para filtrar mês. |
| `GET /api/attendances` | Lista frequências; aceita `classId`, `date` e `studentId` como query. |
| `POST /api/attendances` | Registra presença/ausência/justificativa respeitando configuração horária e eventos abonados. |
| `GET /api/attendances/schedule-config` | Consulta configuração de horário; aceita `classId` (padrão `TODAS`). |
| `POST /api/attendances/schedule-config` | Salva configuração de horário por turma ou `TODAS`. |
| `POST /api/attendances/close-daily` | Encerra chamada e cria ausências ou justificativas para alunos sem registro. |
| `GET /api/alerts` | Lista alertas de risco, filtrados pela escola para usuário não-admin. |
| `GET /api/incidents` | Lista ocorrências; aceita `studentId` e omite tipos internos de ficha/configuração. |
| `POST /api/incidents` | Registra ocorrência, nota ou pendência. |
| `POST /api/incidents/certificate` | Envia atestado e registra justificativas para dias úteis do período. |
| `PATCH /api/incidents/:id` | Atualiza descrição/prioridade e estado resolvido ou pendente. |
| `DELETE /api/incidents/:id` | Exclui ocorrência. |
| `GET /api/events` | Lista eventos da escola/global e inclui datas e indicação de abono calculadas. |
| `POST /api/events` | Cria evento; eventos abonados sincronizam justificativas de frequência. |
| `PATCH /api/events/:id` | Atualiza evento e recalcula abonos associados. |
| `DELETE /api/events/:id` | Exclui evento e remove abonos relacionados conforme a lógica do controller. |

### Uploads

Uploads usam `multipart/form-data` e os nomes de campo abaixo:

- Avatar e biometria: `photo`; formatos permitidos `jpg`, `jpeg`, `png`, `webp`; limite de **5 MiB**; Cloudinary salva em `presensee_biometria`.
- Atestado: `file`; formatos permitidos `pdf`, `jpg`, `jpeg`, `png`; limite de **5 MiB**; Cloudinary salva em `presensee_atestados` com `resource_type: auto`.

O endpoint de upload grava o caminho retornado pelo Cloudinary. O servidor também expõe estaticamente a pasta local `uploads/` em `/uploads`.

## Execução e deploy

Desenvolvimento:

```sh
npm run dev
```

Build e início conforme scripts do projeto:

```sh
npm run build
npm start
```

`npm start` sincroniza o schema usando `prisma db push` antes de iniciar o servidor. Configure as variáveis e o banco no ambiente de execução; não há configuração de deploy ou provedor declarada nos scripts do `package.json`. O processo encerra sem iniciar o HTTP se a conexão ou query inicial do banco falhar.

## Observações operacionais e de segurança

- `cors()` é configurado sem lista de origens; o comportamento padrão do middleware não restringe origens.
- O segredo JWT de fallback está escrito no middleware. O login, porém, tenta assinar usando `process.env.JWT_SECRET` diretamente; configure `JWT_SECRET` para que emissão e validação utilizem o mesmo segredo.
- `/api/setup` é público e aceita o papel enviado no corpo (ou `ADMIN` por padrão). O código não limita essa rota a instalação inicial.
- A troca de senha inicial é pública e recebe apenas `userId` e `newPassword`; a validação de senha no controller exige seis caracteres.
- O seed contém credencial padrão e regrava a senha a cada execução; não o execute inadvertidamente em produção.
- O cadastro/reenviar acesso registra a senha provisória no log e pode devolvê-la na resposta quando o e-mail falha. Proteja logs e respostas desses fluxos.
- Para uploads, credenciais Cloudinary são necessárias na prática. A rota de saúde testa Cloudinary apenas quando as três variáveis estão presentes; sem elas informa serviço indisponível.
- A rota de chat envia contexto de dados do sistema à Groq; os dados coletados variam conforme o papel e a escola vinculada.
- O código usa dados biométricos (URL da foto) e dados pessoais de estudantes; controle credenciais, acesso ao banco, logs e links de arquivos de acordo com o ambiente.
- `api.http` contém exemplos com uma URL de produção e token Bearer embutido, além de exemplos legados. Não reutilize credenciais/tokens de exemplo; confirme caminhos e payloads com `src/routes/index.ts` e controllers. Por exemplo, o setup implementado é `/api/setup`, não `/api/admin/setup`.

# PresenSee — backend

API do PresenSee para gestão de escolas, turmas, estudantes, frequência, ocorrências, eventos e suporte. O código implementa uma API REST em Express, persistência PostgreSQL por Prisma, autenticação JWT e isolamento de dados associado à escola do usuário.

## Arquitetura e tecnologias

- **Runtime e servidor HTTP:** Node.js, TypeScript e Express 5.
- **Dados:** PostgreSQL acessado pelo Prisma Client 5.
- **Autenticação:** JWT (`jsonwebtoken`) e senhas com hash `bcryptjs`.
- **Arquivos:** Multer com armazenamento Cloudinary.
- **E-mail de primeiro acesso:** Resend, com fallback para SMTP/Nodemailer.
- **Assistente:** endpoint de chat que envia contexto consultado no banco à API Groq.
- **Configuração:** `dotenv`; o servidor carrega `.env` por `dotenv/config`.

`src/server.ts` configura CORS, parser JSON e arquivos estáticos em `/uploads`, registra as rotas e só abre a porta após conectar ao banco e executar `SELECT 1`. As rotas públicas vêm antes do middleware JWT; as demais passam pelo middleware global de autenticação.

## Estrutura do repositório

```text
src/
  server.ts
  routes/index.ts
  controllers/       # lógica dos recursos da API
  middlewares/       # autenticação JWT e upload
  lib/prisma.ts      # instância do PrismaClient
prisma/
  schema.prisma
  seed.ts
  migrations/        # scripts SQL versionados
api.http             # exemplos de requisições
```

## Pré-requisitos e instalação

É necessário ter Node.js/npm e um PostgreSQL acessível. O `package.json` não declara uma versão mínima/máxima do Node. O Prisma usa `DATABASE_URL` e `DIRECT_URL` no datasource; configure as duas URLs para o banco PostgreSQL utilizado.

```sh
npm install
```

O `postinstall` executa `prisma generate`. Para iniciar em desenvolvimento:

```sh
npm run dev
```

O servidor usa a porta `3333` por padrão. Pode-se definir `PORT` no ambiente.

## Variáveis de ambiente

| Variável | Obrigatoriedade observável no código | Uso |
|---|---|---|
| `DATABASE_URL` | Necessária para conexão do Prisma e inicialização do servidor. | URL PostgreSQL do datasource. |
| `DIRECT_URL` | Declarada no datasource Prisma; deve apontar para uma conexão PostgreSQL utilizável pelo Prisma. | Conexão direta do datasource. |
| `PORT` | Opcional. | Porta HTTP; padrão `3333`. |
| `JWT_SECRET` | Não validada na inicialização, mas necessária para que o login assine JWT corretamente. | Segredo de assinatura/verificação. O middleware possui fallback literal no código, enquanto o login usa diretamente a variável. Configure um segredo forte e consistente. |
| `CLOUDINARY_CLOUD_NAME` | Opcional para iniciar; necessária junto com as duas seguintes para upload funcionar. | Conta Cloudinary. |
| `CLOUDINARY_API_KEY` | Opcional para iniciar; necessária para operações Cloudinary. | Chave da API Cloudinary. |
| `CLOUDINARY_API_SECRET` | Opcional para iniciar; necessária para operações Cloudinary. | Segredo da API Cloudinary. |
| `GROQ_API_KEY` | Opcional para iniciar; necessária somente para `/api/chat`. | Chave da API Groq. |
| `RESEND_API_KEY` | Opcional. | Envio de e-mail via Resend; se ausente ou falhar, tenta SMTP. |
| `RESEND_FROM` | Opcional; padrão `PresenSee <onboarding@resend.dev>`. | Remetente no Resend. |
| `SMTP_USER` | Opcional para o servidor; para habilitar o fallback SMTP são necessários `SMTP_USER` e `SMTP_PASS`. | Usuário e remetente SMTP. |
| `SMTP_PASS` | Opcional para o servidor; necessário junto com `SMTP_USER` para SMTP. | Senha SMTP. |
| `SMTP_HOST` | Opcional; padrão `smtp.gmail.com`. | Host SMTP. |
| `SMTP_PORT` | Opcional; padrão `587`; `secure` é ativado quando a porta vale `465`. | Porta SMTP. |
| `FRONTEND_URL` | Opcional; padrão `https://presensee.com.br`. | URL usada para montar o link `/login` no e-mail de boas-vindas. |

O cadastro de escola continua sendo criado se o e-mail não puder ser enviado; nessa situação, a resposta inclui a senha provisória de fallback. O código também registra a senha provisória no log do servidor.

## Scripts disponíveis

| Script | Comportamento |
|---|---|
| `npm run dev` | Executa `tsx watch src/server.ts`. |
| `npm run build` | Executa `npx prisma generate && tsc`. |
| `npm start` | Executa `npx prisma db push && node dist/server.js`. |
| `npm run postinstall` | Executa `npx prisma generate` após instalação. |
| `npm test` | Não executa testes: imprime “Error: no test specified” e termina com erro. |

O `tsconfig.json` habilita modo estrito e `module: nodenext`, mas deixa `rootDir` e `outDir` comentados. Já `npm start` espera encontrar `dist/server.js`; confirme a saída da compilação no ambiente de deploy, pois o script de build não configura explicitamente esse diretório. `prisma/seed.ts` não está ligado a um script npm.

## Banco de dados, schema e migrations

O datasource Prisma é PostgreSQL e o cliente é gerado pelo provider `prisma-client-js`. Os modelos principais são:

- **Escola (`escolas`)**: tenant, dados institucionais e status.
- **User (`usuarios`)**: usuário, papel, escola, telefone, avatar e indicador `primeiroAcesso`.
- **Class (`turmas`)** e **Student (`alunos`)**: turmas e estudantes; matrícula e e-mail têm unicidade composta por escola no schema atual.
- **Attendance (`chamadas`)**, **Alert (`alertas`)** e **Grade (`notas`)**: frequência, alertas e notas.
- **Incident (`ocorrencias`)**: ocorrências e também registros internos de ficha cadastral/configuração de horário.
- **Event (`eventos`)**: calendário, público e indicação de abono de falta.
- **Chamado (`chamados`)**, **Comunicado (`comunicados`)**, **Auditoria (`auditoria`)** e **NotificacaoLida (`notificacoes_lidas`)**: suporte, comunicados, auditoria e leitura de notificações.

Enums definidos no schema: `Role` (`ADMIN`, `MANAGER`, `TEACHER`, `MONITOR`), `AttendanceStatus` (`PRESENT`, `ABSENT`, `EXCUSED`) e `AlertStatus` (`PENDING`, `RESOLVED`). O campo `escolaId` relaciona dados escolares ao tenant; algumas entidades e relações permitem valor nulo.

Há dois arquivos SQL em `prisma/migrations/`:

- `20260920174118_atualiza_tabelas_pt_e_evasao/migration.sql`: cria tabelas/enums iniciais, chaves e relações de frequência, alertas, notas e ocorrências.
- `20261112041212_isolamento_multi_tenant_final/migration.sql`: adiciona relações/colunas de escola, índices compostos de aluno e tabelas de escola, eventos, chamados, comunicados e auditoria.

O comando de inicialização de produção usa `prisma db push`, não `prisma migrate deploy`. O schema atual e os SQL versionados não são automaticamente aplicados como histórico de migrations por esse script. O schema inclui modelos adicionais, portanto verifique o alinhamento do banco antes de publicar alterações.

### Seed

`prisma/seed.ts` faz upsert do usuário `admin@presensee.com`, aplica a senha `123456` (hash bcryptjs com custo 10) e o papel `ADMIN`; na criação define `primeiroAcesso: false`. A senha é atualizada também quando o seed é executado novamente. O seed não tem script npm dedicado e não é executado automaticamente pelos scripts listados.

## Autenticação, primeiro acesso e papéis

- `POST /api/login` recebe e-mail/senha, normaliza o e-mail e retorna JWT com validade de **1 dia**. O payload contém `id`, `name`, `role` e `escolaId`; a resposta inclui dados do usuário sem a senha.
- Para usuários com `primeiroAcesso: true`, login responde `403` com `requirePasswordChange`, `userId` e mensagem, sem emitir token. `POST /api/change-initial-password` altera a senha (mínimo de seis caracteres) e desativa esse indicador.
- `POST /api/setup` é público. Cria usuário sem escola, usa `ADMIN` quando `role` não é enviado e marca `primeiroAcesso: false`; o código não exige papel ADMIN para chamar essa rota.
- Ao cadastrar escola, o sistema cria um usuário `MANAGER` ligado à escola com senha provisória e `primeiroAcesso: true`. Se o e-mail falhar, a senha provisória é devolvida no campo `senhaProvisoriaFallback`. `POST /api/escolas/:id/reenviar-acesso` gera outra senha provisória e reativa o primeiro acesso.
- O middleware exige `Authorization: Bearer <token>` nas rotas protegidas e rejeita tokens inválidos/expirados. As rotas protegidas não impõem uma matriz uniforme por papel: há verificações específicas dentro dos controllers.

Papéis previstos no enum:

| Papel | Descrição indicada no schema | Regras observáveis |
|---|---|---|
| `ADMIN` | Administrador | Pode visualizar dados globais em vários controllers; operações de escola, comunicados e leitura da auditoria têm verificações explícitas de administrador. |
| `MANAGER` | Coordenadores/Secretaria | Usuário gerado ao cadastrar escola; controllers escolares geralmente limitam resultados à escola vinculada. |
| `TEACHER` | Professores | Papel definido no schema como padrão de usuário. |
| `MONITOR` | Monitores de risco de evasão | Papel previsto no schema. |

As permissões não são uniformes para `MANAGER`, `TEACHER` e `MONITOR`: o middleware só verifica JWT; cada controller define se exige papel específico, escola vinculada ou apenas autenticação. Por exemplo, `/api/health` exige token, mas não confere se o papel é `ADMIN`.

## Multi-tenancy

`Escola` é a entidade tenant. O token carrega `escolaId`; em diversos listados e operações, usuários não-admin são filtrados ou validados contra essa escola, enquanto `ADMIN` pode ter visão global. Alunos têm índices únicos por `[escolaId, registration]` e `[escolaId, email]`. O login bloqueia usuário não-admin se o status da escola for exatamente `Bloqueada`.

O isolamento é feito nas consultas e validações dos controllers e não por políticas de banco declaradas no schema. A implementação não aplica o mesmo filtro em todos os endpoints/ações; consulte as regras de cada controller antes de conceder papéis ou expor dados entre escolas.

## API

Prefixo: `/api`. Corpos e respostas são JSON, exceto os dois uploads multipart indicados abaixo. As três primeiras rotas são públicas; todas as demais exigem JWT Bearer.

### Rotas públicas

| Método e caminho | Finalidade |
|---|---|
| `GET /api/status` | Retorna mensagem indicando que o backend está ativo. |
| `POST /api/login` | Autentica por e-mail/senha e emite token, ou solicita troca de senha inicial. |
| `POST /api/setup` | Cria o primeiro/novo usuário sem autenticação. |
| `POST /api/change-initial-password` | Altera senha de usuário em primeiro acesso usando `userId` e `newPassword`. |

### Rotas protegidas

| Método e caminho | Finalidade |
|---|---|
| `POST /api/chat` | Consulta o assistente Groq com dados do banco e pergunta enviada. |
| `GET /api/dashboard` | Resumo de alunos, risco e frequência; aceita `meses` (3, 6 ou 12; padrão 6). |
| `POST /api/escolas` | Cadastra escola e gestor inicial (somente ADMIN). |
| `GET /api/escolas` | Lista escolas (somente ADMIN). |
| `PATCH /api/escolas/:id/status` | Atualiza status da escola (somente ADMIN). |
| `POST /api/escolas/:id/reenviar-acesso` | Gera novas credenciais provisórias do gestor (somente ADMIN). |
| `DELETE /api/escolas/:id` | Exclui escola e dados vinculados pelo controller (somente ADMIN). |
| `POST /api/users` | Cria usuário, sujeito às validações de papel/escola do controller. |
| `GET /api/users` | Lista usuários; não-admin recebe usuários da própria escola vinculada. |
| `PATCH /api/users/:id` | Atualiza nome, e-mail e telefone, com validação de acesso ao usuário. |
| `PATCH /api/users/:id/avatar` | Atualiza avatar por upload do campo `photo`. |
| `DELETE /api/users/:id` | Exclui usuário, exceto gestor vinculado que só pode ser removido ao excluir a escola. |
| `GET /api/chamados` | Lista chamados; usuário não-admin vê os da sua escola. |
| `POST /api/chamados` | Abre chamado de suporte. |
| `PATCH /api/chamados/:id` | Atualiza status, prioridade, responsável, avaliação e/ou registra mensagem. |
| `GET /api/comunicados` | Lista comunicados; ADMIN vê todos e outros papéis veem publicados direcionados à escola. |
| `POST /api/comunicados` | Cria comunicado (somente ADMIN). |
| `PATCH /api/comunicados/:id` | Atualiza/publica comunicado (somente ADMIN). |
| `DELETE /api/comunicados/:id` | Exclui comunicado (somente ADMIN). |
| `GET /api/notificacoes-lidas` | Lista chaves de notificações lidas pelo usuário autenticado. |
| `POST /api/notificacoes-lidas` | Marca uma chave (`chave`) ou várias (`chaves`) como lidas. |
| `GET /api/health` | Diagnóstico de banco, infraestrutura, Cloudinary e contagens do sistema. Exige JWT; o controller não restringe a ADMIN. |
| `GET /api/auditoria` | Lista até 500 registros de auditoria (somente ADMIN). |
| `POST /api/auditoria` | Registra log de auditoria enviado no corpo; não há verificação ADMIN específica no controller. |
| `POST /api/classes` | Cria turma; aceita `name`, `year`, `course`, `shift` e, para ADMIN, `escolaId`. |
| `GET /api/classes` | Lista turmas e calcula frequência/contagens de risco. |
| `PATCH /api/classes/:id` | Atualiza dados da turma após validar escola. |
| `DELETE /api/classes/:id` | Exclui turma sem alunos matriculados. |
| `POST /api/students` | Cadastra aluno na turma (`classId`, `turmaId` ou `turma`) e pode salvar ficha complementar como ocorrência interna. |
| `GET /api/students` | Lista alunos com turma, frequência e risco calculados. |
| `GET /api/students/:id` | Retorna perfil, turma, frequência, alertas, notas e ficha complementar. |
| `PATCH /api/students/:id` | Atualiza dados do aluno e campos complementares da ficha. |
| `DELETE /api/students/:id` | Exclui aluno e registros relacionados removidos pelo controller. |
| `PATCH /api/students/:id/biometry` | Envia imagem biométrica no campo `photo`. |
| `GET /api/students/:id/attendance-history` | Lista histórico de frequência; aceita `month` e `year` para filtrar mês. |
| `GET /api/attendances` | Lista frequências; aceita `classId`, `date` e `studentId` como query. |
| `POST /api/attendances` | Registra presença/ausência/justificativa respeitando configuração horária e eventos abonados. |
| `GET /api/attendances/schedule-config` | Consulta configuração de horário; aceita `classId` (padrão `TODAS`). |
| `POST /api/attendances/schedule-config` | Salva configuração de horário por turma ou `TODAS`. |
| `POST /api/attendances/close-daily` | Encerra chamada e cria ausências ou justificativas para alunos sem registro. |
| `GET /api/alerts` | Lista alertas de risco, filtrados pela escola para usuário não-admin. |
| `GET /api/incidents` | Lista ocorrências; aceita `studentId` e omite tipos internos de ficha/configuração. |
| `POST /api/incidents` | Registra ocorrência, nota ou pendência. |
| `POST /api/incidents/certificate` | Envia atestado e registra justificativas para dias úteis do período. |
| `PATCH /api/incidents/:id` | Atualiza descrição/prioridade e estado resolvido ou pendente. |
| `DELETE /api/incidents/:id` | Exclui ocorrência. |
| `GET /api/events` | Lista eventos da escola/global e inclui datas e indicação de abono calculadas. |
| `POST /api/events` | Cria evento; eventos abonados sincronizam justificativas de frequência. |
| `PATCH /api/events/:id` | Atualiza evento e recalcula abonos associados. |
| `DELETE /api/events/:id` | Exclui evento e remove abonos relacionados conforme a lógica do controller. |

### Uploads

Uploads usam `multipart/form-data` e os nomes de campo abaixo:

- Avatar e biometria: `photo`; formatos permitidos `jpg`, `jpeg`, `png`, `webp`; limite de **5 MiB**; Cloudinary salva em `presensee_biometria`.
- Atestado: `file`; formatos permitidos `pdf`, `jpg`, `jpeg`, `png`; limite de **5 MiB**; Cloudinary salva em `presensee_atestados` com `resource_type: auto`.

O endpoint de upload grava o caminho retornado pelo Cloudinary. O servidor também expõe estaticamente a pasta local `uploads/` em `/uploads`.

## Execução e deploy

Desenvolvimento:

```sh
npm run dev
```

Build e início conforme scripts do projeto:

```sh
npm run build
npm start
```

`npm start` sincroniza o schema usando `prisma db push` antes de iniciar o servidor. Configure as variáveis e o banco no ambiente de execução; não há configuração de deploy ou provedor declarada nos scripts do `package.json`. O processo encerra sem iniciar o HTTP se a conexão ou query inicial do banco falhar.

## Observações operacionais e de segurança

- `cors()` é configurado sem lista de origens; o comportamento padrão do middleware não restringe origens.
- O segredo JWT de fallback está escrito no middleware. O login, porém, tenta assinar usando `process.env.JWT_SECRET` diretamente; configure `JWT_SECRET` para que emissão e validação utilizem o mesmo segredo.
- `/api/setup` é público e aceita o papel enviado no corpo (ou `ADMIN` por padrão). O código não limita essa rota a instalação inicial.
- A troca de senha inicial é pública e recebe apenas `userId` e `newPassword`; a validação de senha no controller exige seis caracteres.
- O seed contém credencial padrão e regrava a senha a cada execução; não o execute inadvertidamente em produção.
- O cadastro/reenviar acesso registra a senha provisória no log e pode devolvê-la na resposta quando o e-mail falha. Proteja logs e respostas desses fluxos.
- Para uploads, credenciais Cloudinary são necessárias na prática. A rota de saúde testa Cloudinary apenas quando as três variáveis estão presentes; sem elas informa serviço indisponível.
- A rota de chat envia contexto de dados do sistema à Groq; os dados coletados variam conforme o papel e a escola vinculada.
- O código usa dados biométricos (URL da foto) e dados pessoais de estudantes; controle credenciais, acesso ao banco, logs e links de arquivos de acordo com o ambiente.
- `api.http` contém exemplos com uma URL de produção e token Bearer embutido, além de exemplos legados. Não reutilize credenciais/tokens de exemplo; confirme caminhos e payloads com `src/routes/index.ts` e controllers. Por exemplo, o setup implementado é `/api/setup`, não `/api/admin/setup`.

