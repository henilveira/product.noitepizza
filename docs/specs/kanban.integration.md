# Integração Backend: Kanban de Pedidos

> Versão: 1.0 | Data: 2026-05-17 | Status: Pronto para integração
> Base URL dev: `http://localhost:3000`

---

## Índice

1. [Visão geral](#visão-geral)
2. [Autenticação](#autenticação)
3. [Formato de erro padrão](#formato-de-erro-padrão)
4. [Endpoints](#endpoints)
   - [POST /orders](#post-orders)
   - [GET /orders](#get-orders)
   - [GET /orders/:id](#get-ordersid)
   - [PATCH /orders/:id/status](#patch-ordersidstatus)
5. [Tipos e Enums](#tipos-e-enums)
6. [Interfaces TypeScript](#interfaces-typescript)
7. [Máquina de estados](#máquina-de-estados)
8. [Fluxos de uso recomendados](#fluxos-de-uso-recomendados)
9. [Exemplos práticos](#exemplos-práticos)
10. [Comportamento do backend por coluna do kanban](#comportamento-do-backend-por-coluna-do-kanban)
11. [Notas de implementação para o frontend](#notas-de-implementação-para-o-frontend)
12. [Gaps abertos que afetam o frontend](#gaps-abertos-que-afetam-o-frontend)

---

## Visão geral

O módulo de Kanban expõe **4 endpoints REST** para gerenciar o ciclo completo de um pedido da Noite da Pizza, do cadastro até a entrega. O modelo de dados é simples:

- Um **pedido** (`Order`) tem um comprador, um canal de venda e uma lista de itens.
- Cada **item** (`OrderItem`) representa um sabor de pizza com quantidade e tipo de entrega.
- O **status** do pedido avança em sequência linear: `pending_payment → paid → in_production → delivered`.
- O backend enforça todas as regras de transição — o frontend nunca precisa validar se um avanço de status é permitido.

### Mapeamento colunas kanban ↔ status backend

| Coluna no Kanban | Status no Backend |
|---|---|
| Esperando Pagamento | `pending_payment` |
| Pagamento Realizado | `paid` |
| Em Produção | `in_production` |
| Entregue | `delivered` |

---

## Autenticação

Esta versão não requer autenticação. Todos os endpoints são públicos.

---

## Formato de erro padrão

Todos os erros retornam o mesmo envelope JSON, independente do status HTTP:

```json
{
  "error": {
    "code": "CODIGO_DO_ERRO",
    "message": "Descrição legível do erro",
    "details": null
  }
}
```

O campo `details` é `null` por padrão. Exceção: erros `VALIDATION_FAILED` retornam um array com cada campo que falhou:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "body.buyerName", "message": "Nome é obrigatório" },
      { "field": "body.items", "message": "Pedido deve ter ao menos um item" }
    ]
  }
}
```

### Catálogo completo de códigos de erro

| `error.code` | Status HTTP | Descrição |
|---|---|---|
| `VALIDATION_FAILED` | 400 | Um ou mais campos falharam na validação Zod |
| `ORDER_NOT_FOUND` | 404 | Pedido não encontrado pelo ID informado |
| `INVALID_STATUS_TRANSITION` | 409 | Tentativa de avançar para um status que não é o próximo na sequência |
| `ALREADY_DELIVERED` | 409 | Tentativa de avançar um pedido que já está em `delivered` |
| `INTERNAL_ERROR` | 500 | Erro interno inesperado no servidor |

---

## Endpoints

---

### `POST /orders`

Cria um novo pedido. Todo pedido inicia com `status: "pending_payment"`, aparecendo na coluna **Esperando Pagamento** do kanban.

O número do pedido (`orderNumber`) é gerado automaticamente pelo backend — sequencial, único e inteiro positivo. O frontend deve exibir esse número ao operador assim que receber o `201`.

#### Request

```
POST /orders
Content-Type: application/json
```

**Body**

| Campo | Tipo | Obrigatório | Validação | Descrição |
|---|---|---|---|---|
| `buyerName` | `string` | Sim | mínimo 1 char, máximo 100 chars; espaços nas bordas são removidos automaticamente pelo backend | Nome completo do comprador |
| `buyerPhone` | `string` | Sim | apenas dígitos `[0-9]`, 10 ou 11 caracteres | Telefone ou WhatsApp sem formatação |
| `channel` | `"pre_sale" \| "on_site"` | Sim | deve ser um dos dois valores exatos | Canal de venda |
| `items` | `array` | Sim | mínimo 1 item no array | Lista de pizzas do pedido |
| `items[].flavorId` | `string` | Sim | mínimo 1 char | ID do sabor no catálogo de pizzas |
| `items[].flavorName` | `string` | Sim | mínimo 1 char | Nome do sabor — armazenado junto ao item para histórico, mesmo que o catálogo mude |
| `items[].quantity` | `number` | Sim | inteiro, mínimo 1, máximo 10 | Quantidade de pizzas desse sabor |
| `items[].deliveryType` | `"raw_to_go" \| "baked_to_go" \| "eat_here"` | Sim | deve ser um dos três valores exatos | Tipo de entrega da pizza |

**Exemplo — pedido presencial com múltiplos itens:**

```json
{
  "buyerName": "Maria Oliveira",
  "buyerPhone": "11988887777",
  "channel": "on_site",
  "items": [
    {
      "flavorId": "flavor-calabresa-001",
      "flavorName": "Calabresa",
      "quantity": 1,
      "deliveryType": "eat_here"
    },
    {
      "flavorId": "flavor-frango-002",
      "flavorName": "Frango com Catupiry",
      "quantity": 2,
      "deliveryType": "raw_to_go"
    }
  ]
}
```

**Exemplo — pedido pré-venda com pizza para levar:**

```json
{
  "buyerName": "João Silva",
  "buyerPhone": "11999990000",
  "channel": "pre_sale",
  "items": [
    {
      "flavorId": "flavor-mussarela-003",
      "flavorName": "Mussarela",
      "quantity": 3,
      "deliveryType": "baked_to_go"
    }
  ]
}
```

#### Response de sucesso

**Status:** `201 Created`

O objeto completo do pedido criado, com `status: "pending_payment"` e `orderNumber` gerado pelo backend.

```json
{
  "id": "clxxx123abc456def",
  "orderNumber": 47,
  "buyerName": "Maria Oliveira",
  "buyerPhone": "11988887777",
  "channel": "on_site",
  "status": "pending_payment",
  "items": [
    {
      "id": "clyyy789def012ghi",
      "orderId": "clxxx123abc456def",
      "flavorId": "flavor-calabresa-001",
      "flavorName": "Calabresa",
      "quantity": 1,
      "deliveryType": "eat_here"
    },
    {
      "id": "clzzz345ghi678jkl",
      "orderId": "clxxx123abc456def",
      "flavorId": "flavor-frango-002",
      "flavorName": "Frango com Catupiry",
      "quantity": 2,
      "deliveryType": "raw_to_go"
    }
  ],
  "createdAt": "2026-05-17T20:00:00.000Z",
  "updatedAt": "2026-05-17T20:00:00.000Z"
}
```

#### Respostas de erro

| Status HTTP | `error.code` | Quando ocorre |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Campo obrigatório ausente, tipo incorreto, `items` vazio, telefone com letras, etc. |
| 500 | `INTERNAL_ERROR` | Erro inesperado no servidor |

**Erro: campo `buyerName` ausente**
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "body.buyerName", "message": "Required" }
    ]
  }
}
```

**Erro: `items` vazio**
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "body.items", "message": "Pedido deve ter ao menos um item" }
    ]
  }
}
```

**Erro: telefone com caracteres inválidos**
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "body.buyerPhone", "message": "Telefone deve conter apenas dígitos (10 ou 11 caracteres)" }
    ]
  }
}
```

**Erro: múltiplos campos inválidos ao mesmo tempo**
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "body.buyerName", "message": "Required" },
      { "field": "body.channel", "message": "Canal inválido" },
      { "field": "body.items", "message": "Pedido deve ter ao menos um item" }
    ]
  }
}
```

---

### `GET /orders`

Retorna todos os pedidos do evento, opcionalmente filtrados por status. É o endpoint principal para montar e atualizar as colunas do kanban.

Sem o query param `status`, retorna **todos os pedidos** independente do status — ideal para carregar o kanban completo no `componentDidMount` ou equivalente. Com o param, retorna apenas os pedidos daquela coluna específica.

Os pedidos são **ordenados por `orderNumber` ascendente**.

#### Request

```
GET /orders
GET /orders?status=pending_payment
GET /orders?status=paid
GET /orders?status=in_production
GET /orders?status=delivered
GET /orders?status=not_picked_up
```

**Query params**

| Parâmetro | Tipo | Obrigatório | Default | Valores aceitos | Descrição |
|---|---|---|---|---|---|
| `status` | string (enum) | Não | — | ver [OrderStatus](#orderstatus) | Filtra pedidos por status. Omitir retorna todos |

> Enviar um valor de `status` fora do enum retorna `400 VALIDATION_FAILED`.

#### Response de sucesso

**Status:** `200 OK`

Array de pedidos. Retorna `[]` quando não há pedidos correspondentes — isso **não é erro**.

```json
[
  {
    "id": "clxxx123abc456def",
    "orderNumber": 47,
    "buyerName": "Maria Oliveira",
    "buyerPhone": "11988887777",
    "channel": "on_site",
    "status": "pending_payment",
    "items": [
      {
        "id": "clyyy789def012ghi",
        "orderId": "clxxx123abc456def",
        "flavorId": "flavor-calabresa-001",
        "flavorName": "Calabresa",
        "quantity": 1,
        "deliveryType": "eat_here"
      }
    ],
    "createdAt": "2026-05-17T20:00:00.000Z",
    "updatedAt": "2026-05-17T20:00:00.000Z"
  },
  {
    "id": "claaa111bbb222ccc",
    "orderNumber": 48,
    "buyerName": "Pedro Santos",
    "buyerPhone": "11977776666",
    "channel": "pre_sale",
    "status": "paid",
    "items": [
      {
        "id": "clddd333eee444fff",
        "orderId": "claaa111bbb222ccc",
        "flavorId": "flavor-margherita-004",
        "flavorName": "Margherita",
        "quantity": 1,
        "deliveryType": "baked_to_go"
      }
    ],
    "createdAt": "2026-05-17T19:30:00.000Z",
    "updatedAt": "2026-05-17T20:05:00.000Z"
  }
]
```

#### Respostas de erro

| Status HTTP | `error.code` | Quando ocorre |
|---|---|---|
| 400 | `VALIDATION_FAILED` | O valor do parâmetro `status` não é um dos valores do enum `OrderStatus` |
| 500 | `INTERNAL_ERROR` | Erro inesperado |

**Erro: status inválido**
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "query.status", "message": "Invalid enum value. Expected 'pending_payment' | 'paid' | 'in_production' | 'delivered' | 'not_picked_up', received 'pagando'" }
    ]
  }
}
```

---

### `GET /orders/:id`

Retorna um pedido específico pelo ID. Útil para buscar o estado atualizado de um único card após uma operação, ou para renderizar a tela de detalhe de um pedido.

#### Request

```
GET /orders/clxxx123abc456def
```

**Path params**

| Parâmetro | Tipo | Obrigatório | Validação | Descrição |
|---|---|---|---|---|
| `id` | string (CUID) | Sim | deve ser um CUID válido (formato `c[a-z0-9]{8,}`) | ID do pedido |

> Enviar um `id` com formato inválido (ex: um UUID com hífens, ou uma string curta demais) retorna `400 VALIDATION_FAILED` **antes** de consultar o banco. Isso é diferente do `404 ORDER_NOT_FOUND`, que ocorre quando o formato é válido mas o pedido não existe.

#### Response de sucesso

**Status:** `200 OK`

```json
{
  "id": "clxxx123abc456def",
  "orderNumber": 47,
  "buyerName": "Maria Oliveira",
  "buyerPhone": "11988887777",
  "channel": "on_site",
  "status": "in_production",
  "items": [
    {
      "id": "clyyy789def012ghi",
      "orderId": "clxxx123abc456def",
      "flavorId": "flavor-calabresa-001",
      "flavorName": "Calabresa",
      "quantity": 1,
      "deliveryType": "eat_here"
    },
    {
      "id": "clzzz345ghi678jkl",
      "orderId": "clxxx123abc456def",
      "flavorId": "flavor-frango-002",
      "flavorName": "Frango com Catupiry",
      "quantity": 2,
      "deliveryType": "raw_to_go"
    }
  ],
  "createdAt": "2026-05-17T20:00:00.000Z",
  "updatedAt": "2026-05-17T20:15:00.000Z"
}
```

#### Respostas de erro

| Status HTTP | `error.code` | Quando ocorre |
|---|---|---|
| 400 | `VALIDATION_FAILED` | O `id` informado não é um CUID válido |
| 404 | `ORDER_NOT_FOUND` | CUID válido, mas não existe nenhum pedido com esse ID |
| 500 | `INTERNAL_ERROR` | Erro inesperado |

**Erro: id com formato inválido (não é CUID)**
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "params.id", "message": "ID de pedido inválido" }
    ]
  }
}
```

**Erro: pedido não encontrado**
```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Pedido não encontrado",
    "details": null
  }
}
```

---

### `PATCH /orders/:id/status`

Avança o pedido para o próximo status na sequência. Corresponde ao gesto de **arrastar um card para a próxima coluna** no kanban.

O backend valida a transição. Se o status enviado não for exatamente o próximo na sequência (`pending_payment → paid → in_production → delivered`), a requisição é rejeitada com `409 INVALID_STATUS_TRANSITION`. O frontend não precisa — e não deve — replicar essa lógica.

> **Nota:** o campo `status` no body aceita apenas `"paid"`, `"in_production"` e `"delivered"` — os três únicos destinos possíveis via PATCH. O status `"pending_payment"` nunca é enviado nesse endpoint (é o status inicial, criado pelo POST). O status `"not_picked_up"` também não é aceito nesta versão.

#### Request

```
PATCH /orders/clxxx123abc456def/status
Content-Type: application/json
```

**Path params**

| Parâmetro | Tipo | Obrigatório | Validação | Descrição |
|---|---|---|---|---|
| `id` | string (CUID) | Sim | deve ser um CUID válido | ID do pedido a avançar |

**Body**

| Campo | Tipo | Obrigatório | Valores aceitos | Descrição |
|---|---|---|---|---|
| `status` | string (enum) | Sim | `"paid"`, `"in_production"`, `"delivered"` | Status de destino — deve ser o próximo na sequência do pedido |

**Exemplo — mover da coluna "Esperando Pagamento" para "Pagamento Realizado":**
```json
{ "status": "paid" }
```

**Exemplo — mover de "Pagamento Realizado" para "Em Produção":**
```json
{ "status": "in_production" }
```

**Exemplo — mover de "Em Produção" para "Entregue":**
```json
{ "status": "delivered" }
```

#### Response de sucesso

**Status:** `200 OK`

Retorna o pedido completo com o `status` e `updatedAt` atualizados.

```json
{
  "id": "clxxx123abc456def",
  "orderNumber": 47,
  "buyerName": "Maria Oliveira",
  "buyerPhone": "11988887777",
  "channel": "on_site",
  "status": "paid",
  "items": [
    {
      "id": "clyyy789def012ghi",
      "orderId": "clxxx123abc456def",
      "flavorId": "flavor-calabresa-001",
      "flavorName": "Calabresa",
      "quantity": 1,
      "deliveryType": "eat_here"
    }
  ],
  "createdAt": "2026-05-17T20:00:00.000Z",
  "updatedAt": "2026-05-17T20:10:00.000Z"
}
```

#### Respostas de erro

| Status HTTP | `error.code` | Quando ocorre |
|---|---|---|
| 400 | `VALIDATION_FAILED` | `id` não é CUID válido, ou `status` não é um dos três valores aceitos |
| 404 | `ORDER_NOT_FOUND` | ID válido, mas pedido não existe |
| 409 | `ALREADY_DELIVERED` | Pedido já está em `delivered` — estado terminal, sem transição possível |
| 409 | `INVALID_STATUS_TRANSITION` | O `status` enviado não é o próximo na sequência (ex: tentar ir de `paid` para `delivered` sem passar por `in_production`) |
| 500 | `INTERNAL_ERROR` | Erro inesperado |

**Erro: tentativa de pular etapa (`paid → delivered`)**
```json
{
  "error": {
    "code": "INVALID_STATUS_TRANSITION",
    "message": "Transição inválida: paid → delivered",
    "details": null
  }
}
```

**Erro: pedido já entregue**
```json
{
  "error": {
    "code": "ALREADY_DELIVERED",
    "message": "Pedido já foi entregue",
    "details": null
  }
}
```

**Erro: status inválido no body**
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "body.status", "message": "Status inválido" }
    ]
  }
}
```

