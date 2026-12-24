# Design docs

Desenho de uma solução já decidida ou em revisão. O design doc explica fluxo, contrato, dado e sequência. A escolha de caminho fica no [ADR](../adr/index.md). O problema de produto fica no [PRD](../prd/index.md).

## Status

`rascunho`, `em revisão`, `vigente`, `substituído`.

## Nome do arquivo

`docs/mudancas/design/AAAA-MM-DD-assunto.md`

## Modelo

```md
# Design: título

**Status:** rascunho
**Data:** AAAA-MM-DD
**ADR:** link da decisão que este desenho detalha
**PRD:** link, quando a origem for de produto

## Objetivo

## Fora deste desenho

## Fluxo

## Contrato

## Dados

## Riscos
```

## Já publicados

Estes textos nasceram como desenho de contrato, antes desta prateleira existir. O conteúdo continua na página original. Esta tabela é o índice.

| Desenho | Status | Página |
| --- | --- | --- |
| Pedido conversacional (sales) | Rascunho | [Pedido conversacional](2026-11-02-pedido-conversacional-sales.md) |
| Envelope e tipos de evento CQRS | Vigente | [Contratos de evento](../../arquitetura/cqrs-eventos.md) |
| Contrato de viabilidade do flipping | Vigente | [Contrato](../../flipping/contrato.md) |
| Leitura do feasibility legado | Vigente | [Migração](../../flipping/migracao-legado.md) |
| Caixa no domínio cashbook | Vigente | [Cashbook](2026-09-27-caixa-cashbook.md) |
| Lembrete no cashbook | Vigente | [Lembrete](2026-10-17-lembrete-cashbook.md) |
| Conta do bank no cashbook | Vigente | [Conta do bank](2026-10-18-conta-bank-cashbook.md) |
| Saldo após o extrato | Vigente | [Saldo após o extrato](2026-10-23-saldo-apos-extrato.md) |
| Emissor fiscal (Emitto) e NF-e do Zé | Rascunho | [Emissor fiscal](2026-11-22-emissor-fiscal-emitto.md) |
| Acerto da parada e fechamento da rota | Aceita | [Caderno](2026-11-23-caderno-acerto-rota.md) |
| Pagamentos (Testto Pay) | Rascunho | [Pagamentos](2026-11-21-pagamentos-testto-pay.md) |
| Apuração de impostos (`tax`) e receita do extrato | Em revisão | [Impostos dos imóveis](2026-11-21-apuracao-impostos-tax.md) |
| Chave de serviço | Vigente | [Chave de serviço](2026-11-25-chave-de-servico.md) |
| Cadastro de sistemas | Vigente | [Cadastro de sistemas](2026-12-16-cadastro-de-sistemas.md) |
| Contrato pelo WhatsApp do ATO | Vigente | [Contrato pelo WhatsApp do ATO](2026-12-01-contrato-pelo-whatsapp-do-ato.md) |
| Contrato reabre a assinatura, não duplica o evento e pertence a uma reserva | Vigente | [Reabre assinatura](2026-12-07-contrato-reabre-assinatura.md) |
| Caixa com o histórico do v7 e a coleta da Pluggy | Vigente | [Caixa pela Pluggy](2026-12-10-caixa-pluggy-cashbook.md) |
| Conciliação das contas a vencer com o extrato | Vigente | [Conciliação](2026-12-13-conciliacao-lembrete-cashbook.md) |
| Plano de reserva e sobra para investir | Vigente | [Plano de reserva](2026-12-18-reserva-cashbook.md) |
| Suíte Testto: produtos instalados, pontes e conta Testto | Em revisão | [Suíte Testto](2026-12-19-suite-testto.md) |
| Atributos do cadastro | Vigente | [Atributos do cadastro](2026-10-11-atributos-cadastro.md) |
| Acesso ao DynamoDB | Vigente | [Acesso ao DynamoDB](2026-10-12-acesso-dynamodb.md) |
| Fases do acesso ao DynamoDB | Vigente | [Fases do acesso](2026-10-13-fases-acesso-dynamodb.md) |
| Tenant nas tabelas do Hostto | Vigente | [Tenant nas tabelas do Hostto](2026-11-17-tenant-nas-tabelas-do-hostto.md) |
| Módulo de caixa no admin | Vigente | [Admin](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-09-27-caixa-admin/) |

O [changelog](../../flipping/changelog.md) e o [aceite](../../flipping/aceite.md) do flipping registram a entrega desse desenho, não uma decisão nova.
