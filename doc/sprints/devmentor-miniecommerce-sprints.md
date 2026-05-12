# DevMentor — Roadmap & Sprints
# Mini E-commerce

> Prazo total: 1 hora | Stack: Node.js + Express + TypeScript + React + SQLite

---

## Visão Geral dos Sprints

| Sprint | Nome               | Duração | Status |
|--------|--------------------|---------|--------|
| 1      | Setup & Deploy     | 15 min  | ⬜ Pendente |
| 2      | Backend Completo   | 20 min  | ⬜ Pendente |
| 3      | Frontend           | 15 min  | ⬜ Pendente |
| 4      | Integração         | 10 min  | ⬜ Pendente |

---

## Sprint 1 — Setup & Deploy (15 min)

### Objetivo
Ter o ambiente de desenvolvimento funcionando com a estrutura de pastas criada, dependências instaladas e banco de dados pronto com dados de seed.

### Checklist

#### Backend
- [ ] Criar pasta `backend/`
- [ ] Executar `npm init -y`
- [ ] Instalar dependências de produção:
  ```bash
  npm install express better-sqlite3 cors
  ```
- [ ] Instalar dependências de desenvolvimento:
  ```bash
  npm install -D typescript ts-node @types/express @types/better-sqlite3 @types/cors @types/node nodemon
  ```
- [ ] Criar `tsconfig.json`:
  ```json
  {
    "compilerOptions": {
      "target": "ES2020",
      "module": "commonjs",
      "rootDir": "./src",
      "outDir": "./dist",
      "strict": true,
      "esModuleInterop": true
    }
  }
  ```
- [ ] Criar estrutura de pastas:
  ```
  src/routes/
  src/controllers/
  src/services/
  src/repositories/
  src/database/
  ```
- [ ] Criar `src/database/db.ts` com conexão SQLite
- [ ] Criar tabela `products` no banco
- [ ] Criar `src/database/seed.ts` com 5–10 produtos de exemplo
- [ ] Criar `src/server.ts` com Express + CORS configurado
- [ ] Adicionar scripts no `package.json`:
  ```json
  "scripts": {
    "dev": "nodemon --exec ts-node src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js"
  }
  ```
- [ ] Testar: `npm run dev` → servidor rodando na porta 3333

#### Frontend
- [ ] Executar `npm create vite@latest frontend -- --template react-ts`
- [ ] Entrar na pasta e instalar dependências:
  ```bash
  cd frontend && npm install
  npm install axios react-router-dom
  npm install -D @types/react-router-dom
  ```
- [ ] Criar estrutura de pastas:
  ```
  src/components/
  src/pages/
  src/services/
  ```
- [ ] Testar: `npm run dev` → app rodando na porta 5173

#### Deploy (pode deixar para o final)
- [ ] Backend → Railway ou Render
- [ ] Frontend → Vercel ou Netlify
- [ ] Configurar variável de ambiente `VITE_API_URL` no frontend

### Entregável do Sprint
> Ambiente funcionando, banco criado com seed, servidores rodando sem erro.

---

## Sprint 2 — Backend Completo (20 min)

### Objetivo
Implementar a API REST completa com a arquitetura em camadas: Repository → Service → Controller → Route.

### Checklist

#### Database
- [ ] `src/database/db.ts` — instância única do SQLite:
  ```typescript
  import Database from 'better-sqlite3'
  const db = new Database('./database.sqlite')
  export default db
  ```
- [ ] `src/database/seed.ts` — criar tabela e inserir produtos:
  ```sql
  CREATE TABLE IF NOT EXISTS products (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    name    TEXT    NOT NULL,
    price   REAL    NOT NULL,
    image   TEXT,
    stock   INTEGER DEFAULT 0
  )
  ```

#### Repository
- [ ] `src/repositories/productRepository.ts`
  - [ ] `findAll()` — SELECT todos os produtos
  - [ ] `findById(id)` — SELECT por ID

#### Service
- [ ] `src/services/productService.ts`
  - [ ] `getAllProducts()` — chama repository, aplica regras se necessário
  - [ ] `getProductById(id)` — valida se produto existe, lança erro se não

#### Controller
- [ ] `src/controllers/productController.ts`
  - [ ] `index(req, res)` — GET /api/products
  - [ ] `show(req, res)` — GET /api/products/:id
  - [ ] Try/catch em ambos com resposta `{ error }` em caso de falha