---

## Tipos e Enums

### `OrderStatus`

Todos os valores possíveis do campo `status` em um pedido:

| Valor | Coluna no Kanban | Via `POST /orders` | Via `PATCH /:id/status` | Descrição |
|---|---|---|---|---|
| `pending_payment` | Esperando Pagamento | Sempre (status inicial) | Não aceito | Todo pedido começa aqui |
| `paid` | Pagamento Realizado | Nunca | Aceito (de `pending_payment`) | Pagamento confirmado pelo operador |
| `in_production` | Em Produção | Nunca | Aceito (de `paid`) | Pizza no forno ou sendo embalada |
| `delivered` | Entregue | Nunca | Aceito (de `in_production`) | Pizza entregue — estado terminal |
| `not_picked_up` | — | Nunca | Não aceito nesta versão | Pedido não retirado ao fim do evento — reservado para funcionalidade futura |

### `DeliveryType`

Valores possíveis para `items[].deliveryType`:

| Valor | Descrição | Indicador visual sugerido |
|---|---|---|
| `raw_to_go` | Pizza crua para levar e assar em casa | 🔴 Cru para levar |
| `baked_to_go` | Pizza assada embalada para levar | 🟡 Assado para levar |
| `eat_here` | Pizza assada para consumir no local | 🟢 Comer aqui |

