---
n: 22
title: "O que o agente provou antes do merge virar produção"
excerpt: "Um fuzz com 9.325 comparações deu zero diferenças. Só valeu porque o agente mostrou que a comparação consegue falhar. Depois o merge virou deploy em produção, e algumas coisas ficaram sem prova."
tags:
  - ia
  - agentes
  - ferramentas
date: 10 dez 2026
read: 6 min
cover: /images/ensaios/prova-antes-do-merge-capa-pt.png
---

9.325 comparações entre o código antigo e o novo. Zero diferenças. Aí o agente mexeu num limite de pontuação em +1 e apareceram 24.

Esse segundo número é o que dá valor ao primeiro. Nesta edição conto o que o meu agente provou antes de dois merges no sábado, 5 de dezembro de 2026, e o que ficou sem prova.

## O risco: mexer no que já funciona

Pedi para um agente colocar ramificação no quiz de qualificação de um dos meus SaaS. O quiz passou a desviar por resposta e por pontuação, com até 5 regras. O limite subiu de 20 para 30 perguntas. Entraram também um painel de caminhos e um relatório do quiz.

O risco era simples. Todo quiz que já existe tem que se comportar igual, e toda execução salva tem que seguir para o mesmo passo de antes.

## A prova: um fuzz diferencial

O PR afirma que toda definição e todo estado de execução existentes dão o mesmo resultado na função que calcula o próximo passo do quiz. Para provar isso, o agente rodou um script. Ele chamou a função antiga, a que está na main, e a nova com as mesmas entradas, inclusive estados sem histórico de passos, e comparou os resultados.

Foram 9.325 comparações e 0 divergências.

O script não foi para o repositório. Só o resultado está no corpo do PR. Você não consegue reproduzir essa execução.

## O controle negativo e o 24

Um zero só vale se a comparação consegue enxergar diferença. Uma comparação quebrada também daria zero. Por isso o agente fez um controle: mexeu em +1 o limite de pontuação das regras de score e rodou de novo. Apareceram 24 divergências.

Esse +1 foi no limite de pontuação das regras de score. Não foi no limite de perguntas, que é o que subiu de 20 para 30.

Agora o zero tem significado. A mesma comparação que acusa 24 quando o código muda não acusou nada com o código real.

> Um "tudo certo" do agente não vale nada se ninguém viu a checagem falhar.
>
> — tese da edição

## A revisão cruzada e as decisões registradas

Depois o Codex, de outro provedor, revisou o código. Ele achou 7 correções, e o agente aceitou as 7. Três exemplos.

O id de uma pergunta nova reaproveitava o id de uma pergunta apagada e herdava a contagem antiga. A contagem de "pararam aqui" ignorava execuções que falharam depois de uma resposta. E ids de pergunta como constructor e __proto__ caíam no protótipo do objeto. A correção usou Map e Object.hasOwn.

No commit final, os gates passaram de novo: 420 testes no core, 1.266 no server, 159 e2e e a verificação de evidências completa. O PR entrou na main às 09:19.

O agente também registrou 10 decisões, de R1 a R10. Cada uma vem com o custo se estiver errada.

## A virada: merge na main vira produção

Às 10:32 eu fiz o merge do PR seguinte. Desde então, todo push na main roda um workflow em 3 passos.

![O fluxo: fuzz diferencial, controle com limite de pontuação +1, merge, checagens, deploy e smoke test](/images/ensaios/prova-antes-do-merge-fluxo-pt.png)

Primeiro as checagens: instalação travada, check e test, sem segredo. Depois o deploy: build, migração do banco de produção e os dois apps. Por último o smoke test. O health check responde 200, uma rota de desenvolvimento responde 404, um webhook sem assinatura responde 401 e o domínio de links responde 404. Os deploys entram em fila e nenhum cancela o que já está rodando.

Não existe botão de deploy. Um merge na main, inclusive de PR feito por agente, vira produção, e a migração roda antes do código novo. Por isso as migrações precisam continuar aditivas. O PR listou esse risco. Listou também que uma etapa do workflow só seria provada na primeira execução real e que os passos manuais de notas de versão continuam manuais.

A prova que o agente me deve antes do merge muda de natureza. Antes, a pergunta era se o comportamento mudou. Agora também é o que acontece quando isso roda sozinho em produção.

## A dúvida da migração

No CI não tem ninguém para responder "aplicar estas migrações?". Se a ferramenta de deploy esperasse uma resposta, o workflow ficaria parado.

O agente leu o código da ferramenta de deploy. Em ambiente não interativo ou em CI, a confirmação assume "sim". Depois ele rodou as migrações localmente com CI=true, num banco vazio. As 17 migrações foram aplicadas sem nenhuma pergunta.

Isso mostra que a confirmação não trava o CI. Não mostra que as migrações funcionam no banco de produção. A execução foi local, num banco vazio, e o PR diz que não foi testado contra o banco remoto. Depois do merge, o workflow rodou e passou, smoke test incluído.

Às 13:01 entrou o primeiro PR de produto nesse pipeline. O corpo dele avisa: fazer merge é deploy em produção. Ele trazia uma migração só aditiva, com uma tabela nova e uma coluna anulável.

Para esse PR o agente fez uma prova de blast radius. A checagem vem do pstack, da Lauren (poteto). Um script temporário importou o adaptador de envio da versão nova e o da main, e comparou o pedido HTTP, o resultado interpretado e a rota. Em 5 de 5 casos sem a funcionalidade nova, o resultado foi idêntico. Um controle mostrou o corpo novo só quando a funcionalidade nova está em uso. O deploy desse merge também terminou em sucesso.

## O que ficou sem prova

O script do fuzz não está no PR, só o resultado. Eu escrevo que o agente rodou um script, não que a prova está no repositório.

No PR do quiz, as seções de blast radius e de verificação foram escritas antes dos commits de correção da revisão cruzada. Ninguém as refez depois. Os gates rodaram de novo, as seções não. A etapa de verificação no app foi pulada nesse PR, a pedido meu.

No PR do deploy, a revisão do Codex não rodou, porque o sandbox dela não conseguiu criar user namespaces. Abri o PR sem a revisão, por decisão minha. O e2e não roda no CI, só check e test. A verificação no app ficou como não aplicável, porque o diff tinha só CI e docs. E as 17 migrações rodaram só localmente, num banco vazio. Nenhuma foi testada contra o banco de produção, e eu não afirmo que a migração foi provada em produção.

No PR do produto, a revisão do Codex rodou por um caminho alternativo: o diff foi enviado no prompt, em modo só leitura, sem executar comandos. Foram 2 rodadas e 9 correções, e 1 achado menor continua em aberto. O blast radius não foi reexecutado depois dessas correções. A verificação no app foi pulada por decisão do agente, numa sessão sem interação, não minha. O fluxo real da funcionalidade nova com o provedor externo ainda não foi testado. Eu não digo que ela funciona em produção.

## Resumindo

O zero de 9.325 comparações só tem valor por causa do 24 do controle, e o +1 foi no limite de pontuação, não no de perguntas. No mesmo dia, o merge na main passou a rodar checagens, deploy e smoke test sozinho. As 17 migrações rodaram só num banco local vazio, e nenhuma foi testada contra o banco de produção. Também ficaram sem prova o fluxo real da funcionalidade nova com o provedor externo e o script do fuzz, que não está no repositório.
