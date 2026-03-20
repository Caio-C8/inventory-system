# Inventory System - Documentação do Desenvolvedor

Bem-vindo(a) ao projeto Inventory System! Esta documentação tem como objetivo guiar novos desenvolvedores pelo projeto, explicando arquitetura, stack tecnológica, configuração de ambiente e as práticas de execução e como resolver as falhas mais comuns.

---

## 1. Visão Geral e Como Funciona
O **Inventory System** é estruturado como um **Monorepo** gerenciado com [Turborepo](https://turbo.build/) e [PNPM](https://pnpm.io/). 

O projeto é dividido em **aplicações (`apps/`)** e **pacotes compartilhados (`packages/`)**.
- A **aplicação web** interage com o usuário e se comunica com o backend.
- A **aplicação api (backend)** gerencia a regra de negócios e realiza as interações de banco de dados por meio do ORM Prisma.
- Os **pacotes** contêm códigos reutilizáveis e configurações comuns entre as aplicações (como bibliotecas, banco de dados, utilitários, validações Zod e configurações do TypeScript/ESLint).

---

## 2. Tecnologias (Stack)

- **Gerenciamento do Repositório:** Turborepo, PNPM Workspace
- **Frontend (`apps/web`):** Next.js 16, React 19, Tailwind CSS v4, React Query, React Hook Form, Radix UI.
- **Backend (`apps/api`):** NestJS 11, TypeScript, Zod, Passport (Autenticação JWT/Local).
- **Banco de Dados (`packages/database`):** PostgreSQL (orquestrado localmente via Docker) e Prisma ORM.
- **Validação e Tipagens (`packages/types`):** Zod (compartilhado entre backend e frontend).
- **Ferramentas de Qualidade:** ESLint, Prettier, Jest (testes no backend).

---

## 3. Estrutura de Diretórios e Como se Localizar

A estrutura do projeto segue o padrão monorepo:

```text
inventory-system/
├── apps/                 # Aplicações principais
│   ├── api/              # Backend (NestJS API RESTful)
│   └── web/              # Frontend (Next.js Application)
├── packages/             # Pacotes internos e configurações compartilhadas
│   ├── config/           # Configurações base (TypeScript, ESLint, Next, Nest)
│   ├── database/         # Prisma Schema (.prisma), migrações e o banco de dados
│   ├── types/            # Tipos e esquemas Zod (utilizados tanto na api quanto na web)
│   └── utils/            # Utilitários e funções de apoio (formatadores, helpers) independentes
├── docker-compose.yml    # Orquestração do Banco de Dados usando Docker
├── package.json          # Root scripts (build, dev, db:generate, lint, format)
└── turbo.json            # Configuração das rotinas do Turborepo (cache de build, dev)
```

**Dica de Localização:**
- Para alterar as **Tabelas do Banco** vá em `packages/database`.
- Para criar um **Novo Endpoint** ou serviço de backend vá em `apps/api`.
- Para alterar uma **Tela ou Componente UI** vá em `apps/web`.
- Para mudar/adicionar um **Objeto de Validação DTO**, adicione no `packages/types` para que ambos (backend e frontend) tenham acesso.

---

## 4. Configuração do Ambiente

1. **Pré-requisitos Necessários:**
   - [Node.js](https://nodejs.org/) (versão `>= 18.0.0`)
   - [PNPM](https://pnpm.io/) instalado globalmente (pode ser instalado via `npm install -g pnpm`)
   - [Docker](https://www.docker.com/) e Docker Compose (necessário para subir rapidamente o Postgres local)

2. **Instalação das Dependências:**
   No diretório raiz do projeto, execute:
   ```bash
   pnpm install
   ```

3. **Variáveis de Ambiente (.env):**
   Crie os arquivos `.env` copiando os exemplos (`.env.example`) nestes locais:
   - **Raiz do projeto:** para Docker/Banco (`cp .env.example .env`)
   - **`apps/api/.env`:** para o Backend (`cp apps/api/.env.example apps/api/.env`)
   - **`apps/web/.env`:** para o Frontend (`cp apps/web/.env.example apps/web/.env`)
   
   *Para rodar localmente, você pode apenas usar os valores padrões já fornecidos nesses exemplos.*

---

## 5. Como Executar a Aplicação

Siga este passo a passo sempre que for iniciar o seu ambiente de desenvolvimento.

1. **Subir o contêiner do Banco de Dados:**
   Certifique-se de que o Docker Docker/Docker Desktop está aberto e suba os contêineres:
   ```bash
   docker-compose up -d
   ```

2. **Gerar os Artefatos do Prisma e Sincronizar o Banco:**
   Como o Postgres está vazio inicialmente, você precisa gerar o cliente e aplicar o esquema no banco:
   ```bash
   pnpm run db:generate  # Gera as tipagens do Prisma Client
   pnpm run db:push      # Envia o schema.prisma para as tabelas do PostgreSQL
   ```

3. **Iniciando a Aplicação:**
   O Turborepo iniciará o frontend, backend e assistirá os pacotes auxiliares ao mesmo tempo. Na raiz, rode:
   ```bash
   pnpm run dev
   ```
   - **Frontend:** rodando em `http://localhost:3000`
   - **Backend:** rodando em `http://localhost:3001`

---

## 6. Troubleshooting Rápido

Problemas comuns e soluções diretas:

- **Erro de conexão com DB (Prisma):** Garanta que o Docker Desktop está aberto e rode `docker-compose up -d`. Confirme se criou o `.env` raiz.
- **Tabela não encontrada:** O Prisma está desatualizado. Rode `pnpm run db:push` na raiz.
- **"Cannot find module '@repo/...'" / Erros TS:** Rode `pnpm run build` na raiz e reinicie o TypeScript Server no VSCode (`Ctrl+Shift+P > TypeScript: Restart TS Server`).
- **Turborepo travado (Cache Bug):** Apague caches (`rm -rf .turbo node_modules/.cache`) e inicie novamente.