### `Channel`

Valores possíveis para `channel` em um pedido:

| Valor | Descrição |
|---|---|
| `pre_sale` | Pedido feito via pré-venda (Google Forms antes do evento) |
| `on_site` | Pedido feito presencialmente no dia do evento |

---

## Interfaces TypeScript

Para uso direto no frontend TypeScript/React:

```typescript
export type OrderStatus =
  | 'pending_payment'
  | 'paid'
  | 'in_production'
  | 'delivered'
  | 'not_picked_up'

export type DeliveryType = 'raw_to_go' | 'baked_to_go' | 'eat_here'

export type Channel = 'pre_sale' | 'on_site'

export interface OrderItem {
  id: string
  orderId: string
  flavorId: string
  flavorName: string
  quantity: number
  deliveryType: DeliveryType
}

export interface Order {
  id: string
  orderNumber: number
  buyerName: string
  buyerPhone: string
  channel: Channel
  status: OrderStatus
  items: OrderItem[]
  createdAt: string // ISO 8601 UTC — converter para Date no frontend
  updatedAt: string // ISO 8601 UTC — converter para Date no frontend
}

// ─── Request bodies ───────────────────────────────────────────────────────────

export interface CreateOrderItemInput {
  flavorId: string
  flavorName: string
  quantity: number
  deliveryType: DeliveryType
}

export interface CreateOrderInput {
  buyerName: string
  buyerPhone: string
  channel: Channel
  items: CreateOrderItemInput[]
}

export interface AdvanceOrderStatusInput {
  status: 'paid' | 'in_production' | 'delivered'
}

// ─── API error ────────────────────────────────────────────────────────────────

export interface ApiErrorDetail {
  field: string
  message: string
}

export interface ApiError {
  code: string
  message: string
  details: ApiErrorDetail[] | null
}

export interface ApiErrorResponse {
  error: ApiError
}
```

