# Design: sessão conversacional de pedido (sales)

**Status:** rascunho
**Data:** 2026-11-02
**Atualizado:** 2026-11-02 (canal web + magic link fixo)
**ADR:** [Pedido conversacional](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-11-02-pedido-conversacional-zesalgados/)
**PRD:** [Pedido conversacional](https://wmreis-labs.github.io/wmreis-docs/mudancas/prd/2026-11-02-pedido-conversacional-zesalgados/)

## Objetivo

Sessão multi-turno que, a partir de um **magic link** da pessoa, interpreta itens (com histórico), clarifica em NLP, coleta checkout e cria pedido `CREATED`. Emitir, validar e revogar o token do link.

## Fora deste desenho

UI da página Andreza (zesalgados). Chat no app. Turnos inbound/outbound no WhatsApp Cloud API. Criação automática de pessoa. Cobrança PIX na conversa.

## Fluxo

1. **Emitir / regenerar link** (PDV autenticado) → token opaco ligado a `personId` + tenant; regenerar revoga o anterior.
2. **Abrir sessão pública** com o token → valida (existe, não revogado) → `customerId` na sessão; canal `web_link`.
3. **Itens** — interpret + priors do histórico; oferta “igual ao último pedido”.
4. **Clarificar** — perguntas NLP nas linhas pendentes.
5. **Checkout** — pagamento, entrega, endereço, dia/`etaAt`, total.
6. **Confirmar** → pedido `CREATED` → sessão com `orderId`.

```mermaid
stateDiagram-v2
  [*] --> validate_token
  validate_token --> blocked: inválido/revogado
  validate_token --> items: person ok
  items --> clarify: unresolved
  items --> checkout: ready
  clarify --> items: resposta
  clarify --> checkout: resolved
  checkout --> confirm_summary
  confirm_summary --> created: sim
  confirm_summary --> checkout: ajuste
  created --> [*]
  blocked --> [*]
```

## Contrato

Prosa até OpenAPI estabilizar.

**Autenticado (PDV / operador)**

- Emitir ou obter link atual da pessoa (`personId`).
- Regenerar (revoga token antigo, devolve URL nova).

**Público (página Andreza)**

- Abrir/retomar sessão com o token do path (sem Cognito).
- Enviar turno de texto; ler estado (fase, mensagens, draft, total, `orderId`).
- Ações: `accept_last_order`, `confirm_summary`, `cancel`.

**Limites**

- Rate limit por IP e por token nas rotas públicas.
- Token: opaco, longo, **sem TTL diário**; só cai por **revogação**.

Reaproveita interpret/snapshot; create order no mesmo caminho semântico do checkout.

## Dados

- Token: tenant, `personId`, secret hash, `revokedAt`, `createdAt` (sem telefone em claro).
- Sessão: canal `web_link`, tokenId, fase, `customerId`, snapshot, draft checkout, `orderId`.

## Riscos

Link fixo vazado = impersonação até revogar. Enumeração de tokens — entropia alta + rate limit. Total desatualizado entre interpret e confirm — recalcular no resumo.
