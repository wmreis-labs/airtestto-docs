# Design: cadastro de sistemas

**Status:** vigente
**Data:** 2026-12-16
**ADR:** [O sistema se registra no deploy e o admin só organiza](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-12-16-cadastro-de-sistemas/)
**Feature:** [airtestto #364](https://github.com/wmreis-labs/airtestto/issues/364)
**Design da tela:** [Sistemas](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-16-sistemas/)

## Objetivo

Cada stack de autenticação grava o próprio sistema no deploy. O `platform-admin` lê esse registro em vez da lista fixa em `packages/platform-admin/libs/catalog.ts`. Hostto, ATO, Zé Salgados, Testto Pay e operadores migram sem mudar o que a tela de Identidade faz.

## Fora deste desenho

Criar pool, grupo ou remetente pela tela. Verificar o remetente no SES. Mudar o convite, a aprovação ou a chave de serviço.

## Registro no deploy

Uma peça compartilhada do CDK, em `packages/auth/cdk`, recebe o pool e a definição do sistema. Ela faz duas coisas na stack de autenticação:

1. Cria o parâmetro `/wmreis/systems/<appId>` no SSM, do tipo String, com o JSON do registro.
2. Marca o pool com a tag `wmreis:system=<appId>`.

As cinco stacks usam a peça: `AuthStack` (hostto), `AtoAuthStack` (ato), `ZesalgadosAuthStack` (zesalgados), `TesttoPayAuthStack` (testto-pay) e `PlatformAuthStack` (plataforma). Remetente e console de cada ambiente passam do `PlatformAdminApiStack` para a stack de autenticação do sistema.

O registro:

```json
{
  "appId": "testto-pay",
  "name": "Testto Pay",
  "userPoolId": "sa-east-1_XXXXXXXXX",
  "approvableGroups": ["Administrador", "Financeiro", "Leitor"],
  "tenantOptionalGroups": [],
  "attributes": ["email", "name", "tenant"],
  "authAppId": "testto-pay",
  "sesFromEmail": "pay@testto.com.br",
  "consoleUrl": "https://dev-pay.testto.com.br/",
  "operators": false,
  "order": 40
}
```

`sesFromEmail` e `consoleUrl` só aparecem quando o ambiente tem. `order` é a ordem padrão; a tela pode trocar. `operators` é `true` só no pool dos operadores do admin.

## Leitura no platform-admin

A Lambda do diretório lê `/wmreis/systems/` com `GetParametersByPath` e guarda o resultado por 60 segundos. Registro que não passa na validação é ignorado e vai para o log. A organização vem da tabela `platform-systems` a cada chamada.

O sistema da resposta junta as duas partes: o registro dá pool, grupos, atributos, marca, remetente e console; a tabela dá nome exibido, descrição, ordem e oculto. A ordem final é `order` e, no empate, o nome.

## Permissão

A Lambda do diretório tem as ações do Cognito que já usa, mais `cognito-idp:DescribeUserPool`, sobre `arn:aws:cognito-idp:<região>:<conta>:userpool/*`, com a condição `StringLike` em `aws:ResourceTag/wmreis:system` igual a `*`. Pool sem a tag fica fora.

Ela lê o SSM só em `parameter/wmreis/systems` e abaixo, e lê e grava a tabela `platform-systems`. As variáveis `*_USER_POOL_ID`, `*_SES_FROM_EMAIL` e `*_CONSOLE_URL` saem da Lambda.

## Contrato

Base `/platform-admin`. Quem chama é o access token do operador.

`GET /admin/systems` continua com o mesmo formato e os mesmos grupos (`OperadorPlataforma`, `Identidade` e `Administracao`). A lista passa a vir do registro, sem os ocultos e na ordem da organização. `name` é o nome exibido. Cada item ganha `description`.

`GET /admin/systems/overview` devolve todos os sistemas, ocultos inclusive, com a conferência de cada parte. Mesmos grupos de `GET /admin/systems`.

```json
{
  "items": [
    {
      "appId": "testto-pay",
      "name": "Testto Pay",
      "registeredName": "Testto Pay",
      "description": "Console do financeiro das empresas",
      "order": 40,
      "hidden": false,
      "operators": false,
      "userPoolId": "sa-east-1_XXXXXXXXX",
      "sesFromEmail": "pay@testto.com.br",
      "consoleUrl": "https://dev-pay.testto.com.br/",
      "checks": {
        "pool": "ok",
        "groups": { "status": "ok", "missing": [] },
        "email": "ok",
        "console": "ok"
      },
      "users": { "total": 3, "pending": 1 }
    }
  ]
}
```

- `checks.pool`: `ok` quando `DescribeUserPool` responde; `missing` quando o pool não existe ou não tem a tag. Com `missing`, os outros itens de `checks` e `users` ficam `null`.
- `checks.groups`: compara os grupos do pool com `approvableGroups` mais `PendingApproval`. O pool dos operadores não precisa de `PendingApproval`. `missing` lista o que falta.
- `checks.email` e `checks.console`: `ok` quando o registro traz o valor, `absent` quando não traz, `n/a` no pool dos operadores.
- `users.total`: a estimativa do Cognito. `users.pending`: quantos estão em `PendingApproval`; `null` nos operadores.

Uma falha num sistema não derruba a lista: aquele item volta com `checks.pool` igual a `missing`.

`PATCH /admin/systems/{appId}` recebe `{ "name", "description", "order", "hidden" }`, todos opcionais. `null` volta o campo ao padrão do registro. Só `OperadorPlataforma` e `Administracao`; `Identidade` recebe 403. `appId` fora do registro: 404. Limites: `name` até 60 caracteres, `description` até 200, `order` inteiro de 0 a 999. Fora disso: 400. A resposta é o item de `overview` daquele sistema.

## Dados

Tabela `platform-systems`, chave `appId`. Cada item guarda só o que a tela mudou: `name`, `description`, `order`, `hidden`, mais `updatedAt` e `updatedBy`. Sistema sem item usa os padrões do registro. A tabela é retida quando a stack sai.

## Deploy

1. As cinco stacks de autenticação, que criam o registro e a tag.
2. A stack da tabela `platform-systems`.
3. `PlatformAdminApiStack` e `PlatformAdminHttpStack`, que passam a ler o registro e ganham as rotas novas.

As saídas que o `PlatformAdminApiStack` usava das stacks de autenticação continuam exportadas até um deploy seguinte, para a ordem acima não quebrar.

## Testes

- A peça do CDK gera o parâmetro e a tag com o JSON esperado em cada uma das cinco stacks.
- O catálogo lê o registro, ignora o inválido, aplica nome, ordem e oculto da tabela.
- `GET /admin/systems` devolve a mesma lista de hoje quando a tabela está vazia.
- `overview` marca pool ausente, grupo faltando, remetente e console ausentes e conta os pendentes.
- `PATCH` recusa `Identidade`, `appId` fora do registro e campo fora do limite.