---

## Máquina de estados

O status de um pedido segue uma sequência linear e unidirecional. Nenhuma transição reversa é possível via API.

```
   POST /orders
        │
        ▼
 ┌──────────────────┐
 │ pending_payment  │  ← Esperando Pagamento
 └──────────────────┘
        │
        │  PATCH { status: "paid" }
        ▼
 ┌──────────────────┐
 │      paid        │  ← Pagamento Realizado
 └──────────────────┘
        │
        │  PATCH { status: "in_production" }
        ▼
 ┌──────────────────┐
 │  in_production   │  ← Em Produção
 └──────────────────┘
        │
        │  PATCH { status: "delivered" }
        ▼
 ┌──────────────────┐
 │    delivered     │  ← Entregue  ✓  (terminal)
 └──────────────────┘
```

### Transições válidas e inválidas

| Status atual | Destino aceito | Destinos rejeitados (→ 409) |
|---|---|---|
| `pending_payment` | `paid` | `in_production`, `delivered` |
| `paid` | `in_production` | `pending_payment`, `delivered` |
| `in_production` | `delivered` | `pending_payment`, `paid` |
| `delivered` | — (nenhum) | qualquer → `ALREADY_DELIVERED` |
| `not_picked_up` | — (nenhum) | qualquer → `INVALID_STATUS_TRANSITION` |

