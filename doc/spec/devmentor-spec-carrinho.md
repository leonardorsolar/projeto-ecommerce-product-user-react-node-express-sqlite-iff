# Spec: Carrinho de Compras

> Mini E-commerce — Spec-Driven Development (SDD)

---

## PRD — Product Requirements Document

### Objetivo
Permitir que o visitante adicione produtos ao carrinho, visualize os itens selecionados, ajuste quantidades e veja o valor total da compra.

### Context / Problem
Sem um carrinho funcional, o usuário não consegue selecionar produtos para compra. O carrinho é a ponte entre a listagem de produtos e a finalização do pedido.

### Product Scope

#### In Scope
- Adicionar produto ao carrinho a partir da listagem
- Visualizar itens do carrinho com nome, quantidade e preço
- Remover item do carrinho
- Calcular e exibir o total da compra
- Persistir carrinho na sessão (estado em memória — sem banco)

#### Out of Scope
- Persistência do carrinho no banco de dados
- Alteração de quantidade (apenas adicionar/remover)
- Cupom de desconto
- Cálculo de frete
- Finalização real do pedido (checkout com pagamento)
- Login/autenticação para finalizar

---

### Functional Requirements

| ID   | Prioridade | Descrição                                                                |
|------|------------|--------------------------------------------------------------------------|
| FR01 | shall      | O usuário deve poder adicionar um produto ao carrinho                    |
| FR02 | shall      | O sistema deve exibir a lista de itens no carrinho                       |
| FR03 | shall      | O sistema deve exibir o total calculado dos itens no carrinho            |
| FR04 | shall      | O usuário deve poder remover um item do carrinho                         |
| FR05 | should     | O carrinho deve exibir a quantidade de itens no ícone/link de navegação  |
| FR06 | should     | Adicionar o mesmo produto novamente deve incrementar a quantidade         |

---

### Business Rules

| ID   | Regra                                                                    |
|------|--------------------------------------------------------------------------|
| BR01 | Não é possível adicionar produto com estoque zero ao carrinho            |
| BR02 | O total deve ser calculado como: `Σ (price × quantity)` de cada item    |
| BR03 | O carrinho vive apenas em memória (estado React) — sem persistência      |
| BR04 | Preços devem ser exibidos em R$ com duas casas decimais                  |

---

### Acceptance Criteria

| ID   | Cenário (Given / When / Then)                                                                                        |
|------|----------------------------------------------------------------------------------------------------------------------|
| AC01 | Dado um produto com estoque disponível, quando clica "Adicionar ao carrinho", então o produto aparece na página Cart |
| AC02 | Dado um produto já no carrinho, quando clica "Adicionar" novamente, então a quantidade incrementa em 1              |
| AC03 | Dado itens no carrinho, quando acessa /cart, então exibe lista com nome, quantidade, preço unitário e subtotal      |
| AC04 | Dado itens no carrinho, quando clica "Remover", então o item é retirado da lista                                    |
| AC05 | Dado itens no carrinho, quando visualiza /cart, então o total exibido é a soma correta de todos os subtotais        |
| AC06 | Dado produto com estoque zero, quando tenta adicionar, então o botão está desabilitado e nada acontece              |

---

## TechSpec — Technical Specification

### Stack

| Camada    | Tecnologia                     |
|-----------|--------------------------------|
| Frontend  | React + TypeScript             |
| Backend   | N/A — carrinho é client-side   |
| Banco     | N/A — estado em memória        |

> O carrinho é implementado inteiramente no frontend via `useState` no `App.tsx`. Não há endpoint de carrinho no backend.

---

### Frontend

#### Tipo — `src/types/CartItem.ts`

```typescript
import { Product } from './Product'

export interface CartItem {
  product: Product
  quantity: number
}
```

---

#### Estado Global — `App.tsx`

O carrinho é gerenciado com `useState` no componente raiz e passado por props:

```typescript
const [cartItems, setCartItems] = useState<CartItem[]>([])

const addToCart = (product: Product) => {
  setCartItems(prev => {
    const existing = prev.find(item => item.product.id === product.id)
    if (existing) {
      // incrementa quantidade
      return prev.map(item =>
        item.product.id === product.id
          ? { ...item, quantity: item.quantity + 1 }
          : item
      )
    }
    // novo item
    return [...prev, { product, quantity: 1 }]
  })
}

const removeFromCart = (productId: number) => {
  setCartItems(prev => prev.filter(item => item.product.id !== productId))
}

const cartTotal = cartItems.reduce(
  (total, item) => total + item.product.price * item.quantity,
  0
)
```

