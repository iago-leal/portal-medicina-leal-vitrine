# 06. Trilha de auditoria de leituras e alterações de dado de paciente

- **Status:** aceita
- **Data:** 2026-05

## Contexto

A LGPD (art. 37) exige que o controlador mantenha registro das operações de tratamento de dados pessoais. O registro de aplicação ia para a saída padrão, volátil e sem estrutura, e as métricas agregadas diziam quantos acessos houve, não quem acessou.

## Decisão

Uma tabela de auditoria **somente de acréscimo** registra cada leitura individualizada de dado de paciente (download, consulta de documentos, visualização do roteiro) e, numa segunda etapa, cada alteração (criação, escrita, exclusão, conclusão). Cada linha guarda data, usuário, perfil, ação e a pasta do paciente. Regras:

- o **vocabulário de ações é fechado**; ação desconhecida é gravada com prefixo de alerta, para o erro ficar visível;
- **a falha da auditoria nunca derruba a operação** (disponibilidade acima de rastreabilidade), mas incrementa uma métrica de falha, que alarma;
- ações administrativas têm trilha separada;
- uma rotina de retenção remove registros antigos pelo prazo configurado.

## Consequências

- A pergunta «quem leu ou alterou o caso X nesta data?» passa a ter resposta.
- A trilha mede o que foi instrumentado, e um teste de paridade impede que rota nova de dado sensível fique de fora sem ser notada.
