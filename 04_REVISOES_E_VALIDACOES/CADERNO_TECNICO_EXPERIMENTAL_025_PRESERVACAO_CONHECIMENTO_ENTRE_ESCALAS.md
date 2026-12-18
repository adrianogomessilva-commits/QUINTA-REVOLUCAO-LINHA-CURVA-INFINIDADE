# Caderno Técnico Experimental 025 — Preservação do conhecimento entre escalas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** proposta operacional em formalização; exemplos analíticos ilustrativos; sem validação empírica.

## 1. Pergunta central

Quando uma característica é observada em escalas diferentes, quanto do conhecimento necessário para responder a uma pergunta definida continua recuperável?

A pergunta não é simplesmente se os valores parecem iguais. Duas observações podem ser numericamente semelhantes e ainda perder informação relevante; podem também ter valores diferentes por unidade, resolução ou transformação, preservando a informação necessária para uma tarefa.

A unidade de análise deste caderno é, portanto, uma **tarefa de conhecimento explicitamente definida**: identificar uma característica, estimar um parâmetro, classificar um estado, prever um resultado ou distinguir hipóteses.

## 2. Separações conceituais obrigatórias

Antes de medir preservação, registrar separadamente:

1. **Identidade-alvo:** qual característica ou fenômeno se pretende acompanhar.
2. **Pergunta/tarefa:** qual informação precisa ser recuperada.
3. **Manifestação:** como a característica se expressa naquela escala.
4. **Indicador:** qual variável observada representa a manifestação.
5. **Instrumento/método:** como o indicador é medido.
6. **Escala:** domínio, resolução, extensão, agregação e unidade.
7. **Incerteza:** ruído, erro sistemático, dados ausentes e limitações.
8. **Referência externa:** quando existe, qual padrão independente permite avaliar a resposta.

Uma mudança no indicador não demonstra, sozinha, mudança de identidade. Uma estabilidade do indicador não demonstra, sozinha, preservação da característica.

## 3. Estrutura operacional proposta

Seja (T) uma tarefa definida sobre uma característica-alvo (C). Em cada escala (sigma), obtém-se um conjunto de observações (Y_sigma), por um método (M_sigma).

O desempenho informacional da escala será avaliado pela menor perda esperada que um procedimento previamente especificado consegue alcançar ao responder T usando apenas as observações disponíveis naquela escala:

[
R_sigma(T)=inf_{ainmathcal A}
mathbb Eleft[Lig(T(C),a(Y_sigma)ig)ight].
]

### Glossário completo

- (T): tarefa ou pergunta de conhecimento, definida antes da análise.
- (C): característica-alvo ou estado de referência que se pretende conhecer.
- (sigma): escala de observação.
- (Y_sigma): dados observados na escala (sigma).
- (M_sigma): método ou processo de medição usado para obter (Y_sigma).
- (R_sigma(T)): risco mínimo esperado para responder à tarefa T usando as observações da escala (sigma).
- (inf): ínfimo, isto é, o menor limite inferior entre os valores permitidos.
- (mathcal A): conjunto de procedimentos/decisões admissíveis, definido no protocolo.
- (a): um procedimento específico de decisão ou estimativa pertencente a (mathcal A).
- (mathbb E): valor esperado sob o processo gerador e a população-alvo definidos.
- (L(cdot,cdot)): função de perda, que quantifica o custo de uma resposta em relação à referência.
- (T(C)): resposta correta ou alvo da tarefa aplicada à característica C.
- (a(Y_sigma)): resposta produzida pelo procedimento a a partir dos dados observados na escala (sigma).

O risco só é comparável entre escalas quando tarefa, população-alvo, função de perda, protocolo de validação e condições de avaliação forem compatíveis.

## 4. Índice relativo de preservação por tarefa

Seja (R_0(T)) o risco de referência de uma estratégia-base que não usa os dados específicos da escala, por exemplo, uma previsão baseada apenas na prevalência ou média de treinamento. Quando (R_0(T)>0), pode-se definir:

[
K_sigma(T)=1-rac{R_sigma(T)}{R_0(T)}.
]

### Glossário complementar

