# Regras de Negócio — Noite da Pizza

> Documento fundacional do produto. Descreve o problema, a solução, o perfil do cliente e todas as regras que governam o funcionamento da ferramenta.
>
> **Gaps em aberto** estão marcados como `[A DEFINIR]` ao longo do documento.

---

## 1. O que é a ferramenta

A **Noite da Pizza** é uma ferramenta web de gestão de pedidos para eventos anuais de arrecadação que envolvem venda e retirada de pizzas. Ela substitui o uso de planilhas compartilhadas (Google Sheets) por um sistema centralizado, com interface guiada e voltada para operadores sem experiência técnica.

A ferramenta cobre dois momentos distintos do evento:

1. **Pré-evento**: importação e validação dos pedidos feitos antecipadamente
2. **Dia do evento**: gestão da retirada, cobrança, produção e entrega

---

## 2. Qual problema resolve

Eventos de arrecadação com venda de pizzas costumam usar planilhas como único instrumento de gestão. Com 200 ou mais pedidos, vários operadores editando ao mesmo tempo e voluntários sem treinamento, o resultado é:

- Pedidos perdidos ou duplicados
- Confusão sobre quem já pagou ou já retirou
- Falta de visibilidade do status de produção
- Decisões inconsistentes entre operadores ("esse pedido você sabe se foi pago?")
- Experiência ruim para quem foi retirar e encontra desorganização

O ponto de maior risco é o momento da retirada: a pessoa chega, o operador tenta encontrar o nome na planilha, não sabe se o pagamento foi confirmado, não sabe se a pizza já foi para o forno — e o pedido se perde no meio.

---

## 3. Proposta de solução

Substituir a planilha por um sistema com:

- **Busca rápida por nome** para localizar qualquer pedido em menos de 3 segundos
- **Status claro e visual** para cada pedido (cores, ícones, progresso)
- **Fluxo guiado** no momento da retirada: o sistema diz o que o operador precisa fazer a seguir
- **Confirmação de pagamento** integrada ao fluxo (PIX ou dinheiro na hora)
- **Registro de pedidos presenciais** direto no sistema, sem planilha paralela
- **Visão consolidada** para o coordenador do evento em tempo real

---

## 4. Quem é o ICP

**Organizadores de eventos de arrecadação** que fazem vendas antecipadas com retirada no dia — em contextos religiosos, comunitários, escolares ou associativos.

### Perfil detalhado

| Atributo | Descrição |
|---|---|
| **Função** | Coordenador ou responsável pelo evento |
| **Contexto** | Igreja, paróquia, escola, associação de bairro, grupo comunitário |
| **Frequência do evento** | Anual ou semestral |
| **Volume** | 100 a 500 pedidos por edição |
| **Equipe operacional** | 3 a 10 voluntários, geralmente sem experiência com sistemas |
| **Ferramentas atuais** | Google Forms + Google Sheets + WhatsApp |
| **Dor principal** | Perda de controle no dia do evento |
| **Habilidade técnica** | Baixa a média — usa smartphone e Google, mas não sistemas complexos |

---

## 5. Proposta de valor para o ICP

> "Chega de pedido perdido. Com a Noite da Pizza, qualquer voluntário consegue encontrar, confirmar e entregar um pedido em menos de um minuto."

- **Confiança no dia do evento**: o sistema guia cada passo, sem depender de memória ou improvisação
- **Zero pedido perdido**: todos os pedidos — pré-venda e presencial — ficam em um lugar só
- **Visibilidade em tempo real**: o coordenador sabe quantos pedidos foram retirados, quantos ainda faltam, e o que está no forno
- **Fácil de usar**: interface feita para voluntários, não para analistas
- **Reutilizável**: o sistema se adapta a cada edição do evento com novo cardápio e nova rodada de pedidos

---

## 6. Canais de venda

A ferramenta suporta dois canais de venda que coexistem em toda edição do evento.

