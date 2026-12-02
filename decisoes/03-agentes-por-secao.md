# 03. Vários agentes de IA, com modelos de custo diferente e entrega parcial

- **Status:** aceita
- **Data:** 2026-10

## Contexto

Um único pedido longo a um modelo grande era lento e, uma vez, estourou o limite de tempo da geração com as seções já escritas, descartando o trabalho. Além disso, nem toda seção exige o mesmo esforço de raciocínio.

## Decisão

O relatório é produzido por agentes especializados: um **rascunhista** que organiza a transcrição, **sete escritores**, um por seção, que trabalham em paralelo, e um **revisor** que confere o conjunto e pede correções em ciclos limitados. Cada agente pede um perfil de modelo:

- **rápido** (modelo menor) para as seções mais objetivas, como identificação, exames, diagnósticos e condutas;
- **forte** (modelo maior) para as seções que exigem argumentação, para o revisor e para toda correção que ele pedir.

Se o tempo esgota durante a revisão, com as sete seções já escritas, o relatório é entregue marcado como parcial, e a tela avisa que a revisão automática não terminou. O progresso é guardado em um ponto de retomada, que é descartado se a entrada mudar.

## Consequências

- O tempo total cai e o custo acompanha a dificuldade de cada seção.
- A revisão humana continua obrigatória: o aviso de parcial só diz que a conferência automática foi menor.
- O prompt de cada agente é um arquivo próprio, sem dado de paciente, o que permite revisar e testar cada papel isoladamente.
