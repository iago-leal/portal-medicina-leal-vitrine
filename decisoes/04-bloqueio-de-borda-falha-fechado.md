# 04. O bloqueio de borda das telas sensíveis falha fechado

- **Status:** aceita
- **Data:** 2026-10

## Contexto

Antes de servir cada tela, o frontend consulta o backend para saber quem é o usuário. Na versão inicial, qualquer falha nessa consulta (rede, reinício, resposta inesperada) deixava a tela passar, e o bloqueio era por lista de quem barrar: um perfil desconhecido entrava por omissão. A autoridade real sobre os dados sempre esteve no backend, mas servir a tela a quem não pode usá-la só produz erros e confusão.

## Decisão

Para as telas de recepção e de finanças, o bloqueio **falha fechado** e **admite por lista explícita**:

| Situação | Resultado |
|---|---|
| Identidade confirmada e perfil admitido | a tela é servida |
| Identidade confirmada, perfil não admitido (inclusive perfil desconhecido) | volta ao início com aviso de acesso restrito |
| Sessão inválida | vai ao login |
| Falha, outro status ou demora acima de 5 segundos | volta ao início com aviso de tela indisponível |

Cada recusa e cada falha gera uma linha de registro estruturada, sem credenciais e sem dado de paciente. A regra de quem entra é a mesma no bloqueio, no menu, na tela e no servidor, e um teste compara as listas dos dois lados.

## Consequências

- Papel novo ou desconhecido não ganha acesso por omissão.
- A falha do bloqueio deixa de ser silenciosa.
- Uma indisponibilidade do backend impede abrir essas duas telas, o que na prática perde pouco, pois elas dependem do mesmo backend para funcionar.
