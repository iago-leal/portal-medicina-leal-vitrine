# 05. Registro imutável da consulta, gravado na aprovação

- **Status:** aceita
- **Data:** 2026-10

## Contexto

A transcrição da consulta era apagada na aprovação do relatório, junto com o rascunho. Se alguém contestasse o conteúdo, não haveria como conferir o que foi dito na consulta. A legislação de prontuário exige preservar os dados do atendimento e protegê-los contra alteração e destruição não autorizadas (Lei 13.787/2018 e resoluções do conselho profissional de medicina).

## Decisão

Na aprovação, antes de qualquer outra gravação, a transcrição vai para um arquivo de registro com cabeçalho (data e hora, quem aprovou, perfil, médico responsável e modalidade) e **impressão digital** criptográfica do conteúdo. O arquivo é criado completo e somente leitura. Uma transcrição diferente numa reaprovação gera um arquivo novo, numerado, sem tocar nos anteriores; a mesma transcrição não gera nada. Só o ato médico lê o registro pela tela, e cada leitura entra na trilha de auditoria. Se o registro não puder ser gravado, a aprovação falha e nada é apagado.

## Consequências

- Uma contestação passa a ser julgável: o médico reabre o caso, e a impressão digital prova que o arquivo é o do dia da aprovação.
- Casos aprovados antes da decisão não têm registro.
- Ficam como limite reconhecido a cópia de segurança das pastas e a certificação do sistema para dispensar o papel, que a decisão deixa fora de seu escopo.
