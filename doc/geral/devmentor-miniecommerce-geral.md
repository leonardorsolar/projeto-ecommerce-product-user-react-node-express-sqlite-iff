# DevMentor — Documentação Geral
# Mini E-commerce

> Gerado com Spec-Driven Development (SDD) — v2.0

---

## ✅ Status do Planejamento

- [x] Visão geral validada
- [x] Stack tecnológica definida
- [x] Banco de dados escolhido
- [x] ORM decidido (sem ORM)
- [x] Arquitetura selecionada
- [x] Padrões de código estabelecidos
- [x] Estratégia de testes definida
- [x] Tratamento de erros planejado
- [x] Roadmap aprovado
- [ ] Pronto para implementação

---

## 🎯 Informações do Projeto

| Campo              | Valor                                          |
|--------------------|------------------------------------------------|
| Produto            | Mini E-commerce                                |
| Tipo               | Full Stack                                     |
| Prazo              | 1 hora                                         |
| Nível              | Iniciante                                      |
| Problema resolvido | Exercício acadêmico de desenvolvimento web full stack |

---

## ⚡ Stack Tecnológica

| Camada    | Tecnologia                  | Justificativa                                      |
|-----------|-----------------------------|----------------------------------------------------|
| Backend   | Node.js + Express + TypeScript | Familiaridade + tipagem para exercício acadêmico |
| Frontend  | React + TypeScript          | Solicitado pelo aluno                              |
| Banco     | SQLite                      | Arquivo local, sem servidor, setup rápido          |

---

## 🗄️ Banco de Dados

**Banco escolhido:** SQLite

**Justificativa:** Arquivo local, zero configuração de servidor, perfeito para exercício acadêmico com prazo curto.

---

## 🔌 ORM

**Decisão:** Sem ORM — queries SQL diretas com `better-sqlite3`

**Justificativa:** Menos dependências, setup mais rápido, controle total sobre queries, ideal para prazo de 1 hora.

---

## 🏗️ Arquitetura Escolhida

**Padrão Backend:** Camadas com Repository

**Fluxo de uma requisição:**
```
Request → Route → Controller → Service → Repository → SQLite
```

### Estrutura de Pastas — Backend

```
backend/
├── src/
│   ├── routes/          # Rotas da API (Express Router)
│   ├── controllers/     # Recebe request, delega para services
│   ├── services/        # Lógica de negócio
│   ├── repositories/    # Acesso direto ao SQLite (queries SQL)
│   ├── database/
│   │   ├── db.ts        # Conexão SQLite (better-sqlite3)
│   │   └── seed.ts      # Dados iniciais de produtos
│   └── server.ts        # Ponto de entrada
└── package.json
```

### Estrutura de Pastas — Frontend

```
frontend/
├── src/
│   ├── components/      # ProductCard, CartItem
│   ├── pages/           # Home, Cart
│   ├── services/        # api.ts (chamadas ao backend)
│   └── App.tsx
└── package.json
```

| Convenção     | Uso                                        |
|---------------|--------------------------------------------|
| camelCase     | Funções, variáveis, arquivos `.ts`         |
| PascalCase    | Classes, componentes React, arquivos `.tsx`|
| Ponto entrada | `server.ts` (backend), `main.tsx` (frontend)|

---

## 📐 Padrões de Código

| Elemento        | Padrão                                      |
|-----------------|---------------------------------------------|
| Nomenclatura    | camelCase para funções/variáveis, PascalCase para classes/componentes |
| Formatação      | Prettier + ESLint (básico)                  |
| Documentação    | Comentários simples em português            |
| Ordem de imports| 1º libs externas, 2º módulos internos       |

---

## 🧪 Estratégia de Testes

> **Decisão:** Sem testes automatizados dado o prazo de 1 hora.
> Foco em entregar funcionalidade funcionando e testar manualmente via Insomnia/Postman.

---

## 🚨 Tratamento de Erros

| Elemento      | Decisão                                          |
|---------------|--------------------------------------------------|
| Hierarquia    | Try/catch simples nos controllers                |
| Formato       | `{ error: "mensagem descritiva" }`               |
| Logging       | `console.error` para erros críticos              |

**Exemplo de resposta de erro:**
```json
{
  "error": "Produto não encontrado"
}
```

---

## 📅 Roadmap e Sprints

### Sprint 1 — Setup & Deploy (15 min)
- [ ] Criar estrutura de pastas backend e frontend
- [ ] Instalar dependências (Express, TypeScript, better-sqlite3, React)
- [ ] Configurar `tsconfig.json` em ambos
- [ ] Criar banco SQLite + tabela de produtos + seed
- [ ] Configurar CORS no backend
- [ ] Deploy (Vercel para frontend / Railway para backend)

### Sprint 2 — Backend Completo (20 min)
- [ ] `db.ts` — conexão SQLite
- [ ] `ProductRepository` — queries SQL (listar, buscar por ID)
- [ ] `ProductService` — lógica de negócio
- [ ] `ProductController` — handlers das rotas
- [ ] Rotas: `GET /api/products` e `GET /api/products/:id`
- [ ] Testar no Insomnia/Postman

### Sprint 3 — Frontend (15 min)
- [ ] Configurar React + React Router
- [ ] `api.ts` — chamadas ao backend
- [ ] Página Home — listagem de produtos
- [ ] Componente `ProductCard`
- [ ] Página Cart — carrinho simples

### Sprint 4 — Integração (10 min)
- [ ] Conectar frontend ao backend
- [ ] Testar fluxo completo
- [ ] Ajustes finais de layout
- [ ] README básico

---

## 🔗 Endpoints da API

| Método | Rota                  | Descrição              |
|--------|-----------------------|------------------------|
| GET    | `/api/products`       | Listar todos os produtos |
| GET    | `/api/products/:id`   | Buscar produto por ID  |

---

*Documento gerado pelo DevMentor v2.0 — Spec-Driven Development*
