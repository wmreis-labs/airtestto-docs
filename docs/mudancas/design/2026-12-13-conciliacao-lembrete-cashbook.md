# Design: conciliação das contas a vencer no cashbook

**Status:** vigente
**Data:** 2026-12-13
**ADR:** [caixa pela Pluggy](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-12-10-caixa-pela-pluggy/)
**Feature:** [airtestto #588](https://github.com/wmreis-labs/airtestto/issues/588)

## Objetivo

Ligar cada ocorrência de uma conta a vencer ao lançamento do extrato que a pagou. A baixa passa a guardar o lançamento. O vínculo aprendido sugere o pagamento nos meses seguintes e, quando casa com segurança, dá a baixa sozinho.

O caso que motivou: a rotina Smart Fit (R$ 149,90, dia 11) é paga no cartão Nubank com a descrição "Sua Academia" e valor de R$ 157,75. Nome, valor e data não batem. Só a pessoa liga os dois na primeira vez.

## Fora deste desenho

As telas estão em [Conciliação no admin](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-13-conciliacao-lembrete-admin/). O lembrete continua em [Lembrete](2026-10-17-lembrete-cashbook.md) e o extrato em [Caixa pela Pluggy](2026-12-10-caixa-pluggy-cashbook.md). Saldo da conta contra os débitos dos próximos dias, lançamento de outro livro e baixa pelo e-mail do boleto ficam para depois.

## Candidatos

Um lançamento é candidato a pagar a ocorrência quando:

- é do mesmo livro do lembrete e está na partição do livro (a fila da revisão fica de fora até ser confirmada);
- é saída (valor negativo), não é duplicata, não está em `descarte` e não tem tipo `ignorar`;
- não está vinculado a outra conta a vencer e não foi recusado para esta;
- a data fica entre 15 dias antes e 10 dias depois do vencimento da ocorrência.

A ordem é: casa com o vínculo aprendido; casa com o nome do credor; menor diferença de valor para o previsto; menor distância de data. A rota devolve até 30.

Casar pelo vínculo é a descrição do lançamento, em maiúsculas, sem acento e sem números, conter um dos padrões aprendidos, ou o favorecido ser o favorecido aprendido. Casar pelo nome é a descrição ou o favorecido conter o credor, na mesma forma.

## Sugestão e baixa automática

A lista de Contas a vencer traz a sugestão para a ocorrência em alerta (atrasado, hoje ou próximos 7 dias). A sugestão é o primeiro candidato que casa pelo vínculo ou pelo nome, com data até 10 dias antes ou depois do vencimento e valor dentro de 10% do previsto. Sem valor previsto, qualquer valor serve.

Um job de hora em hora dá a baixa sozinho quando a ocorrência está em alerta e existe um único candidato que casa pelo vínculo aprendido, com data até 10 dias do vencimento e valor dentro de 10% do previsto. Casar só pelo nome nunca dá baixa sozinho. Sem vínculo aprendido, a primeira vez é sempre da pessoa.

## Baixa com lançamento

A baixa com lançamento faz, nesta ordem:

1. confere que o lançamento é candidato da ocorrência;
2. grava no lançamento a conta que ele pagou (livro, credor, descrição e ocorrência);
3. grava no lembrete a ocorrência baixada e o pagamento (lançamento, data, valor, descrição, conta, automático ou não, ocorrência anterior);
4. aprende o vínculo: o padrão da descrição sem números e o favorecido, quando houver;
5. quando pedido, troca o valor previsto pelo valor pago.

A baixa sem lançamento continua como hoje.

"Não é este" guarda o lançamento como recusado para o lembrete. Ele deixa de ser sugerido e de dar baixa automática.

"Desfazer" vale para a última baixa com lançamento: volta a ocorrência anterior, tira o vínculo do lançamento e o marca como recusado. O padrão aprendido continua.

## Contrato

| Rota | O que faz |
| --- | --- |
| `GET /cashbook/lembretes` | Cada item ganha `sugestao` (lançamento, motivo `vinculo` ou `credor`) e `ultimoPagamento` |
| `GET /cashbook/lembretes/candidatos` | Livro, credor e descrição. Devolve a ocorrência e até 30 candidatos |
| `POST /cashbook/lembretes/baixa` | Aceita `movimento` (`pk` e `sk`) e `atualizarValor` |
| `POST /cashbook/lembretes/recusar` | Livro, credor, descrição e `movimento` |
| `POST /cashbook/lembretes/desfazer` | Livro, credor e descrição |

O lançamento do extrato traz `lembrete` (livro, credor, descrição e ocorrência) quando pagou uma conta a vencer.

## Dados

O lembrete ganha `vinculo` (até 5 padrões e o favorecido), `pagamentos` (os 12 últimos) e `recusados` (até 50 ids de lançamento). O movimento ganha `lembrete`. Item antigo continua legível.

A busca de candidatos é `Query` nas partições do livro dos meses da janela. O job lê os lembretes por livro e os lançamentos dos meses da janela. Nada usa `Scan`.

## Riscos

Descrição que muda todo mês, como Pix com o nome do recebedor, não repete o padrão; o favorecido cobre parte disso. Conta de valor variável, como luz, passa dos 10% e fica na sugestão ou na baixa manual. Lançamento pago por outro livro não aparece como candidato. Baixa automática errada é desfeita pela tela, e o lançamento não volta a ser sugerido.