---

## Fluxos de uso recomendados

### Fluxo 1 — Pedido presencial completo

```
1. Operador clica em "+ Novo pedido"
   → POST /orders
     body: { buyerName, buyerPhone, channel: "on_site", items: [...] }
   ← 201: { id, orderNumber: 47, status: "pending_payment", ... }
   → Card aparece na coluna "Esperando Pagamento"
   → Informar número #047 ao comprador

2. Comprador paga (PIX ou dinheiro) — operador confirma
   → PATCH /orders/:id/status
     body: { status: "paid" }
   ← 200: { status: "paid", ... }
   → Card se move para "Pagamento Realizado"

3. Operador decide enviar para o forno
   → PATCH /orders/:id/status
     body: { status: "in_production" }
   ← 200: { status: "in_production", ... }
   → Card se move para "Em Produção"

4. Pizza entregue ao comprador
   → PATCH /orders/:id/status
     body: { status: "delivered" }
   ← 200: { status: "delivered", ... }
   → Card se move para "Entregue"
```

### Fluxo 2 — Pedido pré-venda (PIX já confirmado)

```
1. Responsável cadastra pedido da pré-venda com comprovante já validado
   → POST /orders
     body: { channel: "pre_sale", ... }
   ← 201: { status: "pending_payment" }
   → Card aparece em "Esperando Pagamento"

2. Responsável confirma o comprovante de PIX
   → PATCH /orders/:id/status
     body: { status: "paid" }
   ← 200: { status: "paid" }
   → Card vai para "Pagamento Realizado" — fica aguardando o comprador chegar

3. Comprador chega → operador identifica pelo número ou nome
   → PATCH /orders/:id/status
     body: { status: "in_production" }
   ← 200: { status: "in_production" }

4. Pizza entregue
   → PATCH /orders/:id/status
     body: { status: "delivered" }
   ← 200: { status: "delivered" }
```

