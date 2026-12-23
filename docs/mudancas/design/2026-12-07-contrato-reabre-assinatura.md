# Design: contrato reabre a assinatura e não duplica o evento

**Status:** vigente
**Data:** 2026-12-07, atualizado em 2026-12-19 com um contrato por reserva e em 2026-12-23 com o encerramento de contrato assinado
**Feature:** [airtestto #531](https://github.com/wmreis-labs/airtestto/issues/531)
**Histórias:** [airtestto #532](https://github.com/wmreis-labs/airtestto/issues/532), [airtestto #533](https://github.com/wmreis-labs/airtestto/issues/533)
**Tarefas:** [airtestto-docs #36](https://github.com/wmreis-labs/airtestto-docs/issues/36), [airtestto #534](https://github.com/wmreis-labs/airtestto/issues/534), [airtestto #535](https://github.com/wmreis-labs/airtestto/issues/535), [airtestto #536](https://github.com/wmreis-labs/airtestto/issues/536), [airtestto #537](https://github.com/wmreis-labs/airtestto/issues/537), [hostto #271](https://github.com/wmreis-labs/hostto/issues/271), [hostto #272](https://github.com/wmreis-labs/hostto/issues/272)
**Um contrato por reserva:** feature [airtestto #624](https://github.com/wmreis-labs/airtestto/issues/624), histórias [#625](https://github.com/wmreis-labs/airtestto/issues/625), [#626](https://github.com/wmreis-labs/airtestto/issues/626) e [#627](https://github.com/wmreis-labs/airtestto/issues/627), tarefas [airtestto #622](https://github.com/wmreis-labs/airtestto/issues/622), [#628](https://github.com/wmreis-labs/airtestto/issues/628), [#629](https://github.com/wmreis-labs/airtestto/issues/629), [#630](https://github.com/wmreis-labs/airtestto/issues/630) e [airtestto-docs #55](https://github.com/wmreis-labs/airtestto-docs/issues/55)
**Encerrar contrato assinado:** feature [airtestto #677](https://github.com/wmreis-labs/airtestto/issues/677), história [#678](https://github.com/wmreis-labs/airtestto/issues/678), tarefas [airtestto #679](https://github.com/wmreis-labs/airtestto/issues/679) e [airtestto-docs #61](https://github.com/wmreis-labs/airtestto-docs/issues/61)

## Objetivo

1. O operador cancela o fluxo de assinatura no Autentique e o contrato volta para rascunho, editável, para gerar um novo envio. O id do documento cancelado e o progresso dele ficam guardados no contrato.
2. A API recusa um segundo contrato em aberto para o mesmo imóvel com datas sobrepostas.
3. O contrato pertence a uma reserva só, e a reserva a um contrato em aberto só. O vínculo fica gravado nos dois lados.
4. Cancelar a reserva resolve o contrato dela: cancela o que não foi assinado e manda o assinado para revisão.
5. O operador encerra um contrato assinado, com motivo, e libera a data. O documento assinado continua no Autentique.

## Fora deste desenho

- Reabrir ou editar contrato já assinado (`signed`). Para trocar a data, o contrato é encerrado e outro é gerado e assinado.
- Alterar o fluxo público de prévia (Aceitar / Recusar).
- Migrar ou corrigir conflitos já existentes em produção: só listar.
- Tela do Hostto: fica no design do front quando houver; este doc descreve o serviço.

## Premissas

- Evento, para o bloqueio, é o mesmo imóvel com período de datas sobreposto, de qualquer cliente.
- Status que ocupam a data: `draft`, `confirmed_by_client`, `sent_for_signature`, `signed`. `cancelled` e `declined_by_client` liberam (#627). Voltar um contrato recusado para um status em aberto, por `update` ou pelo envio para assinatura, passa de novo pelo bloqueio.
- Contrato assinado nunca é cancelado automaticamente: apagar o documento assinado no Autentique não tem volta.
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

## Fluxo — contrato pertence a uma reserva

1. O front gera o contrato a partir da reserva e manda `eventId` no `POST /contract`.
2. O serviço confere a reserva: do mesmo tenant, ativa (`RESERVA` ou `PRE_RESERVA`, não cancelada), do mesmo imóvel e com período sobreposto ao do contrato.
3. Se a reserva já aponta para um contrato em aberto: 409 `reservation_has_contract` com o id dele. O front oferece abrir esse contrato. Contrato cancelado ou recusado na reserva pode ser trocado.
4. O serviço grava numa só `TransactWrite` a trava do imóvel, o contrato com `eventId` e `contractId` na reserva, com a condição de que a reserva ainda tenha o mesmo `contractId` lido no passo 3. Se outra requisição vinculou antes: 409 `reservation_has_contract`.
5. Sem `eventId`, a criação segue o caminho anterior, sem vínculo. O Hostto passa a sempre mandar a reserva.
6. Vincular um contrato existente usa a rota do painel (`?operation=link-contract` na reserva). Ela recusa contrato ligado a outra reserva ativa, grava `eventId` no contrato e tira o `eventId` do contrato que saiu da reserva.
7. Contratos antigos recebem `eventId` pelo script `vincular-reserva-contrato.ts` quando uma reserva só aponta para eles. Mais de uma reserva para o mesmo contrato é só listada.

## Fluxo — reserva cancelada

Quando a reserva passa para `cancelled` e tem `contractId`, o serviço de calendário trata o contrato:

| Status do contrato | O que acontece |
| --- | --- |
| `draft`, `confirmed_by_client`, `declined_by_client` | Contrato `cancelled`, `cancelReason = reservation_cancelled` |
| `sent_for_signature` | Apaga o documento pendente no Autentique e cancela. Falha no Autentique: o contrato fica como está e ganha `reviewReason` |
| `signed` | Não cancela nem apaga. Ganha `reviewReason = reservation_cancelled` |
| `cancelled` ou sem contrato | Nada |

Cada escrita no contrato tem a condição de que o status ainda seja o lido. Falha no contrato não desfaz o cancelamento da reserva: fica no log e a reserva aparece no painel. O painel de pendências passa a incluir reserva cancelada com contrato em aberto, em revisão, com o aviso "Reserva cancelada com contrato assinado" ou "Reserva cancelada com contrato em aberto". O script `contrato-de-reserva-cancelada.ts` aplica a mesma regra às reservas já canceladas: simula por padrão e grava só com `--apply`.

## Fluxo — encerrar contrato assinado

Serve para troca de data, desistência do cliente ou outro motivo depois da assinatura.

1. O front chama `POST /contract/{id}/close` com o motivo. A empresa vem da sessão.
2. O serviço exige `status = signed`. Outro status: 409.
3. O serviço grava `status = cancelled`, o motivo em `cancelReason` e `statusReason`, `cancelledAt` e `cancelledBy`, e remove `reviewReason` e `reviewDetail`. A escrita tem a condição de que o status ainda seja `signed`.
4. O Autentique não é chamado, e a função não recebe o segredo dele. O documento assinado e o `autentiqueDocumentId` ficam como histórico.
5. A data fica livre para outro contrato, e a reserva que apontava para o contrato encerrado aceita um contrato novo, que precisa de nova assinatura.

A reserva não muda. Não há rota para desfazer. `POST /contract/{id}/cancel` continua apagando o documento no Autentique e a tela só o oferece antes da assinatura.

## Fluxo — cancelar contrato duplicado

Para limpar duplicados antigos (#622), `cancelAsDuplicate` cancela um contrato em aberto indicando o contrato que fica. Exige os dois do mesmo tenant e imóvel, com datas sobrepostas, e o que fica não pode estar cancelado. Não chama o Autentique, então o documento assinado do duplicado continua lá. Grava `cancelReason = duplicate` e `duplicateOf`. Não tem rota HTTP: roda pelo script `cancelar-duplicados-contrato.ts`, que simula por padrão.

## Contrato

### `POST /contract` com `eventId`

Corpo igual ao de antes, com `eventId` opcional (UUID da reserva).

| Resposta | Quando |
| --- | --- |
| 201 | Criou e vinculou nos dois lados |
| 404 | Reserva inexistente ou de outro tenant |
| 422 `reservation_inactive` | Reserva cancelada ou de outro tipo |
| 422 `reservation_mismatch` | Imóvel ou período diferentes dos do contrato |
| 409 `reservation_has_contract` | A reserva já tem contrato em aberto; `details.contractId` traz o id |
| 409 `property_conflict` | Outro contrato em aberto no imóvel e data |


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

### `POST /contract/{id}/close`

```json
{ "reason": "date_change", "note": "texto opcional, até 400 caracteres" }
```

`reason`: `date_change`, `client_withdrawal` ou `other`. Com `other`, `note` é obrigatória.

| Resposta | Quando |
| --- | --- |
| 200 `{ "id", "status": "cancelled", "cancelReason", "statusReason", "cancelledAt", "cancelledBy" }` | Encerrou |
| 400 | Id ausente, corpo ou motivo inválido |
| 404 | Contrato inexistente ou de outra empresa |
| 409 `status` | Não está em `signed`, ou mudou durante a gravação |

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

Campos novos no contrato (2026-12-19):

| Campo | Quando |
| --- | --- |
| `eventId` | Reserva do contrato. Gravado na criação com `eventId`, no vínculo pelo painel e pela migração |
| `cancelReason` | `duplicate`, `reservation_cancelled` ou, no encerramento, `date_change`, `client_withdrawal` e `other` |
| `duplicateOf` | Contrato que ficou no lugar do duplicado |
| `cancelledAt`, `cancelledBy` | Quando e por quem foi cancelado por essas regras |
| `reviewReason`, `reviewDetail` | Contrato que pede decisão do operador, por exemplo reserva cancelada com contrato assinado |

Trava de criação (item separado ou SK no mesmo tenant, a critério da implementação no pacote):

- PK/SK suficientes para `TransactWrite` com o Put do contrato.
- TTL de poucos minutos.
- Conteúdo: `contractId`, `propertyId`, `startDate`, `createdAt`.

## Riscos

- Webhook atrasado de `document.deleted`: mitigado limpando `autentiqueDocumentId` antes de qualquer efeito colateral no status.
- Clique duplo no create: mitigado pela trava; update e reopen só consultam.
- Conflitos já existentes: o script de listagem (#537) não altera dado; o operador resolve caso a caso.
- Assinatura parcial apagada no Autentique: irreversível; a tela exige confirmação reforçada.
- Reserva cancelada com contrato aguardando assinatura apaga o pedido no Autentique sem volta. A tela avisa antes de cancelar a reserva.
- Contrato sem `eventId` (criado fora da reserva ou antes da migração) não é protegido pela regra de uma reserva: o bloqueio por imóvel e data continua valendo para ele.
