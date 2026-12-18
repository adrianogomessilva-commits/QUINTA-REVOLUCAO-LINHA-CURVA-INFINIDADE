# Caderno Técnico Experimental 023 — Testes de identificabilidade e critérios de refutação

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** protocolo analítico com exemplos algébricos verificáveis; simulações computacionais ainda não executadas.

## 1. Objetivo e correção de escopo

Este caderno transforma a limitação apresentada no Caderno 022 em critérios verificáveis. O ponto central é distinguir:

- igualdade de valores observados em um conjunto de dados;
- igualdade de distribuições observáveis;
- equivalência de modelos apenas sob um protocolo específico;
- igualdade de mecanismos ou de identidades latentes.

Essas afirmações não são intercambiáveis. Em particular, igualdade observacional não demonstra igualdade ontológica dos objetos latentes.

A reparametrização bijetiva do Caderno 022 é uma demonstração de não unicidade da representação latente dentro do esquema definido. Ela não demonstra que toda característica real seja incognoscível, nem que todas as interpretações sejam igualmente válidas. Restrições, unidades, âncoras e previsões independentes podem eliminar parte das ambiguidades.

## 2. Quatro níveis de equivalência

### Nível E1 — Coincidência em uma amostra

Dois modelos geram os mesmos valores observados em uma amostra finita. Isso, isoladamente, não implica igualdade de distribuições.

### Nível E2 — Equivalência distributiva sob um protocolo

Dois modelos induzem a mesma distribuição de todos os dados observáveis pelo protocolo especificado. Nenhum teste que use somente esses dados consegue distingui-los além do acaso, sob as mesmas condições.

### Nível E3 — Equivalência restrita

Os modelos são indistinguíveis apenas para determinadas escalas, indicadores, intervenções ou janelas. Um novo protocolo pode separá-los.

### Nível E4 — Equivalência estrutural por transformação admissível

Duas parametrizações representam o mesmo modelo observável porque uma transformação permitida muda as coordenadas latentes sem alterar as previsões. Para escolher uma representação, é necessário fixar uma convenção ou acrescentar informação independente.

Não declarar E2 a partir de E1. Não declarar E4 sem explicitar a classe de transformações admissíveis.

## 3. Exemplo algébrico controlado

Considere duas descrições determinísticas:

[
mathcal M_A:quad Z=2I,quad I=3
]

[
mathcal M_B:quad Z=I',quad I'=6.
]

Ambas produzem (Z=6).

### Glossário

