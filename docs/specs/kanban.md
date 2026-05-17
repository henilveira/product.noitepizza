# SPEC: Kanban de Pedidos

> Versão: 1.0 | Data: 2026-05-17 | Status: Rascunho

---

## 1. Contexto e motivação

Conforme descrito no business-rules, o maior ponto de risco da Noite da Pizza é o dia do evento: com 200+ pedidos, 5+ voluntários operando ao mesmo tempo e nenhum padrão de gestão, pedidos se perdem, operadores não sabem o que já foi pago, o que já foi para o forno, e o que já foi entregue.

O Kanban de Pedidos resolve isso dando a todos os operadores uma **visão compartilhada e em tempo real** do estado de cada pedido — sem depender de planilha, sem comunicação verbal entre voluntários, sem anotação em papel.

O fluxo é simples e manual: o operador cria o pedido, e a partir daí move o card coluna por coluna conforme o evento avança. Cada posição no kanban representa uma resposta clara a "o que está acontecendo com esse pedido agora?"

---

## 2. Quem usa e quando

| Quem | Quando | Para quê |
|---|---|---|
| **Operador de balcão** | Quando a pessoa chega para retirar | Criar pedidos presenciais, confirmar pagamento, mover card para produção |
| **Controlador de produção** | Quando a pizza sai do forno | Mover card de "Em Produção" para "Entregue" |
| **Coordenador do evento** | Durante todo o evento | Ter visão geral de quantos pedidos estão em cada etapa |
| **Qualquer voluntário** | Em qualquer momento | Avançar o card de um pedido para a próxima etapa |

A feature é usada **exclusivamente no dia do evento**, em um notebook ou computador desktop com mouse disponível. O drag and drop é o mecanismo principal de interação.

---

## 3. O que a feature faz

O Kanban exibe todos os pedidos do evento em 4 colunas fixas, organizadas da esquerda para a direita no sentido do fluxo natural de um pedido:

```
┌──────────────────┬──────────────────┬──────────────────┬──────────────────┐
│ Esperando        │ Pagamento        │ Em Produção      │ Entregue         │
│ Pagamento        │ Realizado        │                  │                  │
│                  │                  │                  │                  │
│ [Card]           │ [Card]           │ [Card]           │ [Card]           │
│ [Card]           │ [Card]           │ [Card]           │ [Card]           │
│ [Card]           │ ...              │ ...              │ ...              │
│ ...              │                  │                  │                  │
│                  │                  │                  │                  │
│ [+ Novo pedido]  │                  │                  │                  │
└──────────────────┴──────────────────┴──────────────────┴──────────────────┘
```

### Colunas e o que representam

**1. Esperando Pagamento**
- Pedidos presenciais recém-criados, aguardando pagamento no balcão
- Pedidos da pré-venda cujo comprovante de PIX ainda não foi validado
- É a única coluna onde novos pedidos são criados

**2. Pagamento Realizado**
- Pedidos da pré-venda que já chegaram com PIX confirmado — entram aqui automaticamente assim que são importados para o sistema
- Pedidos presenciais que acabaram de pagar no balcão — o operador move para cá após confirmar o recebimento
- Pedidos aguardando a pessoa chegar para retirar ficam aqui até o operador iniciar a produção

**3. Em Produção**
- Pizza foi para o forno ou para a embalagem (no caso de pizza crua)
- Saiu daqui só quando a pizza estiver nas mãos do comprador

**4. Entregue**
- Pizza entregue ao comprador, pedido encerrado
- Card não pode ser movido a partir daqui

### O card de cada pedido

Cada card exibe, sem precisar abrir nada:

| Campo | Exemplo |
|---|---|
| **Número do pedido** (automático) | `#047` |
| **Nome do comprador** | João Silva |
| **Tipo de entrega** | 🔴 Cru para levar / 🟡 Assado para levar / 🟢 Comer aqui |
| **Itens** | 2× Frango com Catupiry, 1× Calabresa |
| **Canal** | PRÉ-VENDA ou PRESENCIAL |

O número do pedido é gerado automaticamente pelo sistema no momento da criação. O comprador deve ser informado desse número (via WhatsApp ou verbalmente) para usá-lo como referência no balcão.

