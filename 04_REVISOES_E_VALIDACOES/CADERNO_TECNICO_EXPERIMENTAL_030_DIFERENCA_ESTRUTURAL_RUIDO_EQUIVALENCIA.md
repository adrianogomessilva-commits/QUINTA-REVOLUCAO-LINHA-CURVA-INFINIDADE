# Caderno Técnico Experimental 030 — Diferença estrutural, ruído de medição e equivalência prática

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação metodológica e formalização condicional; sem execução computacional ou validação empírica nesta atualização.

## 1. Pergunta central

Quando duas escalas, instrumentos ou condições apresentam resultados diferentes, a diferença pertence:

1. ao fenômeno ou estado investigado;
2. ao instrumento, calibração ou procedimento de observação;
3. à amostragem e ao ruído aleatório;
4. à população ou ambiente de aplicação;
5. a uma combinação dessas fontes?

Uma diferença observada, isoladamente, não identifica sua origem. Este caderno organiza um protocolo para não confundir diferença estrutural com artefato de medição, nem ausência de significância com equivalência.

É uma continuação dos Cadernos 019–029, especialmente da classificação P/A/U/NA, da identificabilidade e da distinguibilidade probabilística. Não cria, altera ou renumera fórmula numerada. As Fórmulas 001–122 permanecem preservadas.

## 2. Modelo de observação com fontes separadas

Considere um estado-alvo (x), uma escala (\sigma), um instrumento/protocolo (m), um ambiente (e) e parâmetros de perturbação (\eta). A distribuição observável pode ser representada por:

\[
Y\mid(x,\sigma,m,e,\eta)\sim P_{x,\sigma,m,e,\eta}.
\]

Uma decomposição conceitual útil é:

\[
P_{x,\sigma,m,e,\eta}
=\mathcal O_{\sigma,m,e,\eta}(x),
\]

em que \(\mathcal O\) é o mecanismo completo de observação, incluindo transformação, calibração, ruído e seleção de amostra. Essa escrita não presume que os componentes sejam separáveis ou identificáveis.

- **Estado-alvo:** condição ou característica cuja diferença se deseja investigar.
- **Escala:** nível, resolução, extensão ou agregação em que o fenômeno é observado.
- **Instrumento/protocolo:** método, sensor, questionário, regra de classificação ou procedimento.
- **Ambiente:** população, local, período ou contexto de aplicação.
- **Perturbação:** parâmetros que representam ruído, deriva, viés, calibração ou outras variações relevantes.
- **Distribuição observável:** resultados que o protocolo pode produzir sob as condições declaradas.

A separação entre estado e mecanismo de observação precisa ser sustentada por desenho de estudo, calibração, repetição, controles ou informação externa. Não pode ser presumida apenas porque uma equação contém símbolos diferentes.

## 3. Diferença observada não é automaticamente diferença estrutural

Considere duas condições-alvo, (x_0) e (x_1). A comparação direta entre distribuições observadas é:

\[
D_{obs}=\operatorname{TV}
(P_{x_0,\sigma_0,m_0,e_0,\eta_0},
 P_{x_1,\sigma_1,m_1,e_1,\eta_1}).
\]

A distância de variação total foi definida no Caderno 029. Aqui, ela mede diferença entre distribuições observadas, mas não determina sozinha se a diferença veio do estado, da escala, do instrumento, do ambiente ou da perturbação.

**Regra:** se escala, instrumento, ambiente ou calibração também mudarem, a comparação não deve ser rotulada como diferença estrutural sem controles adicionais.

Uma comparação mais informativa mantém o protocolo constante sempre que possível:

\[
D_{ctrl}=\operatorname{TV}
(P_{x_0,\sigma,m,e,\eta},
 P_{x_1,\sigma,m,e,\eta}).
\]

Mesmo com protocolo nominalmente constante, pode haver deriva, interferência, mudança de composição amostral ou erro sistemático. A igualdade dos rótulos do protocolo não prova igualdade do mecanismo real.

## 4. Incerteza e conjunto de perturbações plausíveis