- (mathcal M_A): modelo A.
- (mathcal M_B): modelo B.
- (Z): observação.
- (I): variável latente na representação A.
- (I'): variável latente na representação B.
- (2): fator de escala na primeira representação.
- (3): valor atribuído a I no exemplo.
- (6): valor observado e valor atribuído a I' no exemplo.
- (=): igualdade.
- (:): introduz a definição do modelo.

A igualdade de Z não decide se I e I' representam o mesmo construto, unidades diferentes ou variáveis conceitualmente distintas. O exemplo demonstra apenas que a observação isolada não resolve essa interpretação.

## 4. Teste de âncora independente

Acrescente uma observação auxiliar:

[
A=I+arepsilon_A
]

ou, para o segundo modelo, uma previsão explicitamente calibrada para a mesma grandeza de referência.

- (A): medida-âncora.
- (I): variável latente de referência.
- (arepsilon_A): erro da âncora.
- (+): adição, conforme o modelo de erro.
- (=): igualdade do modelo de medição.

Uma âncora só distingue os modelos se sua definição, unidade, calibração e relação com a variável latente forem independentes e justificadas. Se a âncora for apenas uma transformação do mesmo Z, sem informação adicional, pode não resolver a ambiguidade.

Exemplo didático sem ruído: se a âncora mede I na unidade previamente definida e retorna 3, a representação A é compatível com essa âncora; se a segunda hipótese afirma que I'=6 é a mesma grandeza e unidade, ela é incompatível. Se as unidades forem diferentes, a conversão deve ser especificada antes de decidir.

## 5. Critérios de refutação por hipótese

| Hipótese em avaliação | Evidência que pode enfraquecê-la ou refutá-la |
|---|---|
| Mesma identidade, manifestação diferente | Falha persistente de critérios de identidade previamente definidos, em medições independentes |
| Mudança de identidade | Continuidade sustentada por âncoras e previsões independentes, se a hipótese previa ruptura |
| Artefato de medição | Diferença permanece após calibração, troca de método e controles de viés |
| Equivalência observacional | Um protocolo novo, pré-especificado, produz distribuições ou previsões distinguíveis |
| Mapeamento entre escalas | Falha fora da amostra, instabilidade de parâmetros ou perda sistemática de propriedades que o mapeamento deveria preservar |

A refutação é relativa às definições e previsões registradas. Não se deve tratar um teste isolado como refutação universal.

## 6. Matriz de decisão operacional

- **Identificável no protocolo:** as alternativas relevantes produzem previsões distinguíveis e o desenho tem qualidade e potência suficientes.
- **Parcialmente identificável:** apenas um subconjunto de parâmetros ou propriedades é recuperável.
- **Não identificável no protocolo:** duas ou mais alternativas permanecem observacionalmente equivalentes sob o desenho atual.
- **Indeterminado (U):** dados, precisão ou potência são insuficientes para classificar.
- **Não aplicável (NA):** a pergunta não tem significado para aquela escala, com justificativa.

“Não identificável no protocolo” não significa “impossível de conhecer”. “Indeterminado” não deve ser convertido em ausência ou zero.

## 7. Plano de experimento reproduzível

Para cada cenário sintético, registrar antes de executar:

1. hipótese geradora e alternativa;
2. parâmetros e unidades;
3. distribuição das inovações e estrutura de dependência;
4. tamanho amostral e número de escalas;
5. indicadores e métodos de observação;
6. âncoras disponíveis e sua precisão;
7. critério de equivalência e margem relevante;
8. regra de decisão e custo de falso positivo/falso negativo;
9. sementes aleatórias e versões do ambiente;
10. métricas, intervalos de confiança e regra de parada.

### Cenários mínimos

- S1: duas parametrizações com observação determinística idêntica.
- S2: mesma equivalência, acrescida de âncora perfeita independente.
- S3: âncora com erro crescente.
- S4: dois indicadores com erros independentes.
- S5: dois indicadores com erros correlacionados.
- S6: intervenção que gera previsões diferentes entre modelos.
- S7: modelos com diferenças pequenas, aproximando equivalência.
- S8: mudança de escala que altera unidade ou resolução, sem mudança da grandeza subjacente.
- S9: mudança real no mecanismo latente com indicador que não responde à mudança, revelando falha de detecção.

## 8. Métricas

Para cada cenário, medir separadamente:

- taxa de identificação correta;
- taxa de falsa identificação;
- taxa de falsa declaração de mudança;
- frequência de classificação U;
- cobertura dos intervalos;
- calibração das probabilidades;
- potência para diferenças consideradas relevantes;
- desempenho em dados fora da amostra.

Não resumir todas as métricas em uma pontuação única sem justificar pesos e consequências. Uma taxa alta de identificação acompanhada de falsos positivos excessivos pode tornar o procedimento inadequado.

## 9. Relação com as Fórmulas 119–122

1. A Fórmula 119 descreve estados observacionais da relação por escala; o Caderno 023 acrescenta que esses estados dependem do protocolo e não identificam automaticamente mecanismos latentes.
2. A Fórmula 120 compara intensidade, direção e configuração; a comparação exige indicadores compatíveis e, quando necessário, âncoras.
3. A Fórmula 121 identifica recorrências P–A–P; o novo critério impede interpretar recorrência como prova de identidade ou mecanismo invariável.
4. A Fórmula 122 mede variabilidade entre intensidades; variabilidade observada não resolve equivalência de modelos e deve ser condicionada à comparabilidade.
5. O Caderno 021 separa identidade, manifestação e indicador; o Caderno 022 demonstra uma fonte de não unicidade; este Caderno 023 especifica como testar e tentar refutar interpretações.

## 10. Limitações e salvaguardas

- Uma âncora pode estar errada, enviesada ou depender do mesmo mecanismo que deveria verificar.
- Múltiplos indicadores não são independentes apenas por terem nomes ou instrumentos diferentes.
- Um modelo pode ser identificável em um domínio e não identificável em outro.
- Uma diferença estatisticamente detectável pode ser irrelevante na prática.
- Ausência de diferença detectada não prova equivalência; equivalência requer margem e potência pré-especificadas.
- Transformações latentes podem preservar observações, mas a admissibilidade da transformação depende do significado e das restrições do domínio.
- A conclusão deve sempre declarar o protocolo, população, escalas, janela e condições em que vale.

## 11. Estado e próximo passo

Os exemplos algébricos deste documento podem ser verificados diretamente por substituição. Eles não constituem simulação, teste computacional ou validação empírica. Os cenários S1–S9 estão especificados como plano de execução; nenhum resultado numérico é reivindicado.

Próxima tarefa: transformar S1–S9 em testes automatizados, com geradores explícitos, sementes fixas, dados esperados e critérios de aprovação. Antes disso, realizar revisão da consistência matemática e da semântica de cada cenário. Preservar separadamente os resultados históricos dos novos experimentos.

**Nenhuma fórmula numerada foi criada, modificada ou renumerada.**