### Criação de pedidos

O botão **"+ Novo pedido"** fica visível na coluna "Esperando Pagamento". Ao clicar, abre um formulário com os campos:

- Nome completo do comprador
- Telefone / WhatsApp
- Canal: Pré-venda ou Presencial
- Itens: sabor + quantidade + tipo de entrega (podendo adicionar múltiplos itens)

Ao salvar, o card aparece imediatamente na coluna "Esperando Pagamento" com número de pedido gerado.

### Movimento dos cards (drag and drop)

- O operador arrasta o card da coluna atual para a próxima coluna à direita
- **Só é possível avançar para a próxima coluna** — nenhum card pode pular etapas nem voltar para uma coluna anterior
- Qualquer voluntário logado pode mover qualquer card
- O movimento é refletido imediatamente para todos os outros operadores que estão com o kanban aberto

---

## 4. Casos de uso

**Caso 1: Pedido presencial — fluxo completo**
- Dado que: uma pessoa chega ao balcão sem pré-venda e quer comprar uma pizza
- Quando: o operador clica em "+ Novo pedido", preenche os dados e salva
- Então: o card aparece em "Esperando Pagamento" com número automático (ex: #112)
- Quando: a pessoa paga (PIX ou dinheiro) e o operador confirma
- Então: o operador arrasta o card para "Pagamento Realizado"
- Quando: o operador decide enviar para o forno
- Então: arrasta para "Em Produção"
- Quando: a pizza é entregue
- Então: o controlador de produção arrasta para "Entregue"

**Caso 2: Pedido pré-venda — pessoa chega para retirar**
- Dado que: o pedido de "Maria Oliveira #023" já está em "Pagamento Realizado" (PIX confirmado antes do evento)
- Quando: Maria chega e cita o número #023 ou diz seu nome
- Então: o operador localiza o card visualmente ou usa busca por nome/número
- Quando: o operador confirma os itens com Maria e decide produzir
- Então: arrasta o card para "Em Produção"
- Quando: a pizza é entregue
- Então: arrasta para "Entregue"

**Caso 3: Comprovante de pré-venda ainda não validado**
- Dado que: um pedido foi feito no Forms mas o comprovante ainda não foi aprovado
- Quando: esse pedido é registrado no sistema antes da validação
- Então: aparece em "Esperando Pagamento" com indicador visual de "aguardando validação"
- Quando: o responsável valida o comprovante
- Então: o card é movido para "Pagamento Realizado"

**Caso 4: Dois compradores com o mesmo nome**
- Dado que: existem dois pedidos de "Pedro Santos" no kanban
- Quando: "Pedro Santos" chega no balcão
- Então: o operador pergunta o número do pedido (#078 ou #091) e localiza o card correto sem ambiguidade

**Caso 5: Coordenador monitora o evento**
- Dado que: o coordenador quer saber como o evento está progredindo
- Quando: olha para o kanban
- Então: vê o número de cards em cada coluna (ex: "12 em produção, 47 entregues, 83 aguardando")
- Então: consegue identificar gargalos (ex: "muitos pedidos em produção — forno está lotado")

---

## 5. Comportamento por status de pedido

| Status (business-rules) | Coluna no Kanban | Observação |
|---|---|---|
| `recebido` | Esperando Pagamento | Comprovante ainda não validado; indicador visual diferenciado |
| `validado` | Pagamento Realizado | PIX confirmado; entra aqui automaticamente ao ser validado |
| `em_retirada` | — | Não tem coluna própria; está implícito no ato de o operador mover o card |
| `em_producao` | Em Produção | Operador arrastou manualmente para cá |
| `entregue` | Entregue | Card final, sem movimento possível |
| `nao_retirado` | Pagamento Realizado (ao encerrar o evento) | Pedidos que ficaram nessa coluna ao final são tratados como não retirados |

---

## 6. Casos de borda

**Card movido por engano para a próxima coluna**
O operador não pode retroceder um card. `[A DEFINIR]` Deve existir um mecanismo de desfazer (undo) disponível por alguns segundos após o movimento, ou apenas o coordenador pode retroceder manualmente?

**Dois operadores movem o mesmo card ao mesmo tempo**
O sistema deve lidar com conflito de movimento simultâneo. `[A DEFINIR]` Qual card "vence"? O último? O primeiro? Deve aparecer um aviso?

**Kanban com 200+ cards visíveis ao mesmo tempo**
Com muitos cards em uma coluna, o scroll vertical pode se tornar confuso. `[A DEFINIR]` Deve haver filtro por tipo de entrega ou busca por nome/número diretamente no kanban para localizar um card específico?

**Pedido criado com dados errados**
O operador cria um pedido com nome errado ou sabor errado. `[A DEFINIR]` É possível editar um card depois de criado? Em quais colunas a edição é permitida?

**Encerramento do evento — o que fazer com os cards restantes**
Ao final do dia, pedidos que permanecem em "Pagamento Realizado" são no-shows (regra do business-rules: dinheiro retido, pizza vai para venda avulsa). `[A DEFINIR]` O sistema deve oferecer uma ação de "encerrar evento" que arquiva automaticamente esses cards com o status `nao_retirado`?

**Operador tenta criar um pedido duplicado**
Mesma pessoa, mesmo pedido cadastrado duas vezes. `[A DEFINIR]` O sistema deve alertar quando o mesmo nome for cadastrado mais de uma vez?

---

## 7. Fora do escopo

- **Integração automática com o Google Forms**: os pedidos da pré-venda são inseridos manualmente no sistema, não importados automaticamente
- **Validação automática de PIX**: não há verificação bancária; toda confirmação de pagamento é manual
- **Histórico de movimentações do card**: quem moveu, quando e de onde — não está no escopo desta versão
- **Notificação ao comprador**: o sistema não envia mensagem para o comprador quando o pedido muda de status
- **Múltiplos eventos simultâneos**: o kanban gerencia um único evento por vez
- **Cancelamento de pedidos pelo kanban**: não há botão de cancelar nesta versão
- **Estatísticas ou relatórios**: o kanban mostra contadores por coluna, mas não gera relatórios de desempenho

---

## 8. Gaps e [A DEFINIR]

| # | Pergunta em aberto | Impacto se não resolvido |
|---|---|---|
| K1 | Existe ação de "desfazer" quando um card é movido por engano? Ou só o coordenador pode retroceder? | Operador que errar fica travado sem solução simples |
| K2 | Como resolver conflito quando dois operadores movem o mesmo card ao mesmo tempo? | Pode gerar inconsistência no estado do pedido |
| K3 | Existe filtro ou busca de card diretamente no kanban com 200+ cards visíveis? | Difícil localizar um pedido específico visualmente |
| K4 | Cards podem ser editados após criação? Em quais colunas? | Erros de cadastro ficam sem correção |
| K5 | Há uma ação de "encerrar evento" que arquiva automaticamente os no-shows? | Sem isso, o coordenador precisa tratar manualmente pedido por pedido |
| K6 | O sistema alerta para pedidos duplicados (mesmo nome cadastrado duas vezes)? | Risco de produzir a mesma pizza duas vezes |
| K7 | Como o número de pedido é comunicado ao comprador da pré-venda? (Via WhatsApp pela organização? Impresso?) | Sem o número, o benefício de resolver a homonímia é limitado |
| K8 | Dentro da coluna "Em Produção", existe alguma ordenação para o controlador de produção saber a prioridade? (Tipo de entrega? Ordem de chegada?) | Forno pode produzir na ordem errada — ex: assar pizzas para comer aqui antes das que precisam ir embora |

---

## 9. Métricas de sucesso

- **Um operador localiza e avança um pedido em menos de 20 segundos** sem precisar perguntar para outro voluntário
- **Nenhum pedido fica "perdido"** — todo card visível no kanban tem um estado claro e definitivo
- **O coordenador consegue responder "quantos pedidos faltam entregar?" em menos de 5 segundos** olhando para as colunas
- **Dois pedidos com o mesmo nome são distinguidos sem confusão** graças ao número automático
- **Ao final do evento, todos os pedidos não retirados são identificáveis** na coluna "Pagamento Realizado" sem varredura manual da planilha
