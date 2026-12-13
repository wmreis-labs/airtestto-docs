# Design: caixa com o histórico do v7 e a coleta da Pluggy

**Status:** vigente
**Data:** 2026-12-10
**ADR:** [caixa recebe o histórico do v7 e se mantém pela Pluggy](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-12-10-caixa-pela-pluggy/)
**PRD:** [caixa pessoal e profissional](https://wmreis-labs.github.io/wmreis-docs/mudancas/prd/2026-09-27-caixa-pessoal-profissional/)
**Feature:** [airtestto #543](https://github.com/wmreis-labs/airtestto/issues/543)

## Objetivo

O `cashbook` passa a guardar o caixa no nível do SQLite v7: grupo, categoria, favorecido, evidência, parcela e os estados do cartão. O histórico do v7 entra uma vez. A partir daí, a Pluggy mantém as contas pessoais em dia sem upload. A API entrega o extrato filtrado, o painel por grupo, a revisão com evidência e as contas com saldo e conexão.

## Fora deste desenho

As telas estão em [Caixa pela Pluggy no admin](https://wmreis-labs.github.io/admin-docs/mudancas/design/2026-12-10-caixa-pluggy-admin/). A conta do `bank` e o vínculo com o livro continuam em [Conta do bank](2026-10-18-conta-bank-cashbook.md). A coleta do Inter continua como está, com o ajuste da WMREIS descrito em Inter da WMREIS. O lembrete continua em [Lembrete](2026-10-17-lembrete-cashbook.md). Webhook, alerta de consentimento e conciliação das contas a vencer ficam para depois (ver Próximos cortes). `financial` continua sendo o razão de imóvel e não recebe caixa pessoal.

## Fluxo

### Fase A: histórico e telas

1. O movimento e a regra ganham os campos novos (ver Dados). Movimento antigo continua legível.
2. Um script local lê o SQLite v7 em modo só leitura e grava pela carga do histórico, em lotes de até 2.000 linhas. Ele recebe uma tabela de correspondência, guardada fora do repositório, que diz em qual conta do `cashbook` entra cada uma das dez contas do v7: uma conta que já existe ou uma conta a criar. O `--dry-run` mostra essa tabela com banco, tipo e final do número, e a carga para se alguma conta do v7 ficar sem destino. A carga roda antes de registrar as conexões da Pluggy, para o vínculo achar as contas que já têm o histórico. Ela leva:
    - todos os lançamentos, inclusive as duplicatas, que ficam fora do painel;
    - o id da Pluggy (`fitid` com prefixo `pluggy:`) e, nas duplicatas, o lançamento original, que o v7 só registra no texto da evidência;
    - as situações do cartão;
    - as regras que se aplicam. A regra cujo padrão é um texto descritivo, e não um trecho da descrição, vai para a revisão;
    - os lembretes ativos, no formato do `Lembrete` que já existe.
3. `--dry-run` desfaz tudo e imprime, por mês e livro, receita, despesa e resultado do v7 (`vw_decisao`) ao lado do que a API devolve.
4. O upload ganha o parser da fatura PDF do cartão Inter. É a única fonte do cartão da WMREIS.

### Fase B: coleta pela Pluggy

1. O Milton registra cada conexão do Meu Pluggy pelo identificador (`itemId`), copiado do painel da Pluggy, porque o Meu Pluggy não lista itens pela API. Uma conexão é um banco. O registro busca as contas do item e devolve uma proposta de vínculo (ver Vínculo das contas). Nada é coletado antes de o Milton confirmar.
2. A cada 6 horas, a Lambda `Cashbook-ColetaPluggy`, com o cliente do pacote `pluggy`, lê as conexões ativas. Para cada conta: saldo, e transações de `/v2/transactions` com cursor numa janela móvel de 30 dias (no cartão, até um ano à frente, para as parcelas futuras). Publica `TRANSACTIONS_CAPTURED` e `BALANCE_CAPTURED` com `bankProvider = PLUGGY` nas filas do `bank` e do `cashbook`. Falha de uma conexão não para as outras. A execução registra só contagens: conexões lidas, transações novas e erros.
3. O pacote `pluggy` normaliza, antes de publicar (o `bank` ganha o provedor `PLUGGY` no registro de mappers):
    - o sinal do cartão;
    - a data no fuso de Brasília;
    - o valor na moeda da conta (`amountInAccountCurrency`) quando a compra foi em dólar;
    - pendente ou efetivado;
    - a parcela (`creditCardMetadata`);
    - fatura aberta ou do próximo ciclo.
4. O `cashbook` procura o movimento pelo id da Pluggy. Achou: atualiza o mesmo movimento, inclusive a data e a descrição de um pendente que efetivou. Não achou: tenta casar com o histórico (ver Casamento). Sem par: classifica e grava.
5. Reler agora chama a mesma leitura para uma conexão. O Meu Pluggy atualiza os itens sozinho a cada 24 horas e não aceita atualização manual; o botão não pede atualização ao banco.

### Vínculo das contas

A conta do caixa é a mesma antes e depois da Pluggy. O histórico do v7 e os lançamentos da Pluggy caem nela, e o casamento de duplicatas acontece dentro dela.

1. Para cada conta que a Pluggy devolve, a proposta traz banco (conector), tipo (conta corrente, poupança ou cartão), final do número e uma sugestão de destino.
2. A sugestão é a conta do caixa do mesmo livro com o mesmo banco, o mesmo tipo e o mesmo final do número. Só existe sugestão quando há exatamente uma candidata. A sugestão nunca é gravada sozinha.
3. Para cada conta, o Milton escolhe: uma conta do caixa que já existe, uma conta nova (o `cashbook` cria a conta no livro e a conta do `bank`) ou ignorar.
4. Ao confirmar, o vínculo fica gravado na conexão: cada conta da Pluggy aponta para o `contaId` do caixa. A coleta publica o evento com o `bankAccountId` dessa conta do caixa, e o `cashbook` acha a conta pelo vínculo que já existe, sem regra nova. A conta do `bank` não troca de provedor.

    !!! note "Mudou na entrega"
        O desenho anterior gravava `providerKey: PLUGGY` e `providerAccountId` na conta do `bank`. Na entrega ([airtestto #567](https://github.com/wmreis-labs/airtestto/pull/567)) o vínculo ficou na conexão, para a conta do `bank` continuar a mesma do histórico e da coleta do Inter.
5. Uma conta da Pluggy pode estar ligada a uma só conta do caixa, e uma conta do caixa a uma só conta da Pluggy.
6. Conta ignorada não é coletada. Conta que aparece depois na Pluggy (um cartão novo, por exemplo) fica como Sem vínculo na conexão e não é coletada até o Milton decidir.
7. Desfazer o vínculo para a coleta daquela conta. Os movimentos já gravados ficam.

### Inter da WMREIS

Hoje a coleta horária do Inter não sabe de qual empresa é cada conta. O agendamento chega sem tenant, e todas as contas Inter saem com o mesmo tenant padrão. A conta da WMREIS usa o segredo da TESTTO quando vem de `INTER_CONTA_CORRENTE_WMREIS`. O `bank` aceita listar contas de outra organização por `organizationId` e lista o extrato só pelo id da conta, sem conferir o tenant. O `cashbook` grava no tenant que vem no evento, então a captura do Inter não chega ao livro WMREIS do tenant `admin`.

O corte:

1. Cada integração de `INTER_INTEGRACOES` ganha `tenant`. A integração `wmreis` tem segredo próprio (`airtestto/inter-wmreis/<env>`, com o certificado e as credenciais da WMREIS) e `tenant: admin`. A coleta agendada publica cada conta com o tenant da integração dela, e não o da requisição. O caminho legado `INTER_CONTA_CORRENTE_WMREIS` sai.
2. O número da conta corrente fica no segredo da integração, não em variável do CDK nem no repositório.

    !!! note "Mudou na entrega"
        Na entrega ([airtestto #568](https://github.com/wmreis-labs/airtestto/pull/568)), a conta da WMREIS é identificada pelo id da conta do `bank` (`accountId`), que fica no CDK por ambiente. O evento sai com esse id, e o `cashbook` acha a conta do livro WMREIS pelo vínculo que já existe. O certificado da WMREIS é de uma conta só, então o header `x-conta-corrente` não é preciso; se for, ele vem do campo opcional `contaCorrente` do segredo. O número da conta não fica no CDK, no repositório nem no log. Uma integração que falha não para a coleta das outras.
3. O `bank` só devolve conta, saldo e extrato do próprio tenant. `organizationId` de outro tenant é recusado, e a consulta por id de conta confere o tenant. Assim, o Hostto não vê a conta da WMREIS mesmo conhecendo o id.

    !!! note "Mudou na entrega"
        Conta de outro tenant responde 404 em dados, extrato, saldos e resumo; `organizationId` de outro tenant responde 403. As rotas de extrato, saldos e resumo passaram a ler a tabela de contas para conferir o tenant ([airtestto #569](https://github.com/wmreis-labs/airtestto/pull/569)).
4. No tenant `admin`, a conta Inter da WMREIS fica ligada ao livro WMREIS no `cashbook`, pelo vínculo de [Conta do bank](2026-10-18-conta-bank-cashbook.md).
5. `GET /cashbook/contas` devolve, na conta Inter, a mesma `conexao` da Pluggy com `provedor: INTER`: `status`, `ultimaLeitura` e o último erro, sem dado pessoal.

    !!! note "Mudou na entrega"
        O status vem da última leitura de saldo da conta: `conectada` quando a leitura tem até três horas; `erro` com `LEITURA_ATRASADA` quando é mais antiga; e `erro` com `SEM_LEITURA` quando não há leitura. Vale para as contas correntes Inter dos livros TESTTO, WMREIS e MIRALIS. A conta Inter não tem Reler agora; a coleta roda a cada hora e lê o mês corrente.

Configurar o segredo em dev e em produção é passo do Milton, porque o certificado e as credenciais são da empresa. Produção continua com OK separado.

### Casamento

O id da Pluggy resolve o que já tem vínculo gravado pela carga. Sem vínculo, o casamento usa, por conta, um multiconjunto de data, valor e número da parcela, que é o método que o importador do v7 já usa entre arquivos. A conta corrente casa na mesma data. O cartão aceita até 45 dias de distância e exige a mesma parcela, porque o arquivo põe a parcela no mês da compra e a Pluggy no mês da parcela. O lançamento de arquivo continua o original, e o da Pluggy fica duplicata com o vínculo.

### Classificação

A ordem é:

1. Regra gravada pela pessoa.
2. Favorecido já classificado: mesma contraparte por CPF/CNPJ ou nome.
3. Evidência da Pluggy: CNPJ e CNAE do estabelecimento, MCC do cartão, categoria e contraparte do Pix.
4. Heurística atual.
5. Revisão, quando a confiança fica abaixo do mínimo.

Cada movimento grava a fonte da classificação. O v7 confirmado é o conjunto de teste: a meta é acertar tipo e grupo em pelo menos 95%. Nome de loja e de pessoa é dado da regra e da memória, não código.

A camada 2 usa uma memória na partição `tenant#memoria`: para cada chave (CNPJ ou nome da contraparte, ou a descrição sem parcela e números), a contagem de cada tipo, grupo e categoria já confirmados. Ela decide quando o rótulo mais frequente tem pelo menos 80% das ocorrências. Cada confirmação da revisão ensina a memória, e um script a refaz a partir dos confirmados.

Resultado na entrega, nos 3.547 confirmados do v7, classificando em ordem de data só com o que veio antes: 67% confirmados sozinhos, com 99,6% de acerto em tipo e grupo. O resto vai para a revisão. A categoria da Pluggy não entra nessa medida, porque o v7 não a guarda.

## Contrato

Rotas novas ou alteradas regeneram o OpenAPI no mesmo commit da stack e são copiadas para este site.

- `POST /cashbook/historico`: aceita os campos novos do movimento, as situações do cartão, `duplicata`, o id da Pluggy e o vínculo com o lançamento original. Aceita regras e lembretes numa carga separada. Continua com até 2.000 linhas por chamada e anos de 2024 a 2027.
- `GET /cashbook/movimentos`: `livro` e `mes` deixam de ser obrigatórios. Filtros: `livro`, `conta`, `de`, `ate`, `tipo`, `grupo`, `categoria`, `situacao`, `q` (texto) e faixa de valor, com `cursor`. Devolve os itens e os totais de entrada e saída do filtro. Duplicata fica fora, a menos que o filtro peça.
- `GET /cashbook/painel`: além do que já devolve, traz receita e despesa por grupo e categoria, por mês e livro. A classificar, Pix para pessoas e Entradas sem origem ficam em blocos próprios. Interno, retirada, fatura, investimento, patrimonial e empréstimo continuam fora do resultado.
- `GET /cashbook/revisao`: lista o que está em revisão e o que está confirmado nas categorias a classificar, com evidência, sugestão e motivo.
- `POST /cashbook/revisao/confirmar`: aceita tipo, grupo, categoria, favorecido e `aplicarAosIguais` (mesmo padrão de descrição ou mesma contraparte). Grava a regra.
- `GET /cashbook/contas`: cada conta traz `saldo`, `saldoEm`, no cartão `limite` e `faturaAberta`, e, quando vier da Pluggy, `conexao` com `status`, `consentimentoAte` e `ultimaLeitura`.
- `POST /cashbook/conexoes` e `GET /cashbook/conexoes`: registro e lista das conexões. O `itemId` volta mascarado. O registro devolve a proposta de vínculo: para cada conta da Pluggy, id, banco, tipo, final do número, situação (`sugerida`, `sem_vinculo`, `ligada` ou `ignorada`) e a conta do caixa sugerida.
- `PUT /cashbook/conexoes/{id}/vinculos`: grava a decisão de cada conta da Pluggy (`contaId` de uma conta existente, `nova` com nome e livro, ou `ignorar`). Recusa conta do caixa já ligada a outra conta da Pluggy. Devolve a conexão com as contas ligadas.
- `POST /cashbook/conexoes/{id}/reler`: relê uma conexão.

As rotas de conexão aceitam só OperadorPlataforma e Caixa.

## Dados

**Movimento.** Campos novos, todos opcionais:

| Campo | Conteúdo |
| --- | --- |
| `grupo` | Um dos grupos do v7 |
| `favorecido` | Nome da contraparte |
| `evidencia` | Texto curto: de onde veio a classificação ou o casamento |
| `parcela` | Número e total |
| `pluggyId` | Id da transação na Pluggy |
| `originalId` | Movimento original, quando este é duplicata |
| `fonteClassificacao` | `regra`, `favorecido`, `pluggy`, `heuristica` ou `pessoa` |

A `situacao` ganha `agendado`, `fatura_aberta`, `ciclo_seguinte` e `descarte`, além de `confirmado` e `revisao`. Só `confirmado` entra no painel.

O movimento da Pluggy ganha um item índice com a chave `tenant#pluggy#<pluggyId>`, que aponta para a partição e a chave do movimento. É assim que a busca pelo id não depende da data nem da partição de revisão.

**Regra.** Passa a gravar `grupo`, `categoria` e `favorecido`, além de `tipo` e do padrão.

**Conexão.** Item novo no `cashbook`, na partição `tenant#conexoes`: `itemId`, livro, conector, status, consentimento até, última leitura e último erro (sem dado pessoal). Guarda também a lista das contas da Pluggy com a situação de cada uma e, quando ligada, o `contaId` do caixa.

**Segredo.** `clientId` e `clientSecret` ficam no Secrets Manager em `airtestto/pluggy/<env>`. Nem o segredo nem o `itemId` entram no repositório, na variável de ambiente do CDK ou no log.

**Payload.** O payload cru da Pluggy não é gravado. A evidência guarda o resumo usado na classificação. CPF, CNPJ e número de conta saem mascarados na API.

## Riscos

- O Meu Pluggy tem limite mensal de atualização por CPF, sem valor publicado. A leitura periódica não pede atualização, mas a conexão pode ficar sem dado novo até o mês seguinte.
- O item volta com `LOGIN_ERROR` quando o consentimento de um ano expira. A coleta marca a conexão e segue com as outras. O alerta é corte posterior.
- A Pluggy pode restringir conexão de outro titular. Por isso a WMREIS fica no Inter.
- A carga depende do texto da evidência do v7 para achar o original de cada duplicata. Linha sem esse texto vira duplicata sem vínculo e aparece no relatório do `--dry-run`.

## Próximos cortes

- Webhook da Pluggy (`item/updated`, `transactions/created`) com validação de origem, mantendo a leitura periódica como rede.
- Alertas no sino: consentimento a vencer em 30 e 7 dias, e conexão com erro.
- Saldo contra os débitos dos próximos dias. A conciliação das contas a vencer com o débito real saiu em [Conciliação das contas a vencer](2026-12-13-conciliacao-lembrete-cashbook.md).
- Reserva e sobra da fase 3.
