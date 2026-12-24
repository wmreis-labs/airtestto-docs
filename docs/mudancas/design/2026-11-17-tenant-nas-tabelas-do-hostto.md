# Design: tenant nas tabelas do Hostto

**Status:** vigente
**Data:** 2026-11-17
**ADR:** [Tenant em toda tabela e em toda busca](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-11-17-tenant-em-toda-leitura/)

## Objetivo

Cada tabela que o Hostto lê ou grava passa a carregar a empresa, e cada busca de produto consulta por essa empresa. O valor gravado hoje, `hostto`, só vira `miralis` no último corte.

## Fora deste desenho

Não troca `page` por cursor na resposta HTTP. Não renomeia `tenantId` para `tenant` onde a chave já se chama `tenantId`. Não altera pessoa `zesalgados` nem `default`. Não publica a troca para `miralis` no mesmo pull request que cria índice. Não varre tabela no clique para “garantir” o tenant.

## Fluxo

1. A escrita nova grava o tenant da sessão. A leitura que a tela usa hoje permanece.
2. A tabela sem índice de tenant ganha um índice novo. A partição é `tenant`. A chave da tabela não muda.
3. Um job carrega o tenant nos itens que ainda não têm. Enquanto a sessão do Hostto for `hostto`, a carga usa `hostto`.
4. A lista passa a `Query` nesse índice. O `Scan` do clique sai.
5. Num corte só: registros da Miralis, `custom:tenant` do pool Hostto e `REACT_APP_TENANT` passam a `miralis`.

## Contrato

O tenant da chamada é o da sessão. `x-tenant` igual à sessão segue. `x-tenant` diferente responde organização diferente da sessão.

O comando do Dynamo fica em `packages/shared/libs/dynamoAccess.ts`: `get`, `queryPage`, `put`, `update`, `delete` e `batch`. Toda chamada de produto exige `tenant`. Sem esse argumento, a função lança erro e o Dynamo não é chamado. O pacote não monta `QueryCommand`, `PutItemCommand`, `ScanCommand` nem `marshall`. Importar esses comandos fora do `shared` quebra o lint. `RepositoryBase` deixa de ser caminho.

A lib guarda, por tabela, o atributo da partição (`tenant` ou `tenantId`) e o índice da lista. `queryPage` monta `#pk = :tenant` com o tenant recebido. O chamador informa filtro e sort key, e não consegue omitir a empresa. `put` e `update` gravam esse tenant e recusam item com outro valor. `get` e `delete`, quando a chave da tabela é só o `id`, leem o item e devolvem ausência se o atributo da empresa for outro. Tabela cuja partição é composta (`tenantId#...`) só segue se o valor começar com o tenant da chamada.

O caixa continua na partição livro e mês, pela mesma porta, com o atributo do livro no lugar do tenant.

Lista devolve a mesma forma de hoje. O repositório pagina por cursor por dentro quando a partição passar de uma página do DynamoDB.

`FinancialEntry` já consulta por `tenantId`. Nesse corte o repositório grava o item de novo com `tenantId=miralis` e remove o item `hostto`, inclusive `unitLookupKey`, `statusLookupKey`, `typeLookupKey` e `sourceLookupKey`.

## Dados

| Tabela | Hoje | Neste desenho |
| --- | --- | --- |
| Person | `TenantIndex` e a lista já consulta `tenant` | Só entra no corte do valor. 144 itens `hostto` |
| Properties | `TenantIndex` existe. A lista faz `Scan`. 14 itens sem tenant, 1 com `hostto` | Escrita grava `tenant`. Carga. Lista no `TenantIndex` |
| Contract | Sem índice de tenant. A lista varre e filtra na memória. 145 `hostto`, 32 sem tenant | `TenantIndex`. Escrita grava `tenant`. Carga. Lista no índice |
| ContractTemplate, ContractPreviewTokens, contract-webhook-events | Sem tenant na chave de lista | Mesma sequência: atributo, índice, carga, leitura |
| Calendar, Event, EventLock | Sem campo de tenant. Índice por imóvel | Atributo `tenant`, `TenantIndex`, carga, leitura por tenant |
| Files | Índice por `entity` + `referenceId` | Atributo `tenant`, `TenantIndex`, carga, leitura por tenant |
| FinancialEntry | Chave `tenantId` + `id`. 22 itens `hostto` | Corte recria a chave |
| Budget, BudgetLineItem, FlippingProject, FlippingDeal, FlippingDealDocument | Chave já contém tenant | Corte do valor, se o item for da Miralis |
| AssistantConversationSession, AssistantConversationTurn, AssistantConversationAction, AssistantActionLog | Chave sem tenant | Atributo `tenant`, índice, carga, leitura |
| Contas do bank | Lista com `Scan` | Leitura por tenant na chave que o índice de conta já deveria usar |

Pedido, PDV e delivery já particionam por `tenant`. O `Scan` que resta em sales está em carga e reconciliação. Produto ainda varre categoria, tamanho, recheio, produto, preço, estoque, BOM e movimento. Essas listas do Zé Salgados seguem a mesma sequência: índice que já tem `tenant` na partição, carga se faltar item, leitura por `Query`. Uma tabela por pull request.

## Riscos

Ligar a lista de imóveis no `TenantIndex` antes da carga devolve vazio: 14 dos 15 imóveis não têm o campo. Contrato autorizado hoje aceita imóvel sem tenant quando o contrato tem o tenant da sessão. Depois da leitura por índice, contrato sem tenant fica de fora até a carga.

Reescrever `FinancialEntry` no meio do expediente perde o lançamento se o novo item falhar antes de apagar o antigo. A ordem é gravar o novo, conferir a leitura por `miralis`, apagar o antigo.
