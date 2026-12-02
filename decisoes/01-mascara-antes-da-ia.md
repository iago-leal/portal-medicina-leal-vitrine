# 01. Máscara de dados antes de qualquer modelo de IA

- **Status:** aceita
- **Data:** 2026 (decisão original do início da operação; revista em outubro e novembro de 2026)

## Contexto

O portal envia a transcrição de consultas e o texto de documentos a modelos de IA externos para redigir o relatório. São dados de saúde, protegidos pela LGPD (art. 11, dado sensível). Um filtro único por expressões regulares deixa passar formatos inesperados, e um chamador novo no código poderia esquecer de aplicá-lo.

## Decisão

O texto passa por camadas antes de sair do sistema, e a resposta volta por uma etapa inversa que repõe os dados originais:

1. **Máscara principal**, sempre ativa: documentos de identificação, telefone, e-mail, datas e o nome do paciente viram marcadores neutros.
2. **Máscara complementar** para parentes e endereços.
3. **Reconhecimento de nomes e lugares** residuais por modelo de linguagem local, desligado por padrão por custo de tempo e falso positivo.
4. **Verificação defensiva** imediatamente antes de cada chamada, que detecta o que escapou e registra uma métrica, com modos de operação gradual: desligado, só avisa, bloqueia.

Existe uma exceção registrada e assumida pelo responsável: no pipeline do relatório, o nome do paciente segue ao provedor de IA, para que o texto concorde com o sexo da pessoa. As demais máscaras permanecem, e um interruptor restaura a máscara total sem nova publicação.

## Consequências

- Os dados que chegam ao provedor são o mínimo para redigir; o provedor é a Anthropic, e o relatório passa por revisão e aprovação humanas antes de existir.
- A cobertura das máscaras é declarada como parcial, e a métrica de bloqueios mede o quanto escapa, em vez de esconder o limite.
- Uma exceção só entra por decisão escrita, com interruptor de retorno.