- (K_sigma(T)): ganho relativo de desempenho informacional associado ao uso dos dados da escala (sigma), em relação à estratégia-base.
- (R_sigma(T)): risco mínimo esperado com dados da escala.
- (R_0(T)): risco da estratégia-base sem a informação específica da escala.
- (1): constante unitária.
- (/): divisão.
- (-): subtração.
- Condição (R_0(T)>0): impede divisão por zero.

Interpretação condicionada:
- (K=1): risco observado igual a zero no protocolo e na amostra-alvo avaliados.
- (K=0): não houve ganho em relação à estratégia-base.
- (K<0): o uso dos dados piorou o desempenho em relação à base.
- Valores entre 0 e 1: redução relativa do risco em relação à base.
- (K) não é porcentagem universal de “informação total” nem medida absoluta da identidade.

Se (R_0(T)=0), o índice não é definido. Se o risco for negativo por uma função de pontuação que permita valores negativos, esta normalização não deve ser usada sem transformação justificada. O índice pode ser negativo ou ultrapassar 1 em situações específicas; não truncar automaticamente.

## 5. Preservação entre duas escalas

Para escalas (sigma_i) e (sigma_j), comparar:

[
Delta K_{i,j}(T)=K_{sigma_j}(T)-K_{sigma_i}(T).
]

- (Delta K_{i,j}(T)>0): ganho relativo de desempenho na escala j.
- (Delta K_{i,j}(T)<0): perda relativa de desempenho na escala j.
- (Delta K_{i,j}(T)=0): desempenho equivalente segundo aquela tarefa, métrica e protocolo.

### Glossário

- (Delta K_{i,j}(T)): diferença do índice de preservação por tarefa entre duas escalas.
- (K_{sigma_i}(T)): índice na escala i.
- (K_{sigma_j}(T)): índice na escala j.
- (i,j): índices das escalas comparadas.
- (T): tarefa comum.
- (Delta): operador de diferença.
- (=), (>), (<): igualdade, maior que e menor que.

A igualdade de K não implica igualdade dos dados, da distribuição, do mecanismo ou da identidade. Indica apenas desempenho equivalente para a tarefa avaliada, dentro da incerteza.

## 6. Exemplo analítico ilustrativo

Suponha uma tarefa de classificação binária com risco-base de 0,40. Em uma escala, o risco de teste é 0,20; em outra, 0,30.

Então:
- primeira escala: (K=1-0,20/0,40=0,50);
- segunda escala: (K=1-0,30/0,40=0,25);
- diferença entre segunda e primeira: (Delta K=-0,25).

Interpretação: para essa tarefa, a segunda escala oferece menor ganho de desempenho sobre a base. Isso não permite concluir que 25% da identidade desapareceu, nem que a primeira escala é universalmente superior. O exemplo é aritmético, não resultado de dados reais.

## 7. Testes mínimos de validade

### Teste A — Transformação bijetiva sem perda
Aplicar transformação reversível aos dados, preservando a informação disponível e permitindo que o procedimento a desfaça. A tarefa e o desempenho ideal devem permanecer iguais, salvo limitações de implementação.

### Teste B — Agregação com perda
Agregar observações de modo que distinções relevantes à tarefa sejam removidas. Verificar se o risco aumenta quando a informação removida era necessária.

### Teste C — Mudança de unidade
Converter unidades por transformação conhecida e consistente. Uma mera conversão de unidade não deve ser interpretada como perda de conhecimento.

### Teste D — Ruído de medição
Aumentar ruído controladamente. Medir a alteração do risco e sua incerteza, separando erro aleatório de viés sistemático.

### Teste E — Indicador insensível
Manter o indicador constante enquanto o estado-alvo muda em dimensão não capturada. O protocolo não deve declarar preservação da identidade com base apenas na estabilidade desse indicador.

### Teste F — Tarefa diferente
Avaliar a mesma escala para duas tarefas distintas. A preservação pode ser alta para uma tarefa e baixa para outra. Isso é esperado e demonstra por que não existe um índice de preservação universal sem especificar a pergunta.

## 8. Relação com métodos científicos existentes

Esta proposta deve ser comparada, sem ser confundida, com:

