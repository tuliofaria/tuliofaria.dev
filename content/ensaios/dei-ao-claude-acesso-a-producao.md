---
n: 20
title: "Dei ao Claude acesso à produção. A barreira está no banco."
excerpt: "Dei ao Claude um caminho até o banco de produção de um dos meus SaaS, sem vazar dado pessoal. A barreira está no banco, não no prompt. O clique real no consentimento e a conexão no claude.ai ainda não foram testados."
tags:
  - ia
  - ferramentas
date: 30 nov 2026
read: 6 min
cover: /images/ensaios/mcp-readonly-capa-pt.png
---

Dei ao Claude um caminho até o banco de produção de um dos meus SaaS, sem vazar dado pessoal.

O jeito mais comum de fazer isso é pedir para o modelo ter cuidado, e torcer para o prompt segurar. Eu fiz o contrário. A barreira está no banco, não no prompt.

O uso previsto é este: os root admins analisam a produção pelo claude.ai, através de um servidor MCP só de leitura, que só enxerga um conjunto de views seguras.

## Dois pull requests, de propósito

Isso saiu em dois pull requests, de propósito. O primeiro é só de banco: um schema de views seguras, um script de permissões e testes para essas views. Nenhum código da aplicação entra nesse pull request. O segundo é o servidor MCP, que lê através dessas views.

## As views

São 29 views sobre as tabelas de produção. Cada view lista as colunas uma a uma, para que uma coluna nova nunca vaze sozinha. Senha, CPF, e-mail e telefone ficaram de fora de propósito, junto com outros campos pessoais, como data de nascimento, identificadores de pagamento, última localização e conteúdo de mensagem.

Uma role de banco dedicada, criada por um script idempotente, recebe uso do schema das views e SELECT nelas, e nada no schema público. Os testes quebram se alguma view expuser uma coluna proibida. Eles também conferem o conjunto exato de views, que a role não lê uma tabela pública da aplicação, e que ela não escreve através de uma view.

A verificação foi local, no Postgres: a migration aplicou, o script de permissões rodou duas vezes, e os testes das views passaram 5/5. Repeti isso no CockroachDB v26.2.5, a mesma versão da produção. A migration aplicou limpa, o script rodou duas vezes, um SELECT numa view funcionou com a role só de leitura, e um SELECT numa tabela pública da aplicação foi negado.

![O fluxo: claude.ai, servidor MCP só de leitura, views seguras e o banco de produção](/images/ensaios/mcp-readonly-fluxo-pt.png)

## O servidor MCP

Toda ferramenta lê por um pool de banco dedicado, com essa role só de leitura, sobre as views do primeiro pull request. Essa é a única fronteira de dado pessoal. Cada consulta roda numa transação READ ONLY, com limite de 15 segundos, e no máximo 500 linhas por resposta.

São 16 ferramentas, todas marcadas só de leitura. Uma delas executa SQL só de leitura e devolve colunas, linhas, a quantidade de linhas e um sinal de truncamento. Há também uma ferramenta que descreve o schema, para o modelo saber o que pode perguntar.

O acesso é só de root admin, e a pessoa não pode estar desativada. Essa checagem roda de novo na aprovação, na emissão e na renovação do token, e em cada requisição do MCP. Os redirects só vão para claude.ai, claude.com e localhost. A página de consentimento mostra o host de destino e leva cabeçalhos contra framing.

Os tokens usam um segredo JWT próprio, que precisa ser diferente do segredo da aplicação, e isso é imposto. O token de acesso dura uma hora, o de renovação dura 30 dias.

Aceitei alguns limites. Dentro de 60 segundos, o código de autorização pode ser usado mais de uma vez. A rotação do token de renovação não invalida o anterior. Para revogar o acesso, o caminho é tirar a pessoa da lista de root admins, desativar o usuário, ou trocar o segredo.

## O que foi testado, e o que não foi

O typecheck do pacote da API passou. A suíte do MCP passou 99/99 testes, no Postgres e no CockroachDB, na mesma versão da produção. A suíte completa da API teve 3 falhas, todas já existentes no master. Esse trabalho não deixou a suíte do monorepo inteira verde.

O caminho de ponta a ponta, com o app web local, foi conferido com curl: registro, autorização, aprovação, token, renovação, inicialização, a lista das 16 ferramentas e uma consulta SQL só de leitura. Um POST sem autenticação no endpoint do MCP voltou 401.

Uma revisão pegou um campo que faltava: a ferramenta de SQL só de leitura omitia a quantidade de linhas mesmo quando devolvia uma linha. Depois do ajuste, ela devolve essa quantidade junto com as colunas, as linhas e o sinal de truncamento. A suíte do MCP ficou 99/99 de novo.

O que ainda não foi testado: o clique real na tela de consentimento e adicionar o conector no claude.ai. A página de consentimento também não tem teste automatizado, e ainda não há testes para um token com emissor ou audiência errados. Eu ainda não usei isso ao vivo, numa sessão real no claude.ai. O caminho previsto está descrito, e o de ponta a ponta foi conferido com curl.

> A barreira está no banco, não no prompt.
>
> — tese da edição

## O que eu levo disso

Se você vai dar a uma IA algum caminho até a produção, não peça para o prompt segurar o que o banco já pode recusar. Coloque a barreira no banco, com views que listam as colunas uma a uma, uma role que só lê essas views, e testes que quebram quando isso escapa.

A pergunta que fica: se você fosse liberar uma IA para consultar o banco de produção amanhã, onde colocaria a barreira, no prompt ou no banco?
