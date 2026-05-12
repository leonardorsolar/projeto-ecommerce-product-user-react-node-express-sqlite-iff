# Spec: Listagem e Detalhe de Produtos

> Mini E-commerce — Spec-Driven Development (SDD)

---

## PRD — Product Requirements Document

### Objetivo
Permitir que o visitante visualize todos os produtos disponíveis no mini e-commerce e acesse o detalhe de cada um para adicioná-lo ao carrinho.

### Context / Problem
Sem uma listagem de produtos, o usuário não consegue navegar pelo catálogo nem realizar compras. Esta é a funcionalidade central do e-commerce.

### Product Scope

#### In Scope
- Listar todos os produtos cadastrados no banco
- Exibir nome, preço, imagem e estoque de cada produto
- Buscar um produto específico por ID
- Retornar erro claro quando produto não for encontrado

#### Out of Scope
- Filtros por categoria ou preço
- Paginação
- Busca por texto
- Cadastro ou edição de produtos (CRUD administrativo)
- Avaliações e comentários

---

### Functional Requirements

| ID   | Prioridade | Descrição                                                              |
|------|------------|------------------------------------------------------------------------|
| FR01 | shall      | O sistema deve listar todos os produtos disponíveis                    |
| FR02 | shall      | O sistema deve retornar os campos: id, name, price, image, stock       |
| FR03 | shall      | O sistema deve permitir buscar um produto pelo seu ID                  |
| FR04 | shall      | O sistema deve retornar erro 404 quando o produto não for encontrado   |
| FR05 | should     | O frontend deve exibir estado de loading enquanto busca os produtos    |
| FR06 | should     | O frontend deve exibir mensagem de erro caso a API falhe               |

---

### Business Rules

| ID   | Regra                                                               |
|------|---------------------------------------------------------------------|
| BR01 | Produtos com estoque zero devem aparecer na listagem (mas desabilitados para adição ao carrinho) |
| BR02 | O preço deve ser exibido formatado em R$ (moeda brasileira)         |
| BR03 | Se não houver imagem, exibir imagem placeholder                     |

---

### Acceptance Criteria

| ID   | Cenário (Given / When / Then)                                                                              |
|------|------------------------------------------------------------------------------------------------------------|
| AC01 | Dado que existem produtos no banco, quando GET /api/products é chamado, então retorna 200 com array de produtos |
| AC02 | Dado um ID válido, quando GET /api/products/:id é chamado, então retorna 200 com o produto                |
| AC03 | Dado um ID inexistente, quando GET /api/products/:id é chamado, então retorna 404 com mensagem de erro    |
| AC04 | Dado que a página Home carrega, quando os dados chegam da API, então os ProductCards são renderizados     |
| AC05 | Dado que a API está fora do ar, quando a Home carrega, então exibe mensagem de erro amigável              |

---

## TechSpec — Technical Specification

### Stack

| Camada    | Tecnologia                     |
|-----------|--------------------------------|
| Frontend  | React + TypeScript             |
| Backend   | Node.js + Express + TypeScript |
| Banco     | SQLite                         |
| ORM       | Sem ORM — better-sqlite3       |

---

### Backend

#### Endpoints

```
GET /api/products
GET /api/products/:id
```

#### Responses — GET /api/products

| Status | Descrição           | Body                            |
|--------|---------------------|---------------------------------|
| 200    | Sucesso             | `Product[]`                     |
| 500    | Erro interno        | `{ error: "Erro ao buscar produtos" }` |

**Exemplo de resposta 200:**
```json
[
  {
    "id": 1,
    "name": "Camiseta Básica",
    "price": 49.90,
    "image": "https://...",
    "stock": 10
  }
]
```

#### Responses — GET /api/products/:id

| Status | Descrição              | Body                                  |
|--------|------------------------|---------------------------------------|
| 200    | Produto encontrado     | `Product`                             |
| 404    | Produto não encontrado | `{ error: "Produto não encontrado" }` |
| 500    | Erro interno           | `{ error: "Erro ao buscar produto" }` |

---

#### Schema de Banco

```sql
CREATE TABLE IF NOT EXISTS products (
  id     INTEGER PRIMARY KEY AUTOINCREMENT,
  name   TEXT    NOT NULL,
  price  REAL    NOT NULL,
  image  TEXT,
  stock  INTEGER DEFAULT 0
);
```

#### Seed de Dados