Quando os parâmetros de medição não são conhecidos exatamente, represente por \(H_0\) e \(H_1\) os conjuntos de condições de perturbação consideradas plausíveis sob cada hipótese. Uma medida conservadora de separação é:

\[
D_{rob}=\inf_{\eta_0\in H_0,\,\eta_1\in H_1}
\operatorname{TV}(P_{0,\eta_0},P_{1,\eta_1}).
\]

- \(D_{rob}\): menor separação distributiva admitida pelos conjuntos de perturbação especificados.
- \(H_0,H_1\): conjuntos de parâmetros de perturbação plausíveis para cada condição.
- \(P_{0,\eta_0},P_{1,\eta_1}\): distribuições observáveis sob as hipóteses e perturbações correspondentes.
- \(\inf\): ínfimo, maior limite inferior; pode não ser atingido por um par específico de parâmetros.

Interpretação condicional:
- Se \(D_{rob}>0\), os conjuntos de distribuições permanecem separados por uma margem positiva dentro do modelo e dos limites de perturbação definidos.
- Se \(D_{rob}=0\), não existe separação positiva garantida por esse critério. Isso pode ocorrer por sobreposição ou por distribuições que podem ficar arbitrariamente próximas.
- Se os conjuntos \(H_0,H_1\) forem mal especificados, o resultado robusto também será inadequado.

Esse critério é uma especificação matemática para investigação, não um estimador automaticamente disponível. Em aplicações contínuas, a escolha da métrica, do espaço de resultados e dos conjuntos de perturbação exige justificativa. A separação positiva não garante classificação correta em amostra pequena.

## 5. Equivalência prática não é igualdade exata

Em ciência aplicada, uma diferença minúscula pode ser irrelevante para a tarefa, enquanto uma diferença numericamente pequena pode ser crítica em outro domínio. Por isso, a equivalência deve ser definida por uma margem substantiva, previamente justificada.

Se \(\delta\) é uma diferença entre parâmetros comparáveis e \(\Delta>0\) é a margem máxima considerada irrelevante para a tarefa, a região de equivalência é:

\[
-\Delta<\delta<\Delta.
\]

A margem \(\Delta\) não deve ser escolhida depois de observar o resultado para forçar uma conclusão. Deve vir de critérios científicos, técnicos, operacionais, clínicos, econômicos ou de segurança próprios do domínio.

Para uma análise por intervalo de confiança:
- evidência de diferença exige um procedimento inferencial adequado e um efeito estimado interpretável;
- equivalência prática requer que o intervalo de confiança apropriado esteja inteiramente dentro da região \((-\Delta,+\Delta)\), segundo o nível e o procedimento previamente definidos;
- se o intervalo atravessa os limites de equivalência, a conclusão é inconclusiva, não “ausência de diferença”.

O teste de equivalência por duas hipóteses unilaterais (TOST) é um método convencional que pode ser considerado quando suas premissas forem atendidas. A escolha do método, do nível de confiança, da margem e do tratamento de multiplicidade deve ser registrada antes da análise.

## 6. Integração com os estados P/A/U/NA

A classificação deve ser relativa a uma característica, escala, protocolo, tarefa e janela definidos.

| Estado | Regra operacional reforçada |
|---|---|
| **P — Presença/diferença detectada** | Evidência satisfaz o critério pré-especificado para a característica ou diferença-alvo, com método e sensibilidade adequados. |
| **A — Ausência/equivalência prática confirmada** | O protocolo tem capacidade adequada e a análise demonstra equivalência dentro de margem \(\Delta\), ou confirma ausência dentro do alcance operacional definido. |
| **U — Indeterminado** | Dados, potência, precisão, calibração, comparabilidade ou identificação são insuficientes; resultados conflitantes ou intervalos atravessam regiões decisórias. |
| **NA — Não aplicável** | A característica ou comparação não se aplica à unidade/escala, com justificativa documentada. |

A letra A não deve ser atribuída apenas porque um teste convencional não rejeitou uma hipótese nula. A ausência de evidência de diferença não é evidência suficiente de equivalência. Se não houver margem defensável, o resultado pode permanecer U.

## 7. Desenho mínimo para separar as fontes

Sempre que viável, planejar:

