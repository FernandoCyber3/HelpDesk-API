# 🎫 HelpDesk API

API RESTful para gestão de chamados, desenvolvida com Node.js, Express, Prisma ORM e autenticação JWT. Conta com controle de permissões por perfil, validações robustas e testes automatizados.

> 🖥️ Interface do projeto: [HelpDesk Front-end](https://github.com/FernandoCyber3/HelpDesk/tree/main)

---

## 🛠️ Tecnologias Utilizadas

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## ✨ Funcionalidades

- 🔐 **Autenticação** — cadastro e login com JWT e criptografia via bcrypt
- 👷 **Gestão de Técnicos** — criação, listagem, atualização e controle de horários disponíveis
- 🎫 **Gestão de Chamados** — criação, acompanhamento e atualização de status
- 🛠️ **Serviços Técnicos** — cadastro via seed, adição de serviços adicionais por chamado
- 👤 **Perfil de Usuário** — atualização de dados, senha e foto de perfil via upload
- 👥 **Gestão de Clientes** — listagem, atualização e remoção de contas
- 🔒 **Controle de Permissões** — rotas protegidas por perfil (`admin`, `technician`, `client`)
- ✅ **Validações com Zod** — validação robusta em todas as entradas da API
- 🧪 **Testes Automatizados** — cobertura com Jest e Supertest

---

## 📦 Instalação e Execução

### Pré-requisitos
- Node.js v18+
- Docker Desktop

### Passo a Passo

**1. Clone o repositório:**
```bash
git clone https://github.com/FernandoCyber3/HelpDesk-API.git
cd HelpDeskAPI
```

**2. Instale as dependências:**
```bash
npm install
```

**3. Configure o ambiente:**

Crie um arquivo `.env` na raiz do projeto:
```env
DATABASE_URL="postgres://postgres:postgres@localhost:5432/helpdesk?schema=public"
JWT_SECRET="sua_chave_secreta"
PORT=3333
ADMIN_PASSWORD="sua_senha_de_admin"
```

**4. Suba o banco de dados com Docker:**
```bash
docker-compose up -d
```

**5. Execute as migrations e seeds:**
```bash
npx prisma migrate deploy
npx prisma db seed
```

**6. Inicie o servidor:**
```bash
npm run dev
```

> O servidor estará disponível em: http://localhost:3333

---

## 🧪 Testes
```bash
npm run test:dev
```

---

## 📚 Endpoints

### 🔑 Autenticação

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| `POST` | `/users` | Criar conta de usuário | Público |
| `POST` | `/sessions` | Login e geração de Token JWT | Público |

### ⏰ Horários

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| `GET` | `/times` | Listar horários disponíveis | `admin` |

### 👷 Técnicos

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| `GET` | `/technicians` | Listar técnicos e horários | `admin` |
| `POST` | `/technicians` | Criar novo técnico | `admin` |
| `PUT` | `/technicians/:id` | Atualizar dados e horários | `admin` |

### 🛠️ Serviços

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| `GET` | `/services` | Listar serviços disponíveis | Autenticado |
| `POST` | `/services` | Criar novo serviço | `admin` |
| `POST` | `/services/additional/:ticketId` | Adicionar serviço adicional ao chamado | `technician` |
| `PUT` | `/services/:id` | Atualizar informações do serviço | `admin` |
| `PATCH` | `/services/:id` | Atualizar status do serviço | `admin` |
| `DELETE` | `/services/additional/delete/:ticketId/:serviceId` | Deletar serviço adicional do chamado | `technician` |

### 👥 Clientes

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| `GET` | `/customers` | Listar todos os clientes | `admin` |
| `PUT` | `/customers/:id` | Atualizar dados do cliente | `admin` |
| `DELETE` | `/customers/:id` | Deletar conta do cliente | `admin` / `client` |

### 🎫 Chamados

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| `GET` | `/tickets` | Listar todos os chamados | Autenticado |
| `GET` | `/tickets/:id` | Detalhar chamado específico | Autenticado |
| `POST` | `/tickets` | Criar novo chamado | `client` |
| `PATCH` | `/tickets/:id` | Atualizar status do chamado | `admin` / `technician` |

### 👤 Perfil de Usuário

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| `GET` | `/profile/:id` | Listar dados da conta | `technician` / `client` |
| `PUT` | `/profile/:id` | Atualizar dados da conta | `technician` / `client` |
| `PATCH` | `/profile/:id` | Atualizar senha da conta | `technician` / `client` |

### 📷 Upload de Foto de Perfil

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| `GET` | `/uploads` | Listar foto de perfil | Autenticado |
| `POST` | `/uploads/:id` | Upload e atualização da foto de perfil | `technician` / `client` |

---

## 🔒 Autenticação

Todas as rotas protegidas exigem o envio do token no cabeçalho da requisição:
```http
Authorization: Bearer <seu_token_jwt>
```
