# Portal Medicina Leal

**Do documento do paciente ao relatório médico técnico assinado, em uma esteira só, com a inteligência artificial redigindo e o médico decidindo.** O portal acompanha cada caso do recebimento dos documentos à entrega, sem perder de vista o estado de cada paciente e sem expor dado de saúde onde ele não deve estar.

> Vitrine do produto. O código é privado e todos os direitos são reservados ao autor; veja o
> [aviso de direitos](AVISO-DE-DIREITOS.md). Este repositório não contém dado de paciente, de cliente nem de produção.

## O problema

Escritórios de advocacia e pacientes precisam de um **Relatório Médico Técnico**: o relatório médico especializado, pedido para fins de perícia, que a Resolução CFM n.º 2.381/2024 prevê. Produzi-lo à mão é lento e propenso a deslizes: documentos chegam em PDF e foto, a consulta gera uma conversa longa, e o texto final precisa seguir uma estrutura rígida, com linguagem descritiva e sem adjetivo de intensidade. Com dados de saúde no meio, cada etapa também precisa de sigilo e de rastro de quem viu ou alterou o quê.

## A solução

- **Uma esteira de casos.** Cadastro, pagamento, agenda, consulta, geração do relatório, revisão, assinatura e envio ficam na mesma tela inicial, e cada caso mostra em que etapa está e o que falta.
- **Leitura de documentos.** PDFs e imagens passam por reconhecimento óptico de caracteres (OCR), que extrai o texto para o médico e para a redação.
- **Redação por vários agentes de IA.** Um rascunhista organiza a transcrição da consulta, sete escritores redigem as seções do relatório em paralelo, e um revisor confere o conjunto e pede correções. O relatório tem sempre as mesmas sete seções, na mesma ordem.
- **Validador de regras.** Um conferidor automático recusa a aprovação enquanto o texto tiver marcas pendentes para o médico, e a estrutura do relatório é verificada por regras escritas.
- **O médico decide.** A IA propõe; a revisão, a aprovação e a assinatura (feita fora do portal, no sistema do conselho profissional) são humanas. Aprovar, excluir e marcar pagamento pedem gesto deliberado.
- **Privacidade por camadas.** Antes de qualquer texto seguir ao modelo de IA, identificadores diretos como documentos, contatos e datas são mascarados e conferidos por uma segunda verificação. Os modelos são da Anthropic, pela API e, como reserva, pelo Claude Code CLI.
- **Rastro de auditoria.** Cada leitura e cada alteração de dado de paciente fica registrada, e a transcrição da consulta é preservada de forma imutável na aprovação.
- **Vários escritórios, um portal.** Escritórios parceiros usam o portal isolados uns dos outros, com cota de créditos por paciente.
- **Controle de cota dos modelos.** A tela avisa quando a geração está bloqueada por falta de cota e a libera quando ela volta.

## Telas

Em preparação: as imagens serão geradas com dados fictícios. A lista está em [imagens/PENDENTE.md](imagens/PENDENTE.md).

| Tela | O que mostra |
|---|---|
| Esteira de casos | Os casos por etapa, de relance (em preparação) |
| Atender | Roteiro, transcrição e relatório em três colunas (em preparação) |
| Geração em andamento | Progresso por seção e estado da cota dos modelos (em preparação) |
| Revisão e aprovação | Marcas de atenção e aprovação com confirmação (em preparação) |
| Escritórios e créditos | Escritórios parceiros e saldo de créditos (em preparação) |
| Esteira no celular | Mesma esteira, tema escuro (em preparação) |

## Como foi feito

```mermaid
flowchart LR
  U[Navegador<br/>computador ou celular] --> F[Frontend<br/>Next.js e React]
  F --> B[Backend<br/>Python e Flask]
  B --> O[OCR dos documentos]
  B --> M[Máscara de dados<br/>e verificação defensiva]
  M --> L[Cadeia de modelos<br/>API da Anthropic, depois Claude Code CLI]
  L --> V[Revisor e validador de regras]
  B --> D[(SQLite e arquivos por paciente<br/>com trilha de auditoria)]
```

- **Backend em Python** (Flask), com banco SQLite e uma pasta de arquivos por paciente; **frontend em TypeScript** (Next.js 16, React 19), com a biblioteca de componentes Primer. Cerca de 41 mil linhas de Python e 11 mil de TypeScript, contando os testes.
- **Mais de 1.200 testes automáticos em Python**, distribuídos em 128 arquivos de teste, e testes de ponta a ponta com um substituto do modelo de IA, para que nenhum teste gaste cota paga nem toque em dado real.
- **Cadeia de provedores com reserva:** se a API falha por cota, credencial ou indisponibilidade, o Claude Code CLI assume a mesma chamada. Esgotados os dois, a tela mostra o erro e bloqueia a geração, em vez de entregar texto de qualidade incerta.
- **Isolamento entre escritórios** conferido por testes, e inventário de rotas em que cada rota declara a política de acesso e um teste falha se alguma ficar sem declaração.
- **Desenvolvimento guiado por especificação:** cada funcionalidade tem especificação, decisões e registro de progresso escritos antes e durante o código; o repositório tem mais de 30 especificações numeradas.
- **Qualidade verificada:** a integração contínua roda o isolamento entre escritórios, a suíte completa e o verificador de estilo do frontend.

## Decisões de arquitetura

O raciocínio por trás do produto, reescrito a partir das decisões registradas durante o desenvolvimento (seleção):

| Nº | Decisão |
|----|---------|
| 01 | [Máscara de dados antes de qualquer modelo de IA, com verificação defensiva](decisoes/01-mascara-antes-da-ia.md) |
| 02 | [Provedor principal e reserva para a IA, e nenhuma reserva a mais](decisoes/02-provedor-principal-e-reserva.md) |
| 03 | [Vários agentes de IA, com modelos de custo diferente e entrega parcial](decisoes/03-agentes-por-secao.md) |
| 04 | [O bloqueio de borda das telas sensíveis falha fechado](decisoes/04-bloqueio-de-borda-falha-fechado.md) |
| 05 | [Registro imutável da consulta, gravado na aprovação](decisoes/05-registro-imutavel-da-consulta.md) |
| 06 | [Trilha de auditoria de leituras e alterações de dado de paciente](decisoes/06-trilha-de-auditoria.md) |
| 07 | [Vários escritórios com cota de créditos debitada de forma atômica](decisoes/07-escritorios-e-creditos.md) |

## Autor

Iago Leal, médico. Para conversar sobre o projeto, uso, parceria ou acesso ao código, abra uma *issue*
neste repositório.

Copyright © 2026 Iago Leal. Todos os direitos reservados.
