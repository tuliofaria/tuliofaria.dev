---
n: 21
title: "Subi um backfill, rodei na produção e apaguei no mesmo dia."
excerpt: "Subi um backfill de uso único em um dos meus SaaS, rodei na produção e apaguei no mesmo dia. O extrator preferia não reconhecido a um parse arriscado. O número depois da rodada inclui o que o suporte preencheu na mão; eu não sei a divisão."
tags:
  - ferramentas
  - ia
date: 4 dez 2026
read: 6 min
cover: /images/ensaios/backfill-descartavel-capa-pt.png
---

Subi um backfill de uso único em um dos meus SaaS, rodei na produção e apaguei no mesmo dia.

O pagamento de cada oportunidade era um campo de texto livre mais um número de destaque. Ninguém conseguia dizer se uma loja pagava bem em relação a oportunidades parecidas.

Eu estruturei o pagamento e coloquei, no admin, uma comparação anônima com lojas próximas. Isso é a fase 1. A visão para as lojas ainda não saiu.

## O pagamento estruturado

Quatro campos, nas oportunidades e nos templates: um valor fixo, uma faixa de taxa, com mínimo e máximo, e um mínimo garantido. O número de destaque, aquele que as pessoas já viam, agora é derivado no servidor: o maior entre o valor fixo e o mínimo garantido, ou zero se não houver mínimo garantido.

A comparação no admin busca lojas da mesma região, no mesmo tipo de dia, com início próximo, nos últimos 60 dias. Só aparece quando há pelo menos cinco lojas distintas. A resposta nunca traz nome de loja, id ou valor individual. Isso é só para admins. O lado da loja ainda não saiu.

## A ferramenta

O desenho e o plano começaram na noite de 1 de dezembro de 2026. A ferramenta em si subiu, rodou na produção e foi apagada no dia 2. O pull request da funcionalidade inteira, o pagamento estruturado, a comparação, a interface e o backfill, deu +4.701/−105 linhas. Isso não é o tamanho do backfill, e não foi escrito em um único dia.

Montei um extrator conservador sobre o texto antigo do pagamento. Ele prefere "não reconhecido" a um parse arriscado. Foi conferido contra textos reais da produção. Eu não vou reproduzir esses textos aqui.

O alcance era os templates ativos e as oportunidades dos últimos 90 dias.

Uma simulação montava uma tabela filtrável e um CSV para o suporte revisar. Aplicar era dois cliques, em lotes de 200.

Ele só escrevia os quatro campos estruturados, e só onde o valor estruturado ainda estava vazio e o texto não tinha mudado. Se o valor derivado não batia com o número de destaque já gravado, ele pulava a linha. E nunca escrevia esse número de destaque. Nunca sobrescrevia um valor já estruturado, e nunca sobrescrevia o número de destaque.

As linhas não reconhecidas, ou que não batiam, o backfill nunca escrevia. Um ajuste seguinte colocou, em cada linha da simulação e numa coluna do CSV, um link para a página do template ou da oportunidade, para o suporte abrir cada uma e preencher o pagamento na mão.

![O fluxo: parse conservador, revisão do CSV, lotes de 200, conferência e exclusão](/images/ensaios/backfill-descartavel-fluxo-pt.png)

## A rodada, a conferência e a exclusão

O backfill rodou na produção no dia 2 de dezembro de 2026. O suporte preencheu na mão o que restou.

Antes de abrir o PR que apagava a ferramenta, eu conferi o resultado pelo [MCP só de leitura](https://tuliofaria.dev/ensaios/dei-ao-claude-acesso-a-producao) que eu descrevi no ensaio anterior. Todos os 430 templates ativos, e todas as 3.370 oportunidades dos últimos 90 dias, estavam com o valor estruturado preenchido. Registros novos e editados já nascem com os campos estruturados, então não restava nada para a ferramenta fazer.

Esse número é o estado depois do backfill e depois dos preenchimentos manuais. Eu não sei quantas linhas o backfill escreveu e quantas o suporte preencheu na mão.

Aí eu apaguei a ferramenta: a tela nas configurações do admin e o link, a operação que aplicava, a lógica do backfill, o extrator de texto livre, que só o backfill usava, e os testes deles. O PR deu +11/−1.046. O código continua no histórico do git.

## O que foi testado, e o que não foi

Os testes do pacote shared passaram 144, na suíte completa daquele pacote. No pacote da API, uma suíte recortada em volta dessa mudança passou 1.203 testes. Isso não é a suíte completa da API, nem a do monorepo.

O typecheck ficou limpo em shared, api e web. O lint do web não trouxe erro novo.

No navegador, localmente, com um Postgres e uma região de teste com 7 lojas, eu conferi o cartão de comparação, o caso sem dados quando a loja está sozinha na região, e o caso que exclui a própria loja. Não exercitei no navegador o preenchimento a partir de um template, nem a edição inline de um registro antigo.

O PR da remoção conferiu o typecheck no pacote da API e no app web, o lint limpo na página de configurações, e que o admin já não listava o link do backfill.

> Se a ferramenta é de uso único, ela some no mesmo dia em que rodou.
>
> — tese da edição

## O que eu levo disso

Prefiro deixar uma linha como não reconhecido a arriscar um parse ruim. E, se a ferramenta só precisava rodar uma vez, ela não devia ficar no código. Eu montei, rodei, conferi e apaguei 1.046 linhas no mesmo dia.

A pergunta que fica: se você fosse subir um backfill na produção amanhã, o que aconteceria com a ferramenta no fim do dia?
