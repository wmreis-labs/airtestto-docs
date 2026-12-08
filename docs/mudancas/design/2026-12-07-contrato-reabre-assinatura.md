# Design: contrato reabre a assinatura e não duplica o evento

**Status:** vigente
**Data:** 2026-12-07
**Feature:** [airtestto #531](https://github.com/wmreis-labs/airtestto/issues/531)
**Histórias:** [airtestto #532](https://github.com/wmreis-labs/airtestto/issues/532), [airtestto #533](https://github.com/wmreis-labs/airtestto/issues/533)
**Tarefas:** [airtestto-docs #36](https://github.com/wmreis-labs/airtestto-docs/issues/36), [airtestto #534](https://github.com/wmreis-labs/airtestto/issues/534), [airtestto #535](https://github.com/wmreis-labs/airtestto/issues/535), [airtestto #536](https://github.com/wmreis-labs/airtestto/issues/536), [airtestto #537](https://github.com/wmreis-labs/airtestto/issues/537), [hostto #271](https://github.com/wmreis-labs/hostto/issues/271), [hostto #272](https://github.com/wmreis-labs/hostto/issues/272)

## Objetivo

1. O operador cancela o fluxo de assinatura no Autentique e o contrato volta para rascunho, editável, para gerar um novo envio. O id do documento cancelado e o progresso dele ficam guardados no contrato.
2. A API recusa um segundo contrato em aberto para o mesmo imóvel com datas sobrepostas.

## Fora deste desenho

- Reabrir contrato já assinado (`signed`).
- Alterar o fluxo público de prévia (Aceitar / Recusar).
- Migrar ou corrigir conflitos já existentes em produção: só listar.
- Tela do Hostto: fica no design do front quando houver; este doc descreve o serviço.

## Premissas

- Evento, para o bloqueio, é o mesmo imóvel com período de datas sobreposto, de qualquer cliente.
- Status que ocupam a data: `draft`, `confirmed_by_client`, `declined_by_client`, `sent_for_signature`, `signed`. Só `cancelled` libera.
- Assinatura parcial na reabertura exige `confirm=true` no corpo.
- O bloqueio vale daqui para frente. Conflitos já gravados só entram no script de listagem.

## Fluxo — reabrir assinatura

1. O front chama `POST /contract/{id}/reopen-signature` com o token de sessão e `x-tenant`.
2. O serviço exige `status = sent_for_signature` e `autentiqueDocumentId`. Sem isso: 409.
3. Se já houver assinatura parcial (`signedCount > 0` e menor que `requiredCount`) e o corpo não trouxer `confirm: true`: 409 pedindo confirmação.
4. O serviço apaga o documento no Autentique (`deleteDocument`). Falha no Autentique: 502 e o contrato não muda.
5. O serviço acrescenta um item em `signatureAttempts` com o id antigo, data, quem cancelou, motivo e o resumo do progresso.
6. O serviço limpa `autentiqueDocumentId` e `signingProgress` com `REMOVE`, zera o resumo de assinatura e grava `status = draft`.
7. O operador edita o contrato, manda a prévia, espera a confirmação do cliente e chama de novo `PUT /contract/{id}/send-to-signature`, que cria um documento novo no Autentique.

O botão "Cancelar este contrato" continua em `POST /contract/{id}/cancel` e deixa o contrato em `cancelled` (terminal).

## Fluxo — bloqueio por evento

1. Em `createNewContract`, em `update` que mexe em `propertyId`, `startDate` ou `endDate`, e na reabertura, o serviço consulta o `PropertyDateIndex` do imóvel.
2. Se achar outro contrato do mesmo tenant, com status em aberto e datas sobrepostas (inclusive o próprio dia), responde 409 com o id, o nome e as datas do que ocupa a data.
3. O próprio contrato em edição não se bloqueia.
4. Contra clique duplo, o create grava uma trava `LOCK#<tenant>#<propertyId>#<startDateYYYY-MM-DD>` em transação com o contrato. A trava tem TTL curto. Conflito na trava: 409.

## Contrato

### `POST /contract/{id}/reopen-signature`

```json
{ "confirm": true, "reason": "texto opcional" }
```

| Resposta | Quando |
| --- | --- |
| 200 `{ "id", "status": "draft", "signatureAttempts" }` | Reabriu |
| 400 | Id ausente ou corpo inválido |
| 404 | Contrato inexistente |
| 409 `status` | Não está em `sent_for_signature` |
| 409 `partial_signature` | Há assinatura parcial e falta `confirm: true` |
| 409 `property_conflict` | Outro contrato em aberto no imóvel/data (regra do bloqueio) |
| 502 | Autentique falhou ao apagar |

### Conflito de imóvel/data (create, update, reopen)

```json
{
  "code": "property_conflict",
  "message": "Já existe um contrato em aberto para este imóvel nestas datas.",
  "conflict": {
    "id": "<uuid>",
    "contractName": "...",
    "startDate": "2026-12-20",
    "endDate": "2026-12-21",
    "status": "draft"
  }
}
```

HTTP 409.

### `GET /contract/{id}/signatures`

Além do documento atual (`autentiqueDocumentId` / progresso), devolve:

```json
{
  "current": { "...progresso atual ou null..." },
  "attempts": [
    {
      "documentId": "<uuid-autentique>",
      "cancelledAt": "2026-12-07T18:00:00.000Z",
      "cancelledBy": "<sub>",
      "reason": "...",
      "signedCount": 1,
      "requiredCount": 2,
      "history": [ { "eventId", "type", "processedAt" } ]
    }
  ]
}
```

O histórico de cada tentativa vem da tabela de eventos do webhook, indexada por `documentId`. Sem expor payload interno.

## Dados

No item do contrato:

```json
{
  "autentiqueDocumentId": "<atual ou ausente>",
  "signingProgress": { "...atual..." },
  "signatureAttempts": [
    {
      "documentId": "<antigo>",
      "cancelledAt": "...",
      "cancelledBy": "...",
      "reason": "...",
      "signedCount": 0,
      "requiredCount": 2
    }
  ]
}
```

`signatureAttempts` só cresce. O `update` genérico não apaga atributo: a reabertura usa `UpdateExpression` com `REMOVE autentiqueDocumentId, signingProgress` e `SET` do restante.

O índice `autentiqueDocumentId-index` só aponta o documento atual. Depois da limpeza, o webhook `document.deleted` do id antigo não acha o contrato (ou acha outro, se o id for reutilizado — o Autentique não reutiliza UUID) e não cancela o rascunho. Teste obrigatório: evento atrasado com o id antigo e contrato em `draft` permanece `draft`.

Trava de criação (item separado ou SK no mesmo tenant, a critério da implementação no pacote):

- PK/SK suficientes para `TransactWrite` com o Put do contrato.
- TTL de poucos minutos.
- Conteúdo: `contractId`, `propertyId`, `startDate`, `createdAt`.

## Riscos

- Webhook atrasado de `document.deleted`: mitigado limpando `autentiqueDocumentId` antes de qualquer efeito colateral no status.
- Clique duplo no create: mitigado pela trava; update e reopen só consultam.
- Conflitos já existentes: o script de listagem (#537) não altera dado; o operador resolve caso a caso.
- Assinatura parcial apagada no Autentique: irreversível; a tela exige confirmação reforçada.