1. **Calibração:** avaliar o instrumento com padrões ou referências externas adequadas.
2. **Repetição:** realizar medições repetidas para estimar variabilidade dentro da mesma condição.
3. **Ponte entre escalas:** observar unidades comparáveis em mais de uma escala ou instrumento, evitando confundir composição da amostra com mudança de escala.
4. **Controle:** incluir controles negativos, positivos ou de referência adequados à pergunta.
5. **Randomização/contrabalançamento:** quando aplicável, reduzir confusão por ordem, operador, lote ou ambiente.
6. **Âncora externa:** usar uma referência independente, estável e calibrada quando a identificação exigir.
7. **Invariância de medição:** verificar se o indicador mantém significado e funcionamento comparáveis entre grupos, períodos ou escalas.
8. **Replicação:** testar se o padrão persiste em amostra, local, período ou equipe independente.

Nem todo domínio permite todos os itens. A ausência de um controle deve ser registrada como limitação, não preenchida por suposição.

## 8. Matriz de interpretação

| Evidência observada | Interpretação admissível | O que não concluir |
|---|---|---|
| Diferença entre protocolos distintos | Diferença observada entre protocolos | Diferença estrutural do fenômeno |
| Diferença sob protocolo calibrado e comparável | Evidência de diferença no alvo, condicionada ao desenho | Causalidade automática |
| Não significância com intervalo amplo | Informação insuficiente | Equivalência ou ausência |
| Intervalo inteiramente dentro da margem pré-definida | Equivalência prática para a tarefa e domínio | Identidade exata ou universal |
| Diferença desaparece após correção de calibração validada | Compatível com artefato de medição | Prova de que todo o efeito era artefato, sem análise adicional |
| Resultados variam entre ambientes | Heterogeneidade ou mudança de domínio a investigar | Falha automática da característica |
| Conjuntos plausíveis de observação se sobrepõem | Identificação robusta não garantida pelo protocolo | Identidade física dos estados |

## 9. Testes propostos

- **E1 — Estado fixo, ruído variável:** verificar se a variação observada é explicada pelo mecanismo de ruído especificado.
- **E2 — Estado variável, protocolo fixo:** medir a capacidade de detectar diferença estrutural sob instrumento constante.
- **E3 — Instrumento variável, estado fixo:** estimar quanto a mudança de instrumento altera a distribuição observável.
- **E4 — Calibração com âncora:** avaliar se uma referência externa reduz ambiguidade entre mudança do estado e deriva do instrumento.
- **E5 — Margem de equivalência:** testar decisões P/A/U quando a diferença verdadeira está dentro, fora e próxima da margem \(\Delta\).
- **E6 — Potência e amostra finita:** medir a frequência de decisões corretas e inconclusivas sob diferentes tamanhos amostrais.
- **E7 — Mudança de domínio:** avaliar estabilidade dos critérios entre populações, períodos e ambientes.
- **E8 — Erro de classificação:** introduzir falsos positivos, falsos negativos e erro compartilhado entre avaliadores; verificar o efeito sobre P/A/U/NA.
- **E9 — Perturbações adversariais plausíveis:** verificar se pequenas alterações dentro dos limites de calibração mudam a conclusão.
- **E10 — Replicação independente:** comparar estimativas e decisões produzidas por equipes ou amostras independentes.

**Estado dos testes:** E1–E10 são propostas. Nenhum foi executado neste caderno. Não há resultados simulados ou empíricos novos.

## 10. Critérios de falha e refutação metodológica

O protocolo precisa ser revisto se:
- classificar não significância como ausência sem teste de equivalência ou critério equivalente;
- produzir P/A sem especificar a característica, a tarefa e a margem relevante;
- confundir mudança de instrumento com mudança do estado;
- ignorar dependência, deriva ou erro sistemático;
- escolher a margem de equivalência depois de conhecer o resultado;
- declarar separação robusta sem especificar os conjuntos de perturbação;
- usar uma métrica sem justificar sua adequação ao tipo de dado;
- converter uma conclusão válida em um domínio em regra universal;
- omitir resultados inconclusivos ou controles negativos;
- afirmar causalidade a partir de uma diferença observacional.

