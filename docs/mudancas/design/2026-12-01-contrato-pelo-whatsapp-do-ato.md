# Design: contrato pelo WhatsApp do ATO

**Status:** vigente
**Data:** 2026-12-01
**Feature:** [airtestto #429](https://github.com/wmreis-labs/airtestto/issues/429), história [airtestto #431](https://github.com/wmreis-labs/airtestto/issues/431)
**Tarefas:** [airtestto-docs #30](https://github.com/wmreis-labs/airtestto-docs/issues/30), [airtestto #506](https://github.com/wmreis-labs/airtestto/issues/506), [hostto #265](https://github.com/wmreis-labs/hostto/issues/265)

## Objetivo

O pacote de contrato manda o link do contrato pelo WhatsApp da empresa. Só o ATO fala com a Meta. O contrato não lê a conversa e o ATO não lê o contrato. A tela fica no design do Hostto.

## Fora deste desenho

Outro número que não seja o canal cadastrado da empresa no ATO. Registro do envio no próprio contrato. Mudança de status do contrato: ele segue em rascunho até o cliente aceitar.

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