### 6.1 Pré-venda (Google Forms)

Pedidos feitos **antes do evento**, com pagamento antecipado via PIX.

**Fluxo:**
1. Comprador preenche o Google Forms com nome, contato, sabores, quantidades e tipo de entrega
2. Realiza o pagamento via PIX
3. Envia o comprovante (print/screenshot) para um canal definido pela organização (WhatsApp, e-mail, etc.)
4. Um responsável valida o comprovante manualmente e confirma o pedido no sistema
5. Pedido fica com status **Validado / Aguardando retirada** até o dia do evento

**Dados obrigatórios coletados no Forms:**
- Nome completo do comprador
- Contato (telefone ou WhatsApp)
- Itens do pedido (sabor, quantidade, tipo de entrega — ver seção 9)
- Confirmação de envio do comprovante

### 6.2 Venda presencial (dia do evento)

Pedidos feitos **no dia do evento**, por pessoas que chegam sem pré-venda.

**Fluxo:**
1. Comprador chega ao balcão e informa o que quer
2. Operador cadastra o pedido diretamente no sistema
3. Pagamento é feito na hora (PIX ou dinheiro)
4. Operador confirma o pagamento e o pedido entra diretamente na fila de produção

---

## 7. Fluxo de status de um pedido

Todo pedido passa por um ciclo de estados. O sistema deve sempre mostrar em qual estado cada pedido está.

```
[PRÉ-VENDA]

  Forms enviado
       │
       ▼
  RECEBIDO
  (aguardando validação do comprovante)
       │
       │ operador valida o PIX
       ▼
  VALIDADO
  (aguardando retirada no evento)
       │
       │ pessoa chega para retirar
       ▼
  EM RETIRADA
  (operador verifica pagamento)
       │
       ├─ já pago (PIX confirmado) ──────────┐
       │                                      │
       └─ não pago → cobra na hora ───────────┤
                    (PIX ou dinheiro)         │
                                              ▼
                                       PAGO / EM PRODUÇÃO
                                       (pedido vai para o forno)
                                              │
                                              │ pizza pronta
                                              ▼
                                          ENTREGUE

[VENDA PRESENCIAL]

  Operador cadastra + recebe pagamento
               │
               ▼
          PAGO / EM PRODUÇÃO  →  ENTREGUE
```

### Estados possíveis

| Estado | Descrição |
|---|---|
| `recebido` | Pedido chegou pelo Forms, comprovante ainda não validado |
| `validado` | Comprovante aprovado, pedido aguarda o dia do evento |
| `em_retirada` | Pessoa chegou ao balcão, operador está processando |
| `em_producao` | Pagamento confirmado, pizza foi para o forno ou embalagem |
| `entregue` | Pizza entregue ao comprador, pedido encerrado |
| `nao_retirado` | Evento encerrou e o pedido não foi retirado (ver seção 12) |

---

## 8. Tipos de entrega

Cada pizza dentro de um pedido tem um tipo de entrega definido no momento do pedido. Os três tipos são:

| Tipo | Descrição |
|---|---|
| `cru_para_levar` | Pizza crua, embalada para o comprador levar e assar em casa |
| `assado_para_levar` | Pizza assada no evento, embalada para levar |
| `assado_para_comer` | Pizza assada no evento, consumida no local |

> Um pedido pode misturar tipos de entrega. Por exemplo: 1 pizza crua para levar + 1 pizza assada para comer no local.

---

## 9. Composição de um pedido

Um pedido é composto por **um ou mais itens**. Cada item representa uma pizza específica.

### Estrutura de um item

| Campo | Descrição |
|---|---|
| Sabor | Um dos sabores do cardápio da edição atual |
| Quantidade | Número de pizzas desse sabor e tipo |
| Tipo de entrega | `cru_para_levar`, `assado_para_levar` ou `assado_para_comer` |

### Cardápio

