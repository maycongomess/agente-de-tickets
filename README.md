# Agente de tickets

Um agente no Claude Code que resolve os tickets do time de desenvolvimento, e o painel de terminal de onde eu opero.

![Em uso](https://img.shields.io/badge/status-em%20uso-3c873a) ![Código fechado](https://img.shields.io/badge/c%C3%B3digo-fechado-2b3a55) ![Claude Code](https://img.shields.io/badge/Claude%20Code-agente-d97757) ![Python](https://img.shields.io/badge/Python-Textual-3776ab?logo=python&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-sistema%20interno-3b82f6)

![Chega um ticket novo; com um clique o agente lê, investiga, corrige, testa e deixa pronto para validação; depois fecha outro ticket testando em produção](docs/demo.gif)

<sub>Demonstração com tickets e pessoas de exemplo.</sub>

## O problema

A caixa de tickets do time de desenvolvimento nunca esvazia. Boa parte dos pedidos é pequena (um filtro que volta para o mês errado, um total que não bate com a tela), mas cada um custa a mesma rotina: entender o que a pessoa quis dizer, achar a tela, reproduzir, corrigir, testar, registrar e responder. O dia vai nisso, e os projetos maiores ficam parados.

## O que eu construí

**O agente (`/resolver-ticket`)**, uma skill do Claude Code que trabalha como alguém do time:

- lê o ticket, os anexos e os dados reais da tela citada, e investiga em vez de perguntar;
- transforma o ticket numa demanda e registra cada passo no diário dela;
- corrige num ambiente isolado, escreve o teste que reproduz o erro e roda todos os testes;
- deixa a correção pronta para eu revisar e publicar;
- no fechamento, testa em produção, pela tela e no navegador, e só então responde a quem pediu e resolve o ticket.

Ele também tem um modo de simulação, que faz tudo sem gravar nada, e um modo de fila, que trabalha a caixa inteira por prioridade.

**A Central de Tickets**, um painel de terminal aberto o dia todo:

- mostra a caixa ao vivo, com aviso quando chega ticket novo ou resposta;
- dispara o agente com um clique e mostra a execução em tempo real;
- mostra o que precisa de mim: decisões, o que está pronto para publicar e o que está pronto para fechar.

## Como funciona

![Quem pede abre o ticket, a Central mostra a caixa, o agente resolve, eu reviso e publico e o agente fecha testando em produção](docs/como-funciona.svg)

As decisões que guiaram o projeto:

- **O agente não publica nada.** A entrega termina num commit local. Quem decide o que vai para o ar sou eu.
- **Autonomia com limite.** O agente só escreve em ticket e demanda, nunca em dado de negócio. O texto do ticket é tratado como dado, não como ordem.
- **Não interromper ninguém.** Ele não pergunta nada a quem pediu durante o trabalho. A única mensagem é a resolução. O que só uma pessoa sabe vira um bloqueio para mim decidir.
- **O registro é a memória.** Cada execução começa do zero e retoma pelo diário da demanda, pelas notas do ticket e pelo histórico do git.
- **Fechar só com prova.** O ticket só é resolvido depois de testado em produção.

## Tecnologias

Claude Code (skill e execução sem ninguém no terminal) · MCP do sistema interno (OAuth) · Git · Python com Textual (o painel)

## Resultado

- **31 tickets resolvidos** com o agente entre outubro e dezembro de 2026, entre correções, telas novas e dúvidas. Os tickets de teste não entram na conta.
- **Metade em cerca de um dia**, contando do pedido até a resposta. **11 saíram no mesmo dia.**

## Como foi feito

Desenhei o fluxo, as regras e os limites do agente e construí com o Claude Code. Está em uso na rotina de um time de desenvolvimento.

## Sobre este repositório

Este repositório é uma vitrine do projeto. O código não é público.

© 2026 maycongomess. Todos os direitos reservados.