---

#### Componente — `CartItem.tsx`

| Prop           | Tipo       | Descrição                         |
|----------------|------------|-----------------------------------|
| item           | CartItem   | Item do carrinho                  |
| onRemove       | (id: number) => void | Callback para remover   |

**Campos exibidos:**
- Nome do produto
- Quantidade
- Preço unitário formatado
- Subtotal (price × quantity) formatado
- Botão "Remover"

---

#### Página — `Cart.tsx`

| Prop           | Tipo         | Descrição                        |
|----------------|--------------|----------------------------------|
| items          | CartItem[]   | Lista de itens do carrinho       |
| onRemove       | (id: number) => void | Callback para remover    |
| total          | number       | Total calculado no App.tsx       |

**Fluxo de UI:**
1. Se `items.length === 0` → exibe "Seu carrinho está vazio" + link para Home
2. Se há itens → renderiza lista de `CartItem`
3. Exibe total formatado ao final da lista
4. Botão "Finalizar Compra" (apenas visual, sem ação real)

---

#### Navegação — `App.tsx` com React Router

```typescript
<nav>
  <Link to="/">Produtos</Link>
  <Link to="/cart">
    Carrinho ({cartItems.reduce((n, i) => n + i.quantity, 0)})
  </Link>
</nav>

<Routes>
  <Route path="/" element={<Home onAddToCart={addToCart} />} />
  <Route path="/cart" element={
    <Cart items={cartItems} onRemove={removeFromCart} total={cartTotal} />
  } />
</Routes>
```

---

#### Diagrama de Fluxo — Adicionar ao Carrinho

```
[Usuário clica "Adicionar ao carrinho" no ProductCard]
        ↓
[onAddToCart(product) chamado]
        ↓
[product.stock === 0?]
  ↓ sim → botão desabilitado, nada acontece
        ↓ não
[Produto já está no carrinho?]
  ↓ sim → quantity += 1
        ↓ não
[Adiciona { product, quantity: 1 } ao array]
        ↓
[Estado atualizado → React re-renderiza]
        ↓
[Contador do carrinho na navbar atualiza]
```

---

#### Diagrama de Fluxo — Página Cart

```
[Usuário acessa /cart]
        ↓
[cartItems.length === 0?]
  ↓ sim → exibe "Carrinho vazio" + link Home
        ↓ não
[Renderiza lista de CartItem]
        ↓
[Exibe total = Σ (price × quantity)]
        ↓
[Usuário clica "Remover" em um item]
        ↓
[onRemove(productId) chamado]
        ↓
[Item filtrado do array]
        ↓
[React re-renderiza lista e total]
```

---

### Utilitário de Formatação

```typescript
// src/utils/formatCurrency.ts
export const formatCurrency = (value: number): string => {
  return value.toLocaleString('pt-BR', {
    style: 'currency',
    currency: 'BRL'
  })
}
// Exemplo: formatCurrency(49.90) → "R$ 49,90"
```

---

### Testes

#### Unitários (lógica do carrinho)
- [ ] `addToCart` adiciona novo produto com quantity 1
- [ ] `addToCart` incrementa quantity quando produto já existe
- [ ] `removeFromCart` remove o produto correto do array
- [ ] `cartTotal` calcula corretamente: `Σ (price × quantity)`
- [ ] Produto com `stock === 0` não pode ser adicionado

#### Integração (componentes)
- [ ] `Cart` exibe "carrinho vazio" quando `items = []`
- [ ] `Cart` renderiza N `CartItem` para N itens
- [ ] `Cart` exibe total correto
- [ ] Botão "Remover" chama `onRemove` com o ID correto
- [ ] Contador na navbar reflete total de itens

#### E2E (manual)
- [ ] Adicionar produto na Home → aparece no Cart
- [ ] Adicionar mesmo produto duas vezes → quantity = 2
- [ ] Remover item → some da lista
- [ ] Carrinho vazio → mensagem exibida
- [ ] Total calculado corretamente com múltiplos itens

---

*Documento gerado pelo DevMentor v2.0 — Spec-Driven Development*
