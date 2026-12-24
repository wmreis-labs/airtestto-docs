# ADRs

Registro da decisão vigente. O contexto explica o problema. A decisão é a escolha. As consequências dizem o que passa a ser obrigatório. Uma decisão substituída não é apagada: o status muda para `substituída` e o texto aponta para o ADR novo.

## Status

`proposta`, `aceita`, `substituída`.

## Nome do arquivo

Decisão de plataforma: `docs/mudancas/adr/AAAA-MM-DD-assunto.md`.

Decisão de um produto ou contrato: prefixo do contexto, como `zesalgados-` ou `pdv-sales-`.

## Modelo

```md
# ADR: título

**Status:** proposta
**Data:** AAAA-MM-DD

## Contexto

## Decisão

## Consequências

## Alternativas
```

## Registro

| Data | Decisão | Contexto | Status |
| --- | --- | --- | --- |
| 2026-03-25 | [Stack CDK por domínio](stack-por-dominio.md) | Plataforma | Aceita |
| 2026-03-25 | [Versionamento da API por path](versionamento-api.md) | Plataforma | Aceita |
| 2026-03-25 | [Logs estruturados sem PII](logs-e-pii.md) | Plataforma | Aceita |
| 2026-04-05 | [CQRS incremental com Athena em pedidos](cqrs-athena-orders.md) | Sales | Aceita |
| 2026-04-05 | [Envelope único de evento](cqrs-eventos-fase1.md) | Sales, Delivery, Audit | Aceita |
| 2026-10-13 | [Acesso ao DynamoDB em fases](2026-10-13-acesso-dynamodb.md) | Plataforma | Aceita |
| — | [PDV e Sales não se importam](pdv-sales-v1.md) | PDV, Sales | Aceita |
| — | [Product publica catálogo para o PDV](product-pdv-v1.md) | Product, PDV | Aceita |
| — | [Person publica pessoas para o PDV](person-pdv-v1.md) | Person, PDV | Aceita |

Os três contratos de PDV estavam nos pacotes compartilhados, sem data no original.

Decisão que também obriga um front fica no [wmreis-docs](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/). A de 17/11, [tenant em toda leitura](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-11-17-tenant-em-toda-leitura/), é uma delas. A decisão da interface do Zé Salgados fica no [zesalgados-docs](https://wmreis-labs.github.io/zesalgados-docs/mudancas/adr/2026-04-01-arquitetura-por-pacotes/).