### Fluxo 3 — Carregar o kanban ao abrir a página

```
→ GET /orders
← 200: [ array com todos os pedidos ]

// Distribuir por coluna no frontend
const kanbanColumns = {
  pending_payment: orders.filter(o => o.status === 'pending_payment'),
  paid:            orders.filter(o => o.status === 'paid'),
  in_production:   orders.filter(o => o.status === 'in_production'),
  delivered:       orders.filter(o => o.status === 'delivered'),
}
```

### Fluxo 4 — Manter o kanban atualizado (polling)

O backend não emite eventos em tempo real. Com múltiplos operadores simultâneos, o frontend deve fazer polling para refletir mudanças de outros operadores:

```typescript
// Exemplo: polling a cada 5 segundos
useEffect(() => {
  const interval = setInterval(async () => {
    const orders = await fetchOrders()
    setOrders(orders)
  }, 5000)
  return () => clearInterval(interval)
}, [])
```

---

## Exemplos práticos

### Usando `fetch` (JavaScript/TypeScript)

#### Criar pedido

```typescript
async function createOrder(input: CreateOrderInput): Promise<Order> {
  const res = await fetch('/orders', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  })

  if (!res.ok) {
    const err: ApiErrorResponse = await res.json()
    throw new Error(err.error.message)
  }

  return res.json()
}
```

