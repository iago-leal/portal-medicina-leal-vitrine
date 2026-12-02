# 07. Vários escritórios com cota de créditos debitada de forma atômica

- **Status:** aceita
- **Data:** 2026-04

## Contexto

O portal nasceu para uma clínica e virou produto B2B: escritórios parceiros passaram a usá-lo, pagando por paciente cadastrado. Isso exige isolamento estrito entre escritórios e um débito de crédito que não cobre em dobro nem deixe saldo negativo quando vários processos atendem ao mesmo tempo.

## Decisão

- Cada escritório é um **inquilino**: usuários, médicos e pacientes carregam o identificador do seu inquilino, e toda consulta o filtra. Um valor inválido de inquilino nega o acesso (falha fechada). O inquilino da própria clínica não tem limite nem pode ser desativado.
- O saldo é debitado por **uma única instrução condicional no banco**, que só altera quando há saldo e cuja contagem de linhas afetadas diz se o débito ocorreu. Não há leitura seguida de escrita.
- Cobra-se por **paciente criado**, não por consulta, para que uma nova tentativa não gere cobrança dupla. A exclusão pelo próprio escritório devolve o crédito, e cada movimento fica no extrato.
- Migrações de banco apenas aditivas.

## Consequências

- Isolamento e atomicidade são verificados por testes, e a integração contínua roda o teste de isolamento separado.
- Limite reconhecido: o modelo atual atende bem a escritório de um só usuário; escritório com equipe própria exigirá distinguir papéis dentro do inquilino.