O cardápio (lista de sabores disponíveis) é **fixo por edição** do evento. Os sabores são definidos pela organização antes da abertura da pré-venda e não mudam durante a edição.

A cada nova edição do evento, o cardápio pode ser atualizado.

`[A DEFINIR]` Existe limite de quantidade por sabor (controle de estoque)? Se sim, como isso é gerenciado?

---

## 10. Pagamento

### Pré-venda
- Método: **PIX**
- Momento: antes do evento, após preencher o Forms
- Validação: **manual** — um responsável confere o comprovante enviado e marca o pedido como pago no sistema
- `[A DEFINIR]` Qual o prazo máximo para validação do comprovante após o envio?

### Presencial / não pago na retirada
- Método: **PIX ou dinheiro**
- Momento: no balcão, no dia do evento
- Validação: operador confirma o recebimento manualmente no sistema

### Sem validação automática
Não há integração com API bancária. Toda confirmação de pagamento é feita por um operador humano.

---

## 11. Identificação e busca de pedidos

No dia do evento, operadores localizam pedidos pelo **nome completo do comprador**.

O sistema deve oferecer busca por nome com resultados em tempo real (busca parcial/fuzzy aceita).

`[A DEFINIR]` O que fazer em caso de homonímia (dois compradores com o mesmo nome)? Avaliar adicionar campo de contato (telefone) como desambiguador secundário.

`[A DEFINIR]` Avaliar criação de número de protocolo único por pedido para facilitar identificação futura.

---

## 12. Regra de no-show (pedido não retirado)

Quando o evento encerra e um pedido pré-pago não foi retirado:

- O **dinheiro é retido** pela organização (sem reembolso)
- A pizza entra no **estoque de venda presencial avulsa** — pode ser vendida no local para quem ainda estiver no evento

O sistema deve permitir que o coordenador marque um pedido como `nao_retirado` ao final do evento, registrando o motivo.

---

## 13. Operadores e papéis

### Escala
- **200+ pedidos** por edição
- **5+ operadores** simultâneos no dia do evento
- **1 dia** de evento, sem horário definido de retirada (fluxo livre)

### Perfil dos operadores
Voluntários da organização, sem experiência técnica prévia com sistemas de gestão. A interface deve ser **autoexplicativa**: o operador não pode depender de treinamento formal para executar o fluxo básico.

### Papéis `[A DEFINIR]`

Ainda não foi definido se haverá papéis distintos com permissões diferentes. Possíveis papéis a considerar:

| Papel | Responsabilidade |
|---|---|
| Coordenador | Visão geral, configuração do evento, validação de comprovantes |
| Operador de balcão | Busca de pedidos, confirmação de pagamento, registro de presenciais |
| Controlador de produção | Atualização de status (em produção → entregue) |

---

## 14. Gaps em aberto

Lista consolidada de pontos que ainda precisam de decisão antes ou durante o desenvolvimento.

| # | Tema | Descrição |
|---|---|---|
| G1 | Fila de produção | Como priorizar pedidos no forno? Por ordem de chegada? Por tipo de entrega? |
| G2 | Homonímia | O que fazer quando dois compradores têm o mesmo nome? |
| G3 | Número de protocolo | Avaliar adicionar identificador único por pedido além do nome |
| G4 | Cancelamento | Há fluxo de cancelamento de pedido antes do evento? |
| G5 | Reembolso | Existe política de devolução de pagamento? Em que circunstâncias? |
| G6 | Prazo de validação | Em quanto tempo o comprovante deve ser validado após envio? |
| G7 | Estoque por sabor | Existe limite de quantidade por sabor? Como controlar? |
| G8 | Perfis de acesso | Todos os operadores têm o mesmo acesso ou há papéis diferenciados? |
| G9 | Notificações | O comprador recebe alguma confirmação quando o pedido é validado? |

---

*Última atualização: 2026-05-17*
*Próxima revisão recomendada: antes da abertura da pré-venda da próxima edição*
