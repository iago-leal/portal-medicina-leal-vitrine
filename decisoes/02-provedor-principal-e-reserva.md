# 02. Provedor principal e reserva para a IA, e nenhuma reserva a mais

- **Status:** aceita
- **Data:** 2026-10 e 2026-11

## Contexto

A redação depende de serviços externos que falham: a cota acaba, a credencial vence, o serviço fica instável. Um relatório interrompido no meio custa tempo do médico. Por outro lado, cada provedor a mais é código, infraestrutura e dado de saúde enviado a mais um lugar.

## Decisão

A cadeia tem dois itens, nesta ordem: a **API da Anthropic** como principal e o **Claude Code CLI** como reserva. Sem chave de API, vale só o CLI. Cada falha é classificada:

- **Temporária** (sobrecarga, rede, tempo esgotado): repete no mesmo item, com espera crescente.
- **Fatal por um tempo** (cota esgotada, credencial recusada, modelo indisponível): o item fica marcado como indisponível e a chamada passa ao seguinte.
- **Problema do pedido** (recusa do modelo, truncamento, pedido inválido): só aquela chamada passa adiante; o item segue disponível.

A reserva roda sem a chave da API, para continuar sendo reserva quando os créditos acabarem, e sem acesso à configuração pessoal da máquina. Um terceiro provedor existia e foi removido: o custo de mantê-lo superava o ganho.

## Consequências

- Se os dois itens falham ao mesmo tempo, a geração para com erro visível e a tela a bloqueia até a cota voltar. É um risco aceito, no lugar de um texto de origem incerta.
- A suíte de testes bloqueia os dois provedores por padrão, para nenhum teste gastar cota paga.
- Um indicador de cota na tela evita que o médico dispare uma geração que já nasceria condenada.
