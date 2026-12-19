# Design: suíte Testto

**Status:** em revisão
**Data:** 2026-12-19
**ADR:** [Suíte Testto: produto instalável, pontes e portal com conta Testto](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-12-19-suite-testto-produtos-e-portal/)
**PRD:** [Suíte Testto](https://wmreis-labs.github.io/wmreis-docs/mudancas/prd/2026-12-19-suite-testto/)
**Feature:** [airtestto #635](https://github.com/wmreis-labs/airtestto/issues/635)
**Design da tela:** [Suíte Testto no admin](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-19-suite-testto/)

## Objetivo

A empresa passa a ter a lista dos produtos que instalou: Hostto, Zé Salgados, ATO, Testto Pay e Emitto. A API de um produto que a empresa não instalou recusa a chamada. As integrações entre produtos viram pontes, que ligam quando a empresa tem os dois lados e desligam quando um sai. A pessoa da empresa ganha a conta Testto, que entra em cada produto sem juntar os pools.

## Fora deste desenho

A tela do admin, que está no [design da tela](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-19-suite-testto/). O portal `app.testto.com.br`, o seletor de produtos e a entrada pela conta Testto nos fronts, que ficam no [design do portal](https://wmreis-labs.github.io/testto-app-docs/mudancas/design/2026-12-19-portal/). Cobrança da empresa pelos produtos, cadastro self-service, saída global e apps mobile.

## Produtos

### Registro no deploy

O produto se registra como o sistema já se registra no [cadastro de sistemas](2026-12-16-cadastro-de-sistemas.md). A peça de CDK `ProductRegistration`, em `packages/suite/cdk`, grava `/wmreis/products/<productId>` no SSM, do tipo String, com o JSON do registro. Hostto, ATO, Zé Salgados e Testto Pay chamam a peça na stack de autenticação, ao lado do `SystemRegistration`. O Emitto, que não tem pool, chama na stack do `fiscal`.

```json
{
  "productId": "testto-pay",
  "name": "Testto Pay",
  "description": "Cobrança e recebimento da empresa",
  "systemAppId": "testto-pay",
  "uses": [],
  "depends": [],
  "order": 40
}
```

- `systemAppId` aponta o sistema do registro de sistemas. Pool e console vêm de lá. O Emitto leva `null`.
- `uses` lista os pacotes compartilhados que o produto usa, como `storage` e `person`.
- `depends` lista os produtos sem os quais este não instala. Começa vazio em todos.

| Produto | Sistema | Usa também |
| --- | --- | --- |
| `hostto` | `hostto` | `storage`, `person` |
| `zesalgados` | `zesalgados` | `storage`, `person` |
| `ato` | `ato` | |
| `testto-pay` | `testto-pay` | |
| `emitto` | sem pool | |

### Produtos instalados no tenant

`Tenant` ganha `products`:

```ts
products?: Record<string, {
  status: 'active' | 'suspended';
  since: string;
  by: string;
}>;
```

Produto fora do mapa não está instalado. `suspended` guarda o produto sem liberar a API: serve para pausar a empresa sem perder o histórico. Os dados do produto não somem quando ele sai do mapa.

## Manifesto por pacote

Cada pacote de API de produto exporta `module.ts`:

```ts
export const manifest: PackageManifest = {
  id: 'calendar',
  product: 'hostto',
  areas: [
    { pattern: /^\/properties\/[^/]+\/calendars\/[^/]+\/events\/[^/]+\/charge$/, area: 'cobrancaReserva' },
    { prefix: '/events', area: 'imoveis' },
  ],
  rules: { imoveis, cobrancaReserva },
  bridgeAreas: { cobrancaReserva: 'cobranca-da-reserva' },
};
```

- `product` é o dono do pacote. `storage` e `person` levam `shared`.
- `areas` e `rules` são os mesmos de `packages/api/cdk/role-rules.ts` hoje: o caminho dá a área, a área dá os papéis.
- `bridgeAreas` marca a área que só abre com a ponte. Hoje são `cobrancaReserva` no `calendar` e `nota` e `notaGestao` no `sales`.

O `role-rules.ts` passa a montar cada `RoleConfig` juntando os manifestos dos pacotes da stack. O primeiro corte não muda nenhum papel: o `ROLE_RULES` sintetizado de cada stack precisa sair igual ao de hoje.

Dos manifestos sai também o `PRODUCT_RULES` de cada stack, que diz quais produtos abrem cada área:

```json
{
  "areas": {
    "imoveis": { "all": ["hostto"] },
    "arquivos": { "any": ["hostto", "zesalgados"] },
    "cobrancaReserva": { "all": ["hostto", "testto-pay"] }
  },
  "default": { "all": ["hostto"] }
}
```

Área de produto pede o dono. Área de pacote compartilhado pede qualquer produto que declare o pacote em `uses`. Área de ponte pede os dois produtos da ponte.

## Checagem no authorizer

O `session-authorizer` das APIs de produto ganha `PRODUCT_MODE`, com `off`, `shadow` e `enforce`, separado de `AUTHORIZER_MODE` e de `ROLE_MODE`. O `ato-session-authorizer` e o authorizer do console do Testto Pay ganham o mesmo modo, com a stack inteira numa área só.

Depois de resolver a empresa e a área da rota, o authorizer:

1. Pula a checagem para o token do pool dos operadores.
2. Lê `products` do tenant com `GetItem`, guardado em memória por 60 segundos por empresa.
3. Confere a regra da área em `PRODUCT_RULES` contra os produtos com `status` igual a `active`.
4. Quando a regra não passa: em `shadow`, libera e registra `PRODUCT_NOT_INSTALLED` com empresa, área, produtos pedidos e rota. Em `enforce`, nega, e o API Gateway devolve 403 com o mesmo motivo no log.

A chave de serviço passa pela mesma checagem, com a empresa da chave. Chamada interna entre pacotes, que não passa pelo authorizer, não muda. A mudança feita no admin vale em até um minuto.

Stacks com a checagem: `ApiStack`, `AssistantApiStack`, `BudgetApiStack`, `FinancialApiStack`, `FlippingApiStack`, `TaxApiStack`, `PersonApiStack`, `ProductApiStack`, `SalesApiStack`, `PdvApiStack`, `DeliveryApiStack`, `PaymentsApiStack`, `AtoConsoleHttpStack` e a API do `fiscal`. `CashbookApiStack`, `BankApiStack` e `PlatformAdminHttpStack` ficam de fora: são da plataforma.

## Pontes

### Declaração

As pontes ficam em código, no pacote novo `suite`, porque cada uma tem o próprio jeito de ligar:

```ts
export interface Bridge {
  id: string;
  name: string;
  needs: [string, string];
  activate(tenantId: string, current?: BridgeState): Promise<BridgeResult>;
  deactivate(tenantId: string, current: BridgeState): Promise<void>;
}
```

| Ponte | Produtos | Ligar | Desligar |
| --- | --- | --- | --- |
| `cobranca-da-reserva` | Hostto e Testto Pay | Confere se existe `airtestto/payments/<ambiente>/<empresa>/pagbank` | Nada a revogar |
| `contrato-pelo-whatsapp` | Hostto e ATO | Cria a chave de serviço da empresa com o acesso Envio do ATO e grava o segredo da empresa | Revoga a chave e agenda a exclusão do segredo |
| `agenda-no-atendimento` | ATO e Hostto | Cria a chave com o acesso `agenda.imovel` e grava o conector do ATO | Revoga a chave e desliga o conector |
| `nfe-do-pedido` | Zé Salgados e Emitto | Confere se a empresa tem emitente ativo em `fiscal-config` | Nada a revogar |

### Contrato pelo WhatsApp

Hoje o `contract` lê um JSON único em `airtestto/ato-outbound/<ambiente>`, com a empresa ligada a uma chave `sk_`, e devolve `sem_chave` quando a empresa não está no mapa. A ponte grava um segredo por empresa, `airtestto/ato-outbound/<ambiente>/<empresa>`, com `{ "key": "sk_..." }`. O `contract` lê primeiro o segredo da empresa e, na transição, cai no mapa antigo. A Miralis migra pela ponte. O mapa sai num corte seguinte, depois que nenhuma empresa depender dele.

### Agenda no atendimento

A ponte grava `CONNECTOR#suite-agenda` na tabela do ATO da empresa, com nome Agenda do Hostto, a URL da API do ambiente, a chave como token e as operações de consulta da agenda. O conector que a empresa cadastrou à mão continua como está.

O segredo da chave só existe no momento da criação. A ponte grava o valor direto no segredo ou no conector, e nenhuma rota devolve esse valor.

### Estado

Tabela `suite-bridges`, chave `tenantId` e `bridgeId`, retida quando a stack sai:

| Campo | O que guarda |
| --- | --- |
| `status` | `active`, `pending`, `inactive` ou `failed` |
| `reason` | `produto-ausente`, `conta-do-provedor`, `emitente` ou `erro-ao-provisionar` |
| `resources` | IDs da chave, do segredo e do conector que a ponte criou |
| `updatedAt`, `updatedBy` | Quando e quem disparou a última mudança |

### Reconciliação

Para cada ponte declarada, a reconciliação da empresa:

1. Com os dois produtos ativos e a ponte fora de `active`, chama `activate`. O resultado é `active`, ou `pending` com o motivo. Uma exceção grava `failed` com `erro-ao-provisionar`.
2. Com os dois produtos ativos e a ponte em `active`, refaz só a conferência das pontes que não criam nada.
3. Com um produto ausente ou suspenso e `resources` gravado, chama `deactivate` e grava `inactive` com `produto-ausente`.

`activate` não recria o que já existe em `resources`. Rodar duas vezes seguidas não muda nada.

A reconciliação roda depois de cada mudança de produto, pela rota de reconciliação do admin e a cada hora, por uma regra do EventBridge. A rodada de hora em hora liga a cobrança da reserva quando o token do PagBank aparece, sem ninguém voltar ao admin.

## Contrato do admin

Base `/platform-admin`, com o access token do operador. Ler vale para `OperadorPlataforma`, `Identidade` e `Administracao`. Mudar vale só para `OperadorPlataforma` e `Administracao`; `Identidade` recebe 403.

`GET /admin/products` devolve o catálogo na ordem de `order`:

```json
{
  "items": [
    {
      "productId": "testto-pay",
      "name": "Testto Pay",
      "description": "Cobrança e recebimento da empresa",
      "systemAppId": "testto-pay",
      "consoleUrl": "https://dev-pay.testto.com.br/",
      "uses": [],
      "depends": [],
      "order": 40
    }
  ]
}
```

`GET /admin/tenants/{tenantId}/suite` devolve todos os produtos do catálogo, com `status` igual a `null` quando a empresa não tem, e todas as pontes:

```json
{
  "tenantId": "miralis",
  "products": [
    { "productId": "hostto", "name": "Hostto", "status": "active", "since": "2026-12-19T12:00:00Z", "by": "milton" },
    { "productId": "emitto", "name": "Emitto", "status": null }
  ],
  "bridges": [
    {
      "bridgeId": "cobranca-da-reserva",
      "name": "Cobrança da reserva",
      "needs": ["hostto", "testto-pay"],
      "status": "pending",
      "reason": "conta-do-provedor",
      "updatedAt": "2026-12-19T12:00:00Z"
    }
  ]
}
```

`PUT /admin/tenants/{tenantId}/products/{productId}` recebe `{ "status": "active" | "suspended" }`. `DELETE` na mesma rota tira o produto do mapa. As duas rodam a reconciliação e devolvem o `suite` da empresa.

- Empresa ou produto fora do catálogo: 404.
- `status` fora dos dois valores: 400.
- Produto com `depends` que a empresa não tem ativo: 409.
- Falha numa ponte não desfaz a mudança do produto; a ponte volta com `failed`.

`POST /admin/tenants/{tenantId}/suite/reconcile` roda a reconciliação e devolve o `suite`.

Cada mudança vai para o log com operador, empresa, produto e situação.

## Contrato dos produtos

`SuiteApiStack`, base `/suite`. `GET /suite/bridges` aceita o token de qualquer pool de produto (Hostto, ATO, Zé Salgados e Testto Pay), sem conferir grupo, com a empresa da sessão:

```json
{
  "tenantId": "miralis",
  "products": ["hostto", "ato", "testto-pay"],
  "bridges": [
    { "bridgeId": "cobranca-da-reserva", "status": "active" },
    { "bridgeId": "contrato-pelo-whatsapp", "status": "active" },
    { "bridgeId": "agenda-no-atendimento", "status": "active" },
    { "bridgeId": "nfe-do-pedido", "status": "inactive" }
  ]
}
```

A resposta não traz motivo nem recurso. O front lê uma vez por sessão e só mostra a ação da ponte com `status` igual a `active`. A API continua recusando sozinha: a ponte desligada também fecha a área no authorizer.

## Conta Testto

### Pool

`TesttoAccountAuthStack` cria o pool da conta Testto, separado do pool dos operadores. Entrada por e-mail, sem cadastro aberto, atributos `email` e `name`, sem `tenant`: a conta é da pessoa, e a empresa vem de cada acesso.

O pool tem login hospedado, com a marca Testto, no domínio `conta-testto-<ambiente>.auth.sa-east-1.amazoncognito.com`. Clientes:

- **Portal.** Público, código com PKCE, callbacks `https://app.testto.com.br/entrar` e `https://dev-app.testto.com.br/entrar` (mais `http://localhost:5173/entrar` em dev).
- **Federação, um por pool de produto.** Com segredo, código, callback `https://<domínio do pool do produto>/oauth2/idpresponse`. O segredo fica em `airtestto/conta-testto/<ambiente>/federation/<appId>`.

O portal entra pelo login hospedado, e não por usuário e senha na própria tela. É a sessão do login hospedado que deixa o produto abrir sem pedir a senha de novo.

### Provedor nos pools dos produtos

Cada pool de produto (Hostto, ATO, Zé Salgados e Testto Pay) ganha o provedor OIDC `ContaTestto`, com o emissor `https://cognito-idp.sa-east-1.amazonaws.com/<pool da conta Testto>`, os escopos `openid email profile` e `email` e `name` mapeados. O pool do Hostto ganha domínio de login hospedado, que hoje não tem.

Os clientes dos fronts passam a aceitar `COGNITO` e `ContaTestto`, com fluxo de código e callback em `/entrar` de cada front. O cliente do Hostto mantém o fluxo implícito até confirmar que ninguém o usa. A entrada direta com usuário e senha não muda.

O token continua sendo do pool do produto, e cada API segue aceitando só os próprios pools. O `iss` que o authorizer do ATO confere não muda.

### Vínculo

A conta Testto só entra num produto ligada a uma pessoa que já existe nele. O admin liga com `AdminLinkProviderForUser`:

```json
{
  "DestinationUser": { "ProviderName": "Cognito", "ProviderAttributeValue": "<username no pool do produto>" },
  "SourceUser": {
    "ProviderName": "ContaTestto",
    "ProviderAttributeName": "Cognito_Subject",
    "ProviderAttributeValue": "<sub da conta Testto>"
  }
}
```

Ligada, a entrada pela conta Testto devolve o token da pessoa do produto, com os grupos e a empresa dela. Desligar usa `AdminDisableProviderForUser`.

Cada pool de produto ganha o gatilho `PreSignUp`. Com `triggerSource` igual a `PreSignUp_ExternalProvider`, ele recusa: a conta Testto sem vínculo não cria pessoa nova no produto. Os outros cadastros passam como hoje, e o `PostConfirmation` do convite não muda.

Tabela `suite-accesses`, chave `accountSub` e `<appId>#<username>`, com `tenantId`, `productId`, `linkedAt` e `linkedBy`. O índice `byUser`, por `<appId>#<username>`, serve à Identidade e ao desligar.

### Rotas do vínculo

Base `/platform-admin`, grupos `OperadorPlataforma`, `Identidade` e `Administracao`:

- `GET /admin/accounts?email=` devolve `{ "account": { "sub", "email", "name", "status" } }`, ou `account` igual a `null`.
- `POST /admin/accounts` recebe `{ "email", "name" }` e convida a conta Testto com `AdminCreateUser`, no e-mail da marca Testto.
- `GET /admin/systems/{appId}/users/{username}/account` devolve a conta ligada, ou `null`.
- `PUT /admin/systems/{appId}/users/{username}/account` recebe `{ "accountSub" }` e liga. Pessoa ou conta inexistente: 404. Conta já ligada a outra pessoa do mesmo pool: 409. Sistema sem produto, como o pool dos operadores: 400.
- `DELETE /admin/systems/{appId}/users/{username}/account` desliga.

### Acessos para o portal

`GET /suite/me`, na `SuiteApiStack`, aceita só o token da conta Testto:

```json
{
  "account": { "email": "pessoa@empresa.com.br", "name": "Pessoa" },
  "accesses": [
    {
      "productId": "hostto",
      "name": "Hostto",
      "tenantId": "miralis",
      "tenantName": "Miralis",
      "consoleUrl": "https://hostto.testto.com.br/"
    }
  ]
}
```

Sai da lista o acesso cujo produto não está `active` na empresa. A ordem é a do produto e, no empate, o nome da empresa.

### Acessos para o seletor

O seletor de produtos fica dentro de cada produto, que só tem o token do próprio pool. `GET /suite/apps`, na `SuiteApiStack`, aceita o token de qualquer pool de produto. A rota acha a pessoa pelo pool do emissor e pelo `username`, busca no índice `byUser` a conta Testto ligada a ela e devolve os acessos dessa conta, no mesmo formato e com o mesmo filtro de `GET /suite/me`, mais `current`:

```json
{
  "linked": true,
  "accesses": [
    {
      "productId": "hostto",
      "name": "Hostto",
      "tenantId": "miralis",
      "tenantName": "Miralis",
      "consoleUrl": "https://hostto.testto.com.br/",
      "current": true
    }
  ]
}
```

`current` marca o acesso do próprio token. Pessoa sem vínculo recebe `linked` igual a `false` e `accesses` vazio, e o produto esconde o seletor.

## Permissões

- Authorizers com a checagem: `dynamodb:GetItem` na tabela de tenants.
- Lambda da suíte: lê e grava `products` no tenant, as duas tabelas `suite-*`, as chaves de serviço pelo serviço do `platform-admin`, os segredos em `airtestto/ato-outbound/<ambiente>/*`, `DescribeSecret` em `airtestto/payments/<ambiente>/*`, o conector na tabela do ATO e a leitura do emitente em `fiscal-config`.
- Lambda do vínculo: `AdminLinkProviderForUser`, `AdminDisableProviderForUser` e `AdminGetUser` nos pools marcados com `wmreis:system`, e `AdminCreateUser` e `ListUsers` no pool da conta Testto.
- Lambda do `contract`: leitura em `airtestto/ato-outbound/<ambiente>/*`, além do mapa atual.

## Deploy

1. Manifestos e `role-rules` gerado, sem mudança de comportamento.
2. Pacote `suite`, registro dos produtos, `Tenant.products`, tabela `suite-bridges` e rotas do admin.
3. Carga dos produtos das empresas existentes, a partir do que cada uma já usa.
4. `PRODUCT_MODE` em `shadow`. Depois de pelo menos um dia útil sem recusa sem explicação, `enforce` em dev.
5. Pontes, `SuiteApiStack` e leitura do segredo por empresa no `contract`. Reconciliação de todas as empresas.
6. `TesttoAccountAuthStack`, depois as stacks de autenticação dos produtos (domínio do Hostto, provedor, gatilho e clientes), depois `suite-accesses`, rotas do vínculo, `GET /suite/me` e `GET /suite/apps`.

Produção segue a mesma ordem, cada passo com o OK do Milton. Voltar a checagem é voltar `PRODUCT_MODE` para `shadow` com um deploy.

## Testes

- O `ROLE_RULES` montado dos manifestos é igual ao de hoje em cada stack.
- O `PRODUCT_RULES` dá dono, compartilhado e ponte nas áreas certas.
- O authorizer libera, registra em sombra, nega em enforce, pula o pool dos operadores e confere a chave de serviço pela empresa dela.
- As rotas do admin recusam `Identidade` ao mudar, produto fora do catálogo, `status` inválido e dependência faltando.
- A reconciliação liga, deixa pendente com motivo, grava `failed` sem desfazer o produto, desliga e não muda nada na segunda rodada.
- O `contract` lê o segredo da empresa e cai no mapa antigo.
- O gatilho `PreSignUp` recusa só a entrada pelo provedor.
- O vínculo recusa a conta ligada a outra pessoa do mesmo pool, e `GET /suite/me` esconde o produto suspenso.
- `GET /suite/apps` devolve os acessos da conta ligada, marca o acesso atual e devolve lista vazia para a pessoa sem vínculo.

## Riscos

- **Sessão do login hospedado.** O produto abre sem senha enquanto a sessão do login hospedado da conta Testto estiver viva. A duração dessa sessão no Cognito precisa ser medida no corte da conta Testto; se for curta, abrir um produto pelo portal pede a senha de novo depois desse tempo.
- **Um vínculo por pool.** O Cognito liga uma conta Testto a uma pessoa só em cada pool. Quem atende duas empresas no mesmo produto entra pela conta Testto numa delas e pelo login direto na outra.
- **Enforce errado bloqueia a empresa.** A carga dos produtos e a sombra vêm antes, e voltar para `shadow` é um deploy.
- **Custo da federação.** A pessoa que entra por provedor conta como usuário ativo à parte no Cognito. O valor fica nas perguntas em aberto do PRD.
- **Sem saída global.** Sair de um produto não tira a sessão da conta Testto nem dos outros produtos.