- **Desigualdade de processamento de dados:** uma transformação de dados não pode aumentar a informação mútua sobre o alvo quando forma uma cadeia de processamento apropriada. Serve como limite teórico em condições específicas.
- **Estatística suficiente:** um resumo pode preservar toda a informação relevante para um parâmetro sob um modelo definido, mesmo descartando parte dos dados brutos.
- **Teoria da decisão:** avalia informação pelo desempenho esperado em uma tarefa e por uma função de perda explícita.
- **Teoria da informação:** informação mútua e entropia podem quantificar dependência e incerteza, mas dependem da definição das variáveis e não resolvem, sozinhas, a identidade ontológica da característica.
- **Teoria de medição e erro:** separa variação do fenômeno, erro aleatório, viés e limites de resolução.

O elemento próprio em desenvolvimento aqui é organizar a preservação como um perfil comparável por tarefa e por escala, conectado às classificações de identidade, manifestação, método e indeterminação já estabelecidas nos Cadernos 019–024. A novidade ou originalidade dessa organização não está demonstrada.

## 9. Riscos e limitações

- Otimização excessiva em treinamento pode produzir risco artificialmente baixo; usar validação independente e teste fora da amostra.
- Mudança de população entre escalas pode tornar a comparação inválida.
- A função de perda pode privilegiar certos erros; justificar seus custos.
- Procedimentos admissíveis diferentes podem alterar o risco; padronizar ou relatar a diferença.
- Dados ausentes e não detecção não equivalem a ausência da característica.
- O índice mede desempenho para tarefa definida, não “quantidade total de identidade”.
- Sem referência ou desenho identificável, o risco empírico pode medir apenas capacidade de previsão, não recuperação da verdade latente.

## 10. Protocolo computacional a implementar

Para cada tarefa e escala:
1. Definir população, alvo, unidade e função de perda.
2. Construir gerador sintético com estado-alvo conhecido.
3. Gerar observações por método de medição específico da escala.
4. Separar dados de treinamento, validação e teste.
5. Ajustar os mesmos procedimentos admissíveis ou justificar diferenças.
6. Calcular risco na amostra de teste e intervalo de incerteza.
7. Calcular o risco-base.
8. Calcular (K_sigma(T)) somente se as condições forem satisfeitas.
9. Comparar escalas por (Delta K).
10. Executar controles negativos, transformações bijetivas, agregações e perturbações.
11. Registrar sementes, parâmetros, versões, exclusões e resultados.
12. Repetir em diferentes tarefas para verificar dependência da conclusão em relação à pergunta.

Nenhum número de desempenho deve ser registrado como resultado antes da execução reproduzível.

## 11. Conexão com as Fórmulas 113–122

- Fórmulas 113–118: padrões de características e reaparecimento entre escalas; o novo perfil pode testar se a classificação também preserva utilidade para tarefas explícitas.
- Fórmula 119: relações entre características; tarefas podem avaliar se a relação continua detectável em diferentes escalas.
- Fórmula 120: comparação de intensidade, direção e configuração; desempenho deve ser medido separadamente para cada propriedade.
- Fórmula 121: recorrência P–A–P; verificar se os episódios são robustos a resolução e erro de classificação.
- Fórmula 122: estabilidade/variabilidade de intensidade; verificar se a dispersão é maior que a incerteza de medição e se as intensidades são comparáveis.

Este caderno não altera essas fórmulas nem declara que foram validadas.

## 12. Decisão metodológica e continuidade

A proposta é útil como instrumento operacional porque obriga a definir “conhecimento preservado” em relação a uma pergunta mensurável, e não como expressão vaga.

Próximas tarefas:
1. especificar geradores sintéticos para os Testes A–F;
2. construir oráculos analíticos para casos em que o risco ideal é conhecido;
3. comparar (K_sigma(T)) com medidas de informação mútua e estatísticas suficientes em cenários apropriados;
4. avaliar calibração, incerteza e generalização;
5. testar múltiplas tarefas e escalas;
6. registrar situações em que o índice é indefinido ou enganoso.

**Estado final deste caderno:** proposta formal operacional em desenvolvimento; exemplo aritmético conferível; nenhuma simulação, validação empírica ou alegação de ineditismo realizada. Nenhuma fórmula numerada foi criada, alterada ou renumerada.
