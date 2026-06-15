# ChargeGrid Intelligence — Sprint 2

## Integrantes

- Gabriel Jurado Nogueira — RM: 571236
- Guilherme Henrique de Almeida — RM: 568708
- Guilherme Garbelini — RM: 571150
- Mariana Carminato — RM: 573258
- Vinicius Torralles Ferreira Conduta — RM: 570911

## Sobre o projeto

O ChargeGrid Intelligence é uma proposta de sistema inteligente para gerenciamento de recarga de veículos elétricos em ambientes comerciais.

O objetivo da solução é transformar carregadores tradicionais em uma plataforma inteligente capaz de monitorar dados, controlar demanda energética, reduzir desperdícios e priorizar o uso de energia renovável.

## Problema

Com o crescimento da mobilidade elétrica, ambientes comerciais podem ter vários veículos carregando ao mesmo tempo. Isso pode gerar:

- Sobrecarga na rede elétrica;
- Aumento dos custos energéticos;
- Baixa eficiência no uso da energia disponível;
- Dificuldade de monitoramento dos carregadores;
- Pouco aproveitamento de energia solar.

## Solução proposta

A solução utiliza um dashboard conectado a uma lógica chamada Smart Charging Engine.

Esse mecanismo simula a distribuição inteligente de potência entre os carregadores, considerando:

- Quantidade de veículos conectados;
- Potência disponível na rede;
- Energia solar disponível;
- Prioridade de carregamento;
- Risco de alta demanda.

## Protótipo funcional

Nesta Sprint, foi desenvolvido um protótipo web funcional em HTML, CSS e JavaScript.

O protótipo permite:

- Visualizar potência da rede;
- Visualizar energia solar disponível;
- Adicionar e remover veículos;
- Simular carregadores ativos;
- Redistribuir automaticamente a potência entre os carregadores;
- Exibir alerta quando existe alta demanda;
- Simular aumento da energia solar disponível.

## Arquitetura da solução

```text
Usuário
  ↓
Dashboard Web
  ↓
Smart Charging Engine
  ↓
Distribuição de potência entre carregadores
  ↓
Redução de sobrecarga e melhor uso da energia
```

## Lógica do sistema

A simulação considera uma potência fixa da rede elétrica e uma quantidade variável de energia solar.

Quando novos veículos são conectados, o sistema recalcula automaticamente a potência distribuída para cada carregador. Caso existam muitos veículos conectados, o sistema exibe um alerta de alta demanda e ativa o balanceamento inteligente.

Nesta prova de conceito, a inteligência artificial foi representada por regras de decisão simples. Em uma versão futura, essas regras poderiam ser substituídas por modelos de IA capazes de prever horários de pico e otimizar a distribuição energética.

## Sustentabilidade

A sustentabilidade está presente na priorização do uso de energia solar e na redução de desperdícios energéticos.

Ao redistribuir a potência entre os carregadores e evitar picos de demanda, o sistema contribui para:

- Menor sobrecarga da rede elétrica;
- Melhor aproveitamento de energia renovável;
- Redução de desperdício;
- Incentivo à mobilidade elétrica sustentável.

## Tecnologias utilizadas

- HTML
- CSS
- JavaScript
- GitHub
- YouTube

## Como executar

1. Abra o arquivo `index.html` em qualquer navegador.
2. Use os botões da tela para simular:
   - Entrada de novos veículos;
   - Remoção de veículos;
   - Aumento da geração solar;
   - Redistribuição automática de potência.

## Vídeo de demonstração

Link do vídeo no YouTube:

`https://youtu.be/CWKiFh6vI1I`

## Observação

Este projeto é uma prova de conceito funcional. Ele não representa uma integração real com carregadores físicos, mas sim uma simulação técnica da lógica de balanceamento inteligente de energia proposta para o ChargeGrid Intelligence.
