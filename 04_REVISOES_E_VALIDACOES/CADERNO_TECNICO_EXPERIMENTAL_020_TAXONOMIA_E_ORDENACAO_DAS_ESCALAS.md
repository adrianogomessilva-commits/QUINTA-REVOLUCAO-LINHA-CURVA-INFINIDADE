# Caderno Técnico Experimental 020 — Taxonomia, ordenação e comparabilidade das escalas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação conceitual e metodológica; sem novos cálculos ou validação empírica.

## 1. Problema que precisa ser resolvido

As Fórmulas 119–121 usam sequências de escalas e índices. Entretanto, a palavra “escala” pode representar grandezas distintas: resolução, extensão, duração de agregação, tamanho de amostra, nível organizacional ou faixa de energia. Ordenar essas escalas apenas por um índice pode produzir uma aparência de continuidade que não existe no domínio.

Este caderno propõe uma ficha de descrição e regras de comparabilidade. Não presume que todas as escalas possam ser reduzidas a uma única linha.

## 2. Descritor mínimo de uma escala

Cada escala observada deve ser descrita por uma ficha:

| Campo | Pergunta |
|---|---|
| Domínio | Em qual sistema ou campo a escala existe? |
| Dimensão | Espacial, temporal, energética, organizacional, estatística ou outra? |
| Grandeza ordenadora | Qual propriedade define “maior”, “menor” ou a posição? |
| Unidade | Qual unidade acompanha a grandeza, quando aplicável? |
| Resolução | Qual é o menor detalhe distinguível? |
| Extensão | Qual intervalo, área ou domínio total é coberto? |
| Agregação | Como observações elementares são agrupadas? |
| Método | Como a escala é observada ou construída? |
| Incerteza | Qual a precisão, erro ou faixa de incerteza? |
| Compatibilidade | Com quais outras escalas pode ser comparada e por quê? |

Uma escala não deve ser descrita apenas por um rótulo como “micro”, “meso” ou “macro” sem definição operacional.

## 3. Três relações diferentes entre escalas

### 3.1 Ordem

Uma ordem responde se uma escala vem antes/depois ou é menor/maior segundo uma grandeza explicitamente escolhida. A ordem deve declarar seu critério. Exemplo: janelas temporais de 1 dia, 1 mês e 1 ano podem ser ordenadas por duração.

### 3.2 Distância

Uma distância exige uma função métrica ou medida de separação apropriada ao domínio. A diferença entre posições i e j numa lista, j−i, é ordinal; não é automaticamente uma distância física ou quantitativa.

### 3.3 Comparabilidade

Duas escalas são comparáveis para uma pergunta quando a medida, a definição operacional, a unidade, o método e o significado do resultado permitem a comparação. Estarem ordenadas não basta para serem comparáveis.

Essas três relações não devem ser confundidas.

## 4. Ordem total, ordem parcial e escalas incomparáveis

- **Ordem total:** cada par de escalas pode ser ordenado segundo um único critério consistente.
- **Ordem parcial:** alguns pares podem ser ordenados, enquanto outros permanecem incomparáveis.
- **Sem ordem justificável:** a pergunta não fornece critério válido para ordenar as escalas.

Exemplo: numa observação espacial, a extensão coberta pode aumentar enquanto a resolução fica mais grosseira. Uma escala pode cobrir uma região maior, mas distinguir menos detalhes. “Maior escala” é ambíguo até declarar se o critério é extensão, resolução ou outro.

Em análises multivariadas, diferentes dimensões podem formar uma estrutura parcialmente ordenada. Não se deve forçar uma ordem total apenas para preencher os índices σ₁,…,σₘ.

## 5. Regras para as Fórmulas 119–121

1. Só construir perfil ordenado quando a ordem for justificada e registrada.
2. Se houver ordem parcial, analisar apenas cadeias comparáveis e registrar os pares incomparáveis.
3. Não calcular intervalos entre índices como se fossem distâncias físicas.
4. Se a ordem depender de mais de uma dimensão, declarar qual dimensão governa a sequência usada em cada análise.
5. A classificação P/A/U/NA deve usar protocolo apropriado à escala, sem presumir que o mesmo limiar bruto sirva a todas.
6. Um padrão P–A–P indica alternância de estados na sequência definida; não implica desaparecimento temporal, transformação física ou causalidade.

## 6. Regras para a Fórmula 120 e a Fórmula 122

A comparação de intensidade exige mais que uma unidade escrita igual. É necessário verificar:
- mesma definição do construto;
- mesma direção e população-alvo, ou transformação justificável;
- unidade e normalização compatíveis;
- método e faixa de sensibilidade;
- incerteza de medição;
- efeito de agregação e resolução.

A padronização estatística pode facilitar comparação, mas não garante equivalência conceitual. Uma pontuação padronizada de dois construtos diferentes não se torna automaticamente a mesma grandeza.

Para a Fórmula 122, intensidades incompatíveis não devem ser reunidas num único vetor. Se a compatibilidade não puder ser defendida, manter séries separadas ou registrar a comparação como indeterminada.

## 7. Exemplos de aplicação

### Temporal
Escalas de 1 dia, 1 mês e 1 ano podem ser ordenadas por duração. Ainda assim, médias mensais e anuais têm diferentes efeitos de agregação e não são medidas intercambiáveis sem explicitar a transformação.

### Espacial
Resolução de 10 m e resolução de 1 km podem ser ordenadas por tamanho de célula, mas a extensão coberta também importa. Aumentar a extensão e reduzir a resolução são mudanças distintas.

### Organizacional
Indivíduo, equipe, organização e setor podem representar níveis hierárquicos, mas a relação observada no nível individual não é automaticamente equivalente à relação agregada no nível setorial. Evitar inferência ecológica ou atomística.

Estes exemplos são ilustrativos; não são resultados empíricos do projeto.

## 8. Checklist antes de aceitar um perfil multiescalar

- [ ] A escala tem definição operacional?
- [ ] A grandeza ordenadora foi declarada?
- [ ] Unidade e resolução estão registradas?
- [ ] Extensão e agregação foram descritas?
- [ ] A ordem é total ou parcial?
- [ ] As comparações usadas são válidas para a pergunta?
- [ ] A diferença entre índices não está sendo confundida com distância?
- [ ] Limiares e sensibilidade são adequados a cada escala?
- [ ] A incerteza e as limitações foram registradas?

Se um item essencial não puder ser respondido, a análise deve ser limitada ou marcada como indeterminada, em vez de preencher a lacuna por suposição.

## 9. Relação com os Cadernos 018 e 019

- O Caderno 018 identificou a necessidade de ordenar escalas e distinguir índice ordinal de distância.
- O Caderno 019 definiu um fluxo de decisão para P/A/U/NA.
- O Caderno 020 detalha como descrever escalas, declarar a ordem e avaliar comparabilidade antes de aplicar esse fluxo.

Os três documentos formam uma sequência metodológica, não uma comprovação empírica.

## 10. Conclusão e próxima etapa

O aperfeiçoamento consiste em impedir que “multiescalar” signifique apenas colocar observações diferentes numa lista. A escala precisa ter significado, dimensão, resolução, extensão, método e critério de ordenação.

Próxima etapa: transformar o checklist em casos de teste sintéticos com escalas temporais, espaciais e organizacionais; verificar se o protocolo recusa corretamente comparações inválidas e aceita somente as comparações justificadas. Esses testes deverão ser implementados e executados antes de qualquer alegação de validação.

**Nenhuma fórmula numerada foi criada, alterada ou renumerada neste caderno.**