## 11. Relação com métodos científicos existentes

Este caderno não reivindica inventar os conceitos de erro de medição, calibração, invariância de medição, identificabilidade, teste de equivalência, TOST, análise de sensibilidade ou robustez. Esses são campos e métodos estabelecidos, a serem estudados e comparados.

A contribuição documental pretendida é integrá-los ao fluxo multiescalar do projeto, mantendo explícita a separação entre:
- estado investigado;
- manifestação observável;
- instrumento e protocolo;
- incerteza e perturbação;
- tarefa e margem de relevância;
- decisão P/A/U/NA;
- limites de generalização.

A utilidade dessa integração ainda precisa ser testada em comparação direta com procedimentos de referência, em domínios concretos e com critérios previamente definidos.

## 12. Glossário

- **\(x\):** estado ou condição-alvo investigada.
- **\(x_0,x_1\):** duas condições ou hipóteses comparadas.
- **\(\sigma\):** escala de observação.
- **\(m\):** instrumento ou protocolo.
- **\(e\):** ambiente, população, local ou período.
- **\(\eta\):** conjunto de parâmetros de perturbação, como ruído, deriva ou calibração.
- **\(Y\):** resultado observável.
- **\(P_{x,\sigma,m,e,\eta}\):** distribuição dos resultados observáveis sob as condições indicadas.
- **\(\mathcal O\):** mecanismo completo de observação; inclui transformações e perturbações relevantes.
- **\(D_{obs}\):** distância entre distribuições observadas em condições possivelmente distintas.
- **\(D_{ctrl}\):** distância entre distribuições sob protocolo nominalmente controlado.
- **\(D_{rob}\):** ínfimo da distância entre distribuições sobre conjuntos de perturbações plausíveis.
- **\(H_0,H_1\):** conjuntos de parâmetros de perturbação plausíveis associados às duas hipóteses; não são automaticamente hipóteses nulas estatísticas.
- **\(\operatorname{TV}\):** distância de variação total definida no Caderno 029.
- **\(\inf\):** ínfimo de um conjunto de valores.
- **\(\delta\):** diferença ou efeito de interesse, definido na escala de medida escolhida.
- **\(\Delta\):** margem positiva de equivalência prática, justificada antes da análise.
- **\((-\Delta,+\Delta)\):** região de diferenças consideradas suficientemente pequenas para equivalência na tarefa definida.
- **TOST:** procedimento de duas hipóteses unilaterais para teste de equivalência, sob suas premissas.
- **P/A/U/NA:** presença, ausência/equivalência operacional, indeterminado e não aplicável, conforme protocolo.
- **E1–E10:** identificadores dos testes propostos neste caderno.
- **Calibração:** comparação do instrumento com referência adequada para avaliar erro, viés ou escala.
- **Invariância de medição:** condição em que a medida mantém significado e propriedades comparáveis entre grupos, períodos ou escalas.
- **Âncora externa:** referência independente usada para identificar ou calibrar uma comparação.
- **Artefato de medição:** padrão produzido pelo instrumento ou procedimento que pode ser confundido com característica do fenômeno.

## 13. Estado e conclusão

**Formalizado neste caderno:** distinção conceitual entre diferença observada e diferença estrutural; modelo de observação com perturbações; critério conservador de separação sobre conjuntos plausíveis; equivalência prática com margem pré-definida; integração reforçada com P/A/U/NA; desenho mínimo e testes discriminantes.

**Base convencional:** o texto organiza conceitos conhecidos de probabilidade, teoria da medição, inferência estatística, identificabilidade, análise de sensibilidade e testes de equivalência. Não reivindica ineditismo matemático.

**Pendente:** revisão bibliográfica sistemática; seleção de domínios; especificação de modelos concretos; implementação e execução de E1–E10; comparação com métodos de referência; avaliação com dados reais e replicação independente.

Nenhuma fórmula numerada foi criada, alterada ou renumerada. As Fórmulas 001–122 permanecem preservadas. O caderno não valida empiricamente a Linha/Curva da Infinitude; fortalece o protocolo para distinguir fenômeno, observação e incerteza.