```sql
INSERT INTO products (name, price, image, stock) VALUES
  ('Camiseta Básica', 49.90, null, 10),
  ('Calça Jeans', 129.90, null, 5),
  ('Tênis Casual', 199.90, null, 8),
  ('Boné Aba Curva', 39.90, null, 15),
  ('Mochila Urbana', 149.90, null, 3);
```

---

#### Repository — `productRepository.ts`

```typescript
import db from '../database/db'
import { Product } from '../types/Product'

export const productRepository = {
  findAll(): Product[] {
    return db.prepare('SELECT * FROM products').all() as Product[]
  },

  findById(id: number): Product | undefined {
    return db.prepare('SELECT * FROM products WHERE id = ?').get(id) as Product | undefined
  }
}
```

---

#### Service — `productService.ts`

```typescript
import { productRepository } from '../repositories/productRepository'

export const productService = {
  getAllProducts() {
    return productRepository.findAll()
  },

  getProductById(id: number) {
    const product = productRepository.findById(id)
    if (!product) throw new Error('Produto não encontrado')
    return product
  }
}
```

---

#### Controller — `productController.ts`

```typescript
import { Request, Response } from 'express'
import { productService } from '../services/productService'

export const productController = {
  index(req: Request, res: Response) {
    try {
      const products = productService.getAllProducts()
      res.json(products)
    } catch (error) {
      res.status(500).json({ error: 'Erro ao buscar produtos' })
    }
  },

  show(req: Request, res: Response) {
    try {
      const id = Number(req.params.id)
      const product = productService.getProductById(id)
      res.json(product)
    } catch (error) {
      res.status(404).json({ error: 'Produto não encontrado' })
    }
  }
}
```

---

#### Routes — `productRoutes.ts`

```typescript
import { Router } from 'express'
import { productController } from '../controllers/productController'

const router = Router()

router.get('/', productController.index)
router.get('/:id', productController.show)

export default router
```

---

### Frontend

#### Tipo — `src/types/Product.ts`

```typescript
export interface Product {
  id: number
  name: string
  price: number
  image?: string
  stock: number
}
```

---

#### Serviço — `src/services/productService.ts`

```typescript
import api from './api'
import { Product } from '../types/Product'

export const getProducts = async (): Promise<Product[]> => {
  const { data } = await api.get('/api/products')
  return data
}

export const getProductById = async (id: number): Promise<Product> => {
  const { data } = await api.get(`/api/products/${id}`)
  return data
}
```

---

#### Componente — `ProductCard.tsx`

| Prop       | Tipo       | Descrição                        |
|------------|------------|----------------------------------|
| product    | Product    | Dados do produto                 |
| onAddToCart| (p: Product) => void | Callback para adicionar ao carrinho |

**Campos exibidos:**
- Imagem (ou placeholder se vazia)
- Nome do produto
- Preço formatado: `R$ 49,90`
- Botão "Adicionar ao carrinho" (desabilitado se `stock === 0`)

---

#### Página — `Home.tsx`

**Fluxo de UI:**
1. Componente monta → chama `getProducts()`
2. Enquanto carrega → exibe "Carregando produtos..."
3. Sucesso → renderiza grid de `ProductCard`
4. Erro → exibe "Erro ao carregar produtos. Tente novamente."

---

#### Diagrama de Fluxo — Listagem

```
[Home monta]
      ↓
[getProducts() chamado]
      ↓
[Loading state = true]
      ↓
[GET /api/products]
      ↓ erro → exibe mensagem de erro
      ↓ sucesso
[Loading state = false]
      ↓
[Renderiza grid de ProductCard]
      ↓
[Usuário clica "Adicionar ao carrinho"]
      ↓
[onAddToCart(product) chamado no App.tsx]
      ↓
[Produto adicionado ao estado do carrinho]
```

---

### Testes

#### Unitários
- [ ] `productService.getAllProducts()` retorna array de produtos
- [ ] `productService.getProductById(id)` retorna produto existente
- [ ] `productService.getProductById(999)` lança erro "Produto não encontrado"

#### Integração
- [ ] `GET /api/products` retorna 200 com array
- [ ] `GET /api/products/1` retorna 200 com produto
- [ ] `GET /api/products/999` retorna 404 com `{ error }`

#### E2E (manual)
- [ ] Home carrega e exibe os produtos do banco
- [ ] Mensagem de erro aparece quando backend está offline
- [ ] Botão desabilitado para produto com estoque zero

---

*Documento gerado pelo DevMentor v2.0 — Spec-Driven Development*
