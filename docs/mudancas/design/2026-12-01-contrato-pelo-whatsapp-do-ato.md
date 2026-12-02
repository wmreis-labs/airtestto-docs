# Design: contrato pelo WhatsApp do ATO

**Status:** vigente
**Data:** 2026-12-01
**Feature:** [airtestto #429](https://github.com/wmreis-labs/airtestto/issues/429), história [airtestto #431](https://github.com/wmreis-labs/airtestto/issues/431)
**Tarefas:** [airtestto-docs #30](https://github.com/wmreis-labs/airtestto-docs/issues/30), [airtestto #506](https://github.com/wmreis-labs/airtestto/issues/506), [hostto #265](https://github.com/wmreis-labs/hostto/issues/265); registro do envio (história [airtestto #511](https://github.com/wmreis-labs/airtestto/issues/511)): [airtestto-docs #32](https://github.com/wmreis-labs/airtestto-docs/issues/32), [airtestto #512](https://github.com/wmreis-labs/airtestto/issues/512), [airtestto #513](https://github.com/wmreis-labs/airtestto/issues/513), [hostto #268](https://github.com/wmreis-labs/hostto/issues/268)

## Objetivo

O pacote de contrato manda o link do contrato pelo WhatsApp da empresa. Só o ATO fala com a Meta. O contrato não lê a conversa e o ATO não lê o contrato. A tela fica no design do Hostto.

## Fora deste desenho

Outro número que não seja o canal cadastrado da empresa no ATO. Mudança de status do contrato: ele segue em rascunho até o cliente aceitar. Saber se o cliente abriu o link da prévia.

## Fluxo

1. O front chama `POST /contract/{id}/send-whatsapp` com o token de sessão e `x-tenant`.
2. O contrato escolhe o modelo pelo status: `draft` com `link` leva `contrato_revisao`; `sent_for_signature` com documento do Autentique leva `contrato_assinatura`; outro caso vai sem modelo.
3. O contrato lê a chave de serviço da empresa no segredo `airtestto/ato-outbound/<env>` (mapa `{ "<tenant>": "sk_..." }`) e chama `POST /ato-console/outbound` com `Authorization: Bearer sk_...` e `x-tenant`.
4. O ATO confere a janela de 24 horas pela última fala do cliente. Aberta: manda o texto livre. Fechada: manda o modelo. Fechada e sem modelo: 409 sem chamar a Meta.
5. O ATO grava a mensagem na conversa do atendimento, com o número do canal cadastrado, e marca enviada ou com falha.

## Contrato

`POST /contract/{id}/send-whatsapp`

```json
{
  "phone": "5519999990000",
  "body": "texto que vai na janela de 24 horas",
  "link": "https://hostto.testto.com.br/contracts/preview/<token>"
}
```

`phone` e `body` são obrigatórios. `link` é opcional, http ou https, até 500 caracteres. Outro valor: 400.

| Resposta | Quando |
| --- | --- |
| 201 `{ "sent": true }` | O ATO enviou o texto ou o modelo |
| 409 `sem_chave` | A empresa não tem chave de envio no ambiente |
| 409 `janela_fechada` | Janela fechada e sem modelo para o status, telefone inválido ou empresa sem canal |
| 502 `WHATSAPP_SEND_FAILED` | O ATO recusou ou a Meta falhou |

O handler registra no log `contractId`, status do contrato, modelo e resultado. Telefone e texto não entram no log.

## Registro do envio

O contrato guarda cada envio e o status que a Meta devolve. O ATO continua sem ler o contrato e o contrato sem ler a conversa.

1. O contrato manda `reference: { "type": "contract", "id": "<contractId>" }` em `POST /ato-console/outbound`.
2. O ATO grava a referência na mensagem e no ponteiro da wamid. A resposta 201 traz `data.message.messageId`.
3. O contrato grava o envio em `whatsappSends`, um mapa pelo id: o `messageId` do ATO quando enviou, um id novo quando não enviou.
4. Quando o webhook da Meta muda o status de uma mensagem com referência, o consumer do ATO publica `ato.outbound.status` no `system-message-topic`.
5. A fila `contract-ato-status` assina esse evento. O consumer do contrato atualiza o status do envio, só no contrato da mesma empresa e sem regredir (lida não volta a entregue).

Registro no contrato:

```json
{
  "whatsappSends": {
    "<id>": {
      "at": "2026-12-02T09:40:00.000Z",
      "stage": "draft",
      "result": "sent",
      "template": "contrato_revisao",
      "deliveryStatus": "read",
      "updatedAt": "2026-12-02T09:41:10.000Z"
    }
  }
}
```

`result` é `sent`, `not_sent` (com `motivo` `sem_chave` ou `janela_fechada`) ou `failed`. `deliveryStatus` é `sent`, `delivered`, `read` ou `failed` (com `deliveryError`). `GET /contract/{id}` devolve o mapa.

Evento `ato.outbound.status`, atributos `domain=ato`, `type=ato.outbound.status` e `tenantId`:

```json
{
  "payload": {
    "tenantId": "miralis",
    "reference": { "type": "contract", "id": "<contractId>" },
    "messageId": "<id da mensagem no ATO>",
    "status": "delivered",
    "error": null,
    "at": "2026-12-02T09:40:30.000Z"
  }
}
```

## Modelos na Meta

Categoria utilidade, idioma `pt_BR`, na conta do WhatsApp da empresa.

`contrato_revisao`, corpo com o nome do contrato em `{{1}}` e o link da prévia em `{{2}}`:

```text
Olá! Segue a prévia do contrato *{{1}}* para você conferir:
{{2}}

Se estiver tudo certo, toque em Aceitar na página. Se algo estiver errado, toque em Recusar. O link abre uma única vez; se precisar, enviamos outro.
```

O link vai no corpo porque o botão de URL tem domínio fixo. Assim o mesmo modelo serve dev e prod.

`contrato_assinatura`, nome do contrato no corpo e o documento do Autentique no botão `https://painel.autentique.com.br/documentos/{{1}}`.

## Riscos

O link da prévia vale 6 horas e abre uma vez. O cliente que abrir depois pede outro, e a empresa reenvia. Modelo ainda em análise na Meta faz o ATO responder 502; a tela oferece o wa.me e o link à mão.
