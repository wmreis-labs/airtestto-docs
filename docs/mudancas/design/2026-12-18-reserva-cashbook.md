# Design: plano de reserva no cashbook

**Status:** vigente
**Data:** 2026-12-18
**ADR:** [plano de reserva pelo saldo informado e pelos aportes do extrato](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-12-18-plano-de-reserva/)
**Design da tela:** [Reserva no painel](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-18-reserva-admin/)
**Feature:** [airtestto #34](https://github.com/wmreis-labs/airtestto/issues/34)

## Objetivo

Responder, para o livro Milton e um mês: qual é a meta de reserva, quanto há na reserva, quanto falta, quanto foi aplicado e resgatado no mês e quanto do resultado do mês sobra para investir.

## Fora deste desenho

Posições de investimento pela Pluggy, rendimento, corretora e sugestão de ativo. Reserva dos livros WMREIS, TESTTO e MIRALIS. A regra de receita e despesa é a do [painel](2026-12-10-caixa-pluggy-cashbook.md) e não muda.

## Dado

O plano fica na tabela `CashbookConta`, numa partição própria que não se mistura com as contas:

| Campo | O que é |
| --- | --- |
| `pk` | `<tenant>#reserva` |
| `sk` | o livro (`Milton`) |
| `saldo` | saldo da reserva informado, em reais, maior ou igual a zero |
| `data` | data desse saldo (`AAAA-MM-DD`), até hoje |
| `meses` | meses de despesa da meta, inteiro de 1 a 24 |
| `atualizadoEm`, `atualizadoPor` | quando e quem gravou |

## Cálculo

Os movimentos que contam são os do livro que entram no painel: `confirmado`, com tipo, sem `ignorar` e sem duplicata.

1. **Despesa média.** Média da despesa real dos 12 meses anteriores ao mês escolhido, só dos meses que têm algum movimento no livro. Sem nenhum mês com movimento, a média e a meta ficam `null`.
2. **Meta.** `meses × despesa média`, arredondada em centavos.
3. **Reserva numa data.** `saldo` informado mais `−valor` de cada movimento `investimento` com `data` depois da data do saldo e até a data pedida. Aporte tem valor negativo e soma; resgate tem valor positivo e tira. Se a data pedida é anterior à data do saldo, os movimentos entre as duas datas são desfeitos no sentido contrário.
4. **Reserva no começo e no fim do mês.** A reserva no dia anterior ao primeiro dia do mês e no último dia do mês.
5. **Aportes e resgates do mês.** Soma das saídas `investimento` (em valor positivo) e soma das entradas `investimento` do mês.
6. **Falta.** `max(0, meta − reserva)`, no começo e no fim do mês.
7. **Resultado.** O resultado real do livro no mês, igual ao do painel.
8. **Sobra.** `max(0, resultado − falta no começo do mês)`.

Sem plano gravado, a rota devolve a despesa média e o resultado, e deixa os campos que dependem do saldo e de N como `null`.

## Contrato

As duas rotas usam a sessão do caixa, como as outras do `/cashbook`.

`GET /cashbook/reserva?mes=AAAA-MM`

- `mes` opcional; sem ele, o mês corrente de Brasília. Mês fora do formato: 400.
- Resposta:

```json
{
  "mes": "2026-12",
  "livro": "Milton",
  "plano": { "saldo": 10000, "data": "2026-11-30", "meses": 6, "atualizadoEm": "...", "atualizadoPor": "..." },
  "despesaMedia": 5200.5,
  "mesesNaMedia": 12,
  "meta": 31203,
  "reservaInicio": 10000,
  "reserva": 11500,
  "aportes": 2000,
  "resgates": 500,
  "faltaInicio": 21203,
  "falta": 19703,
  "resultado": 3500,
  "sobra": 0
}
```

`PUT /cashbook/reserva`

- Corpo `{ "saldo": number, "data": "AAAA-MM-DD", "meses": number }`, com os limites do Dado. Campo fora do limite ou desconhecido: 400. Data no futuro: 400.
- Grava o plano do livro Milton e devolve o mesmo formato do `GET` para o mês corrente.

## Casos

- Plano gravado depois do mês pedido: a reserva desse mês é calculada para trás a partir do saldo.
- Movimento `investimento` reclassificado ou marcado como duplicata muda a reserva na próxima leitura; nada fica gravado.
- Mês sem movimento no livro: resultado zero, sobra zero.