#### Routes
- [ ] `src/routes/productRoutes.ts`
  ```typescript
  router.get('/', productController.index)
  router.get('/:id', productController.show)
  ```
- [ ] Registrar no `server.ts`:
  ```typescript
  app.use('/api/products', productRoutes)
  ```

#### Testes Manuais (Insomnia/Postman)
- [ ] `GET http://localhost:3333/api/products` → retorna array de produtos
- [ ] `GET http://localhost:3333/api/products/1` → retorna produto
- [ ] `GET http://localhost:3333/api/products/999` → retorna `{ error: "Produto não encontrado" }`

### Entregável do Sprint
> API funcionando com listagem e busca por ID, testada e sem erros.

---

## Sprint 3 — Frontend (15 min)

### Objetivo
Implementar as telas do mini e-commerce com listagem de produtos e carrinho simples.

### Checklist

#### Serviço de API
- [ ] `src/services/api.ts`
  ```typescript
  import axios from 'axios'
  const api = axios.create({ baseURL: import.meta.env.VITE_API_URL || 'http://localhost:3333' })
  export default api
  ```
- [ ] `src/services/productService.ts`
  - [ ] `getProducts()` → GET /api/products
  - [ ] `getProductById(id)` → GET /api/products/:id

#### Tipos
- [ ] `src/types/Product.ts`
  ```typescript
  export interface Product {
    id: number
    name: string
    price: number
    image?: string
    stock: number
  }
  ```

#### Componentes
- [ ] `src/components/ProductCard.tsx`
  - Exibe: imagem, nome, preço
  - Botão: "Adicionar ao carrinho"
- [ ] `src/components/CartItem.tsx`
  - Exibe: nome, quantidade, preço unitário, subtotal
  - Botão: "Remover"

#### Páginas
- [ ] `src/pages/Home.tsx`
  - Busca produtos via `productService.getProducts()`
  - Loading state enquanto carrega
  - Grid de `ProductCard`
- [ ] `src/pages/Cart.tsx`
  - Lista os itens do carrinho
  - Exibe total
  - Botão "Finalizar" (apenas visual)

#### Roteamento e Estado
- [ ] `src/App.tsx` — configurar React Router:
  ```
  / → Home
  /cart → Cart
  ```
- [ ] Estado do carrinho via `useState` no `App.tsx` (prop drilling simples)

### Entregável do Sprint
> Telas de listagem e carrinho funcionando, sem integração com backend ainda.

---

## Sprint 4 — Integração (10 min)

### Objetivo
Conectar frontend ao backend, testar o fluxo completo e finalizar o projeto.

### Checklist

#### Integração
- [ ] Confirmar que `VITE_API_URL` aponta para o backend correto
- [ ] Testar `Home.tsx` carregando produtos reais do banco SQLite
- [ ] Testar adição de produto ao carrinho
- [ ] Testar página `Cart.tsx` com itens reais
- [ ] Testar remoção de itens do carrinho

#### Ajustes Finais
- [ ] Tratar erro de rede (backend fora do ar) com mensagem amigável
- [ ] Verificar responsividade básica (mobile e desktop)
- [ ] Corrigir bugs encontrados nos testes

#### Documentação
- [ ] `README.md` com:
  - [ ] Descrição do projeto
  - [ ] Pré-requisitos (Node.js)
  - [ ] Como instalar e rodar o backend
  - [ ] Como instalar e rodar o frontend
  - [ ] Variáveis de ambiente necessárias
  - [ ] Endpoints da API

#### Checklist Final de Entrega
- [ ] Backend rodando sem erros
- [ ] Frontend rodando sem erros
- [ ] Listagem de produtos funcionando
- [ ] Carrinho funcionando (adicionar/remover)
- [ ] README completo
- [ ] Código commitado no GitHub

### Entregável do Sprint
> Projeto completo, funcionando end-to-end, pronto para entrega.

---

## 🔗 Endpoints da API (Referência)

| Método | Rota                  | Descrição                | Status esperado |
|--------|-----------------------|--------------------------|-----------------|
| GET    | `/api/products`       | Listar todos os produtos | 200             |
| GET    | `/api/products/:id`   | Buscar produto por ID    | 200 / 404       |

---

*Documento gerado pelo DevMentor v2.0 — Spec-Driven Development*
