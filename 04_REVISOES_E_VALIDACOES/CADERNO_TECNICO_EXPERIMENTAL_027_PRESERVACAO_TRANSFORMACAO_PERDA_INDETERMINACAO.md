# Caderno Técnico Experimental 027 — Preservação, transformação, perda e indeterminação

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação conceitual e metodológica; sem simulação computacional ou validação empírica.

## 1. Objetivo e vínculo com o histórico

Este caderno aprofunda os Cadernos 019–026 e oferece uma matriz para interpretar mudanças de informação entre escalas, representações e métodos de observação. Não cria nem altera fórmula numerada. As Fórmulas 001–122 permanecem preservadas.

A pergunta orientadora é: quando uma característica não aparece em uma observação, o que exatamente podemos concluir? A resposta não pode ser escolhida antes de definir a característica-alvo, a tarefa, o método, a escala, a resolução, a incerteza e as evidências disponíveis.

## 2. Quatro distinções que não devem ser confundidas

### 2.1 Preservação relativa a uma tarefa

Uma transformação preserva a informação necessária para uma tarefa quando, sob o modelo e os critérios especificados, não piora o desempenho ótimo possível nessa tarefa. Isso não significa que todos os detalhes da fonte foram preservados.

Exemplo: a soma de dois bits permite determinar perfeitamente se eles são iguais, mas não permite sempre identificar o primeiro bit. O Caderno 026 demonstra esse contraste por enumeração analítica.

### 2.2 Transformação reversível

Uma transformação é reversível no domínio considerado quando existe uma inversa definida que recupera a entrada sem ambiguidade. A conclusão depende de conhecer a transformação e de a representação efetivamente manter precisão suficiente. Arredondamento, saturação, quantização, truncamento ou ruído podem tornar uma transformação prática não invertível, mesmo quando a expressão ideal parece reversível.

### 2.3 Perda de informação

Há perda relativa a uma tarefa quando a observação transformada não permite alcançar o mesmo desempenho ótimo que a observação de referência, segundo a mesma população, tarefa, função de perda e protocolo. A perda pode ser parcial, total ou irrelevante para outra tarefa.

Não se deve dizer que a característica deixou de existir apenas porque um indicador deixou de distingui-la.

### 2.4 Indeterminação

A conclusão é indeterminada quando dados, método, sensibilidade, resolução, comparabilidade ou identificação do alvo são insuficientes para decidir entre hipóteses relevantes. Indeterminação não é prova de presença nem de ausência.

## 3. Matriz de diagnóstico

| Situação observada | Conclusão permitida | Conclusão não autorizada |
|---|---|---|
| A característica é detectada por critério válido | Presença dentro do protocolo | Identidade invariável em todas as escalas |
| A característica não é detectada, mas o teste tem baixa sensibilidade ou dados insuficientes | Indeterminação (U) | Ausência (A) |
| Um teste adequado exclui efeitos relevantes dentro de margem pré-definida | Ausência operacional dentro do protocolo | Inexistência absoluta |
| Transformação conhecida e bijetiva no domínio | Recuperação possível pela inversa | Preservação de detalhes que já não estavam na entrada |
| Agregação mantém a tarefa-alvo, mas elimina outros detalhes | Preservação para aquela tarefa; perda para outras tarefas pode ocorrer | Preservação integral de toda a informação |
| Métodos incompatíveis ou escalas sem mapeamento defensável | Indeterminação ou não comparabilidade | Equivalência ou mudança confirmada |

**Regra:** “ausência” deve continuar sendo uma classificação operacional delimitada pelo protocolo, conforme o Caderno 019. Não converter falha de detecção em ausência.

## 4. Ficha mínima de decisão

Cada comparação deve registrar, no mínimo:

1. Característica-alvo e definição operacional.
2. Tarefa que se pretende realizar com a informação.
3. Escala, domínio, extensão, resolução e unidade.
4. Indicador, método, calibração e limiar.
5. Transformação aplicada e informação auxiliar disponível.
6. Referência de comparação e função de perda.
7. Incerteza, potência/sensibilidade e limitações conhecidas.
8. Estado final: presença (P), ausência operacional (A), desconhecido/indeterminado (U) ou não aplicável (NA).
9. Justificativa e evidência rastreável para a classificação.

Se algum elemento essencial impedir a interpretação, registrar U ou NA com justificativa, em vez de preencher lacunas com zero.

## 5. Testes discriminantes propostos

- **T1 — Inversa conhecida:** aplicar uma transformação bijetiva e verificar se a reconstrução recupera exatamente a entrada.
- **T2 — Inversa incompleta:** introduzir arredondamento, truncamento ou saturação e identificar quais entradas passam a ser indistinguíveis.
- **T3 — Dependência da tarefa:** usar a mesma observação agregada em duas tarefas, uma preservada e outra prejudicada.
- **T4 — Sensibilidade insuficiente:** reduzir a qualidade do indicador e verificar se o procedimento classifica corretamente o resultado como U, em vez de A.
- **T5 — Ausência operacional:** construir um cenário com margem de equivalência pré-especificada, potência adequada e intervalo de incerteza inteiramente dentro da margem; verificar a regra de A.
- **T6 — Métodos discordantes:** produzir resultados incompatíveis entre métodos e verificar se a regra evita consenso artificial.
- **T7 — Mudança de unidade:** alterar a unidade com conversão conhecida e verificar invariância da conclusão.
- **T8 — Escalas incomparáveis:** retirar o mapeamento justificável entre escalas e verificar se o sistema suspende a comparação.