#### Listar todos os pedidos

```typescript
async function listOrders(status?: OrderStatus): Promise<Order[]> {
  const url = status ? `/orders?status=${status}` : '/orders'
  const res = await fetch(url)

  if (!res.ok) {
    const err: ApiErrorResponse = await res.json()
    throw new Error(err.error.message)
  }

  return res.json()
}
```

#### Avançar status

```typescript
async function advanceStatus(
  orderId: string,
  newStatus: AdvanceOrderStatusInput['status']
): Promise<Order> {
  const res = await fetch(`/orders/${orderId}/status`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ status: newStatus }),
  })

  if (!res.ok) {
    const err: ApiErrorResponse = await res.json()
    // Código específico permite feedback diferenciado ao usuário
    if (err.error.code === 'ALREADY_DELIVERED') {
      throw new Error('Este pedido já foi entregue.')
    }
    if (err.error.code === 'INVALID_STATUS_TRANSITION') {
      throw new Error('Movimento inválido — recarregue o kanban.')
    }
    throw new Error(err.error.message)
  }

  return res.json()
}
```

### Usando `curl`

#### Criar pedido

```bash
curl -X POST http://localhost:3000/orders \
  -H "Content-Type: application/json" \
  -d '{
    "buyerName": "Maria Oliveira",
    "buyerPhone": "11988887777",
    "channel": "on_site",
    "items": [
      {
        "flavorId": "flavor-calabresa",
        "flavorName": "Calabresa",
        "quantity": 1,
        "deliveryType": "eat_here"
      }
    ]
  }'
```

#### Listar pedidos pendentes

```bash
curl http://localhost:3000/orders?status=pending_payment
```

#### Avançar pedido para "paid"

```bash
curl -X PATCH http://localhost:3000/orders/clxxx123abc456def/status \
  -H "Content-Type: application/json" \
  -d '{ "status": "paid" }'
```

#### Buscar pedido por ID

```bash
curl http://localhost:3000/orders/clxxx123abc456def
```

---

## Comportamento do backend por coluna do kanban

Esta seção descreve o que o backend garante para cada coluna, facilitando a implementação do drag and drop.

### Coluna: Esperando Pagamento (`pending_payment`)

- **Todos os pedidos novos** entram aqui automaticamente ao serem criados via `POST /orders`
- O botão "+ Novo pedido" deve chamar `POST /orders`
- **Mover para a próxima coluna:** `PATCH { status: "paid" }`
- **Mover para qualquer outra coluna:** rejeitado com `409 INVALID_STATUS_TRANSITION`

### Coluna: Pagamento Realizado (`paid`)

- Pedidos chegam aqui após `PATCH { status: "paid" }`
- Pedidos de pré-venda com PIX confirmado são movidos manualmente para cá pelo operador
- **Mover para a próxima coluna:** `PATCH { status: "in_production" }`
- **Mover para qualquer outra coluna:** rejeitado com `409 INVALID_STATUS_TRANSITION`

### Coluna: Em Produção (`in_production`)

- Pedidos chegam aqui após `PATCH { status: "in_production" }`
- **Mover para a próxima coluna:** `PATCH { status: "delivered" }`
- **Mover para qualquer outra coluna:** rejeitado com `409 INVALID_STATUS_TRANSITION`

### Coluna: Entregue (`delivered`)

- Pedidos chegam aqui após `PATCH { status: "delivered" }`
- **Estado terminal** — nenhuma transição possível a partir daqui
- Qualquer tentativa de mover um card nessa coluna retorna `409 ALREADY_DELIVERED`
- O frontend deve desabilitar o drag and drop para cards nessa coluna

---

## Notas de implementação para o frontend

### IDs e identificadores