Estes são testes propostos, não resultados executados.

## 6. Relação com a ciência estabelecida

A matriz dialoga com conceitos consolidados, sem alegar equivalência completa:

- **Estatística suficiente:** uma estatística pode reter toda a informação relevante para um parâmetro ou tarefa especificada, sem reter todos os detalhes dos dados.
- **Desigualdade de processamento de dados:** em cadeias apropriadas de variáveis aleatórias, processamento posterior não aumenta a informação mútua sobre a variável de origem. Isso não implica que toda medida de desempenho para toda tarefa tenha a mesma interpretação.
- **Teoria da decisão:** suficiência e preservação dependem da função de perda e da decisão considerada.
- **Teoria da medição:** indicador observado, construto, calibração, resolução e erro precisam ser distinguidos.
- **Testes de equivalência:** ausência de evidência de diferença não equivale a evidência de equivalência; a margem e o desenho precisam ser definidos antes da conclusão.

Esses campos fornecem referências de comparação e critérios de teste. Não validam automaticamente a Linha/Curva da Infinitude nem demonstram originalidade.

## 7. Exemplos de interpretação e limites

- Se uma imagem é reduzida e um detalhe desaparece, o detalhe pode ter sido removido pela resolução; isso não demonstra que o objeto físico deixou de possuir a característica.
- Se uma variável é codificada por uma transformação bijetiva conhecida, a representação mudou, mas a informação recuperável pode permanecer.
- Se um instrumento não detecta um sinal abaixo de seu limite, a conclusão correta pode ser U, não A.
- Se um protocolo com potência adequada exclui efeitos acima de uma margem previamente definida, pode sustentar ausência operacional do efeito relevante naquele domínio e protocolo, não inexistência universal.
- Se duas escalas usam indicadores sem mapeamento validado, comparar seus valores diretamente pode não ter significado.

## 8. Critérios de refutação e falha

A proposta metodológica deve ser revista se:
- classificar sistematicamente baixa sensibilidade como ausência;
- afirmar preservação integral quando só uma tarefa foi preservada;
- declarar reversibilidade sem recuperar a entrada;
- produzir A sem margem, potência e evidência adequadas;
- comparar intensidades sem unidade ou mapeamento defensável;
- converter U ou NA em zero;
- depender de escolhas pós-hoc que alterem a classificação sem registro.

Resultados desfavoráveis devem permanecer no registro e orientar revisão do protocolo.

## 9. Plano de validação

1. Construir conjuntos finitos enumeráveis para T1–T8.
2. Deduzir resultados esperados antes de executar código.
3. Implementar testes unitários determinísticos e registrar sementes quando houver aleatoriedade.
4. Executar testes de sensibilidade a ruído, resolução, tamanho amostral e erro de classificação.
5. Comparar com métodos de referência adequados a cada tarefa.
6. Repetir em dados empíricos apenas depois de pré-especificar alvo, tarefa, escalas, critérios e fontes.
7. Registrar código, ambiente, parâmetros, saídas, incerteza e falhas.

A implementação automatizada dos oráculos do Caderno 026 continua sendo uma dependência anterior. Este caderno não afirma que qualquer teste foi executado.

## 10. Glossário

- **Característica-alvo:** propriedade ou relação que se deseja investigar.
- **Tarefa:** operação definida, como identificar, estimar, classificar, prever ou distinguir hipóteses.
- **Escala:** nível ou extensão de observação descrito por domínio, unidade, resolução, agregação e método.
- **Indicador:** variável observável usada para representar ou medir a característica.
- **Transformação:** operação que converte uma representação ou conjunto de dados em outro.
- **Inversa:** operação que recupera a entrada a partir da saída, quando existe e é unívoca no domínio.
- **Bijetiva:** transformação simultaneamente injetiva e sobrejetiva entre os conjuntos considerados.
- **Agregação:** combinação ou resumo de várias observações em uma representação reduzida.
- **Perda relativa à tarefa:** redução do desempenho ótimo para uma tarefa especificada após transformação.
- **Preservação relativa à tarefa:** manutenção da capacidade ótima relevante para a tarefa definida.
- **Sensibilidade:** capacidade do procedimento de detectar o efeito ou característica quando ela está presente, conforme o modelo.
- **Margem de equivalência:** limite pré-especificado para considerar diferenças suficientemente pequenas para a finalidade.
- **P/A/U/NA:** presença, ausência operacional dentro do protocolo, desconhecido/indeterminado e não aplicável.
- **U:** estado de incerteza ou insuficiência; não é zero nem ausência.
- **NA:** situação em que a pergunta não se aplica ao domínio/escala, com justificativa.
- **Protocolo:** conjunto pré-especificado de dados, métodos, critérios, limiares e regras de decisão.

## 11. Estado e conclusão

**Concluído:** distinção conceitual e matriz operacional preliminar entre preservação relativa à tarefa, transformação reversível, perda relativa à tarefa e indeterminação; oito testes propostos; critérios de falha e plano de validação.

**Não concluído:** implementação, execução dos testes, simulações, validação empírica, revisão bibliográfica sistemática e demonstração de originalidade.

Nenhuma fórmula numerada foi criada, alterada ou renumerada. As Fórmulas 001–122 permanecem intactas. Este caderno amplia a documentação metodológica e não representa comprovação geral da teoria.