- **`id`** é uma string no formato CUID (ex: `clxxx123abc456def`). Use sempre o `id` para fazer chamadas à API.
- **`orderNumber`** é um inteiro positivo sequencial. Use-o para exibir ao usuário (ex: `#047`) e para referência verbal no balcão. Nunca use `orderNumber` como parâmetro de rota — a API só aceita `id`.

### Datas

- `createdAt` e `updatedAt` estão em formato **ISO 8601 UTC** (ex: `"2026-05-17T20:00:00.000Z"`).
- Converta para o fuso local do usuário ao exibir. Em JavaScript: `new Date(order.createdAt).toLocaleString('pt-BR')`.

### Validação de formulário

- O backend retorna **todos os erros de validação ao mesmo tempo** no array `details` — não para no primeiro erro.
- Use o campo `field` para mapear cada erro ao input correspondente (ex: `"body.buyerPhone"` → campo telefone no formulário).
- O campo `buyerName` tem espaços nas bordas removidos automaticamente pelo backend — o nome armazenado pode diferir do digitado se havia espaços.

### Sincronização entre operadores

- Esta versão **não tem WebSocket nem Server-Sent Events**.
- Para múltiplos operadores simultâneos, implemente **polling em `GET /orders`** com intervalo de 5–10 segundos.
- Ao receber `409 INVALID_STATUS_TRANSITION` durante um drag, significa que outro operador já moveu o card. O frontend deve buscar o estado atual do pedido (`GET /orders/:id`) e atualizar a UI antes de mostrar qualquer mensagem ao usuário.

### Drag and drop

- O frontend deve chamar `PATCH /orders/:id/status` apenas quando o card for solto na coluna de destino (no `onDrop`), não durante o arraste.
- Se o PATCH retornar erro, reverta o card para a posição original.
- Cards com `status: "delivered"` devem ter drag desabilitado — o backend rejeitará com `ALREADY_DELIVERED` de qualquer forma.

### Busca e filtro

- Não há endpoint de busca por texto. Para filtro por nome ou número de pedido, filtre o array localmente no frontend após `GET /orders`.
- O `GET /orders?status=X` é útil para carregar uma coluna específica, mas para o kanban completo, prefira `GET /orders` sem parâmetro para buscar tudo de uma vez.

### `not_picked_up`

- O status `not_picked_up` **não pode ser definido** via `PATCH /orders/:id/status` nesta versão.
- Está reservado para uma funcionalidade futura de "encerramento de evento".
- Pode aparecer em `GET /orders` se um pedido for marcado manualmente no banco, mas não há coluna no kanban para ele.

---

## Gaps abertos que afetam o frontend

Estes itens constam como `[A DEFINIR]` na SPEC do produto e **ainda não têm suporte no backend**. O frontend deve considerar esses limites ao apresentar a interface ao usuário:

| Gap | Código | Impacto prático |
|---|---|---|
| Desfazer movimento acidental | K1 | Não há endpoint de retroceder status — uma vez avançado, não é possível reverter via API |
| Conflito entre operadores simultâneos | K2 | Se dois operadores moverem o mesmo card ao mesmo tempo, o segundo movimento será rejeitado com `409 INVALID_STATUS_TRANSITION` — o frontend deve tratar isso com uma mensagem clara e recarregar o card |
| Filtro/busca no kanban | K3 | Sem endpoint de busca — o frontend deve filtrar localmente o array de `GET /orders` |
| Edição de pedido após criação | K4 | Não há `PATCH` para alterar `buyerName`, `buyerPhone`, `channel` ou `items` de um pedido existente |
| Encerramento de evento / no-shows | K5 | Sem endpoint para marcar `not_picked_up` — pedidos que ficam em "Pagamento Realizado" ao fim do evento precisam ser tratados manualmente |
| Alerta de pedido duplicado | K6 | O backend não verifica se o mesmo comprador já tem um pedido — o frontend pode implementar um aviso local baseando-se no nome |
| Comunicação do número ao comprador | K7 | O `orderNumber` é retornado no `201` — cabe ao frontend exibi-lo de forma destacada para o operador comunicar ao comprador |
| Ordenação dentro de "Em Produção" | K8 | Pedidos ordenados por `orderNumber` ascendente — sem ordenação por prioridade ou tipo de entrega nesta versão |
