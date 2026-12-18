# Caderno Técnico Experimental 009 — Erros de classificação, estados desconhecidos e recuperação de episódios

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Natureza:** simulação Monte Carlo de erros na classificação P/A/U  
**Status:** teste sintético controlado; não é estimativa de erro de qualquer instrumento real.

## 1. Objetivo

Os Cadernos 006 e 007 aperfeiçoaram a definição operacional de episódios e verificaram a seleção não sobreposta. Mas esses procedimentos pressupõem que os estados P, A, U e NA foram classificados adequadamente.

Este experimento pergunta: **quanto a detecção de episódios cai quando presença e ausência são classificadas incorretamente ou quando observações ficam desconhecidas?**

O estudo também separa:
- episódios verdadeiros construídos no sinal de referência;
- episódios detectados a partir dos estados observados;
- episódios corretamente recuperados;
- episódios falsos;
- episódios verdadeiros perdidos.

## 2. Sequência de referência conhecida

Foi construída uma sequência com três episódios verdadeiros e não sobrepostos:

[
mathbf z=
(mathsf P,mathsf A,mathsf P,
mathsf P,mathsf A,mathsf P,
mathsf P,mathsf A,mathsf P).
]

Os episódios verdadeiros são:

[
mathcal E_{mathrm{verd}}=
{(1,2,3),(4,5,6),(7,8,9)}.
]

Cada bloco A é limitado por P nos dois lados. Não há U ou NA na referência verdadeira.

## 3. Modelo de erro de classificação

Para cada estado verdadeiro P ou A, foram aplicadas duas operações aleatórias independentes:

1. **Apagamento/indeterminação:** com probabilidade (u), o estado observado passa a U.
2. **Inversão:** se não foi apagado, com probabilidade (e), P é classificado como A e A é classificado como P.
3. **Classificação correta:** nos demais casos, o estado é mantido.

O experimento não atribui erro a NA porque a sequência de referência não contém esse estado. A influência de NA já foi tratada nos testes de continuidade do Caderno 007.

Foram executadas 50.000 repetições em cada combinação:
- erro de inversão (ein{0;0{,}02;0{,}05;0{,}10;0{,}20});
- probabilidade de apagamento U (uin{0;0{,}05;0{,}10}), nas combinações registradas na tabela;
- semente pseudoaleatória: 20261219.

Em cada repetição:
- os estados foram perturbados;
- os candidatos foram extraídos por blocos maximais de A limitados imediatamente por P;
- foi aplicada a seleção de episódios não sobrepostos do Caderno 007;
- os episódios detectados foram comparados com os três episódios de referência, exigindo correspondência exata de índices.

## 4. Métricas de avaliação

[
operatorname{Precisão}=
rac{TP}{TP+FP}
]

[
operatorname{Revocação}=
rac{TP}{TP+FN}
]

- TP (*true positives*): episódios detectados com os mesmos índices de um episódio verdadeiro.
- FP (*false positives*): episódios selecionados que não correspondem a nenhum episódio verdadeiro.
- FN (*false negatives*): episódios verdadeiros não recuperados.
- Precisão: proporção de episódios detectados que são verdadeiros.
- Revocação: proporção de episódios verdadeiros que foram recuperados.
- Probabilidade de recuperação total: frequência de repetições em que os três episódios verdadeiros foram recuperados exatamente e nenhum falso episódio foi incluído.
- Falso episódio por sequência: número médio de FP em cada repetição.
- Episódios selecionados por sequência: número médio de episódios retidos após a seleção não sobreposta.

Precisão e revocação são métricas de classificação; não são probabilidades de existência de um fenômeno e não substituem a análise de incerteza dos dados originais.

## 5. Resultados da simulação

| Inversão e | Apagamento u | Precisão | Revocação | FP médio por sequência | FN médio por sequência | Episódios selecionados por sequência | Recuperação exata dos 3 episódios |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0% | 0% | 100,00% | 100,00% | 0,000 | 0,000 | 3,000 | 100,00% |
| 2% | 0% | 98,59% | 92,97% | 0,040 | 0,211 | 2,829 | 83,48% |
| 5% | 0% | 95,92% | 83,05% | 0,106 | 0,509 | 2,597 | 63,12% |
| 10% | 0% | 90,77% | 68,68% | 0,209 | 0,940 | 2,270 | 38,74% |
| 20% | 0% | 76,51% | 45,42% | 0,418 | 1,637 | 1,781 | 13,29% |
| 5% | 5% | 95,98% | 71,70% | 0,090 | 0,849 | 2,241 | 39,85% |
| 5% | 10% | 95,95% | 61,11% | 0,077 | 1,167 | 1,911 | 24,30% |
| 10% | 10% | 90,67% | 50,70% | 0,156 | 1,479 | 1,678 | 15,15% |
| 20% | 10% | 77,55% | 34,30% | 0,298 | 1,971 | 1,327 | 5,33% |

Os resultados numéricos são frequências de simulação, não estimativas de erro de laboratório ou de observação real.

## Nota de precisão sobre as métricas

No cenário com 5% de inversão e sem apagamento, **83,05% é a revocação média por episódio**, isto é, a fração dos episódios verdadeiros recuperados ao longo de todas as repetições. Não é a proporção de repetições que recuperou os três episódios simultaneamente.

A **recuperação exata dos três episódios em uma mesma repetição** foi de **63,12%**. Com 5% de inversão e 5% de apagamento em U, a revocação foi de **71,70%**, enquanto a recuperação exata foi de **39,85%**. As métricas respondem a perguntas diferentes e devem sempre ser identificadas separadamente.

## 6. Interpretação

### 6.1 Pequenos erros já afetam a recuperação total

Com 2% de inversão de estado e nenhum apagamento, a revocação média caiu para aproximadamente 92,97%. Mesmo assim, a probabilidade de recuperar os três episódios exatamente foi de aproximadamente 83,48%.

Com 5% de inversão, a revocação caiu para 83,05%, e a recuperação exata de todos os episódios caiu para 63,12%.

Isso ocorre porque um episódio P–A–P exige que três classificações relacionadas sejam suficientemente corretas. Um erro em qualquer posição pode eliminar ou deslocar o episódio; erros em posições adjacentes podem ainda unir ou separar blocos de estado.

### 6.2 U preserva honestidade, mas pode bloquear detecção

Quando um estado se torna U, a regra de episódio contínuo não atravessa a incerteza. Isso diminui a quantidade detectada e protege contra a conversão automática de falta de evidência em ausência confirmada.

O número menor de episódios não significa que os fenômenos deixaram de existir. Significa que o protocolo deixou de ter classificação suficiente para confirmar o padrão.

### 6.3 Precisão alta e revocação menor

Em vários cenários, a precisão permaneceu relativamente alta enquanto a revocação caiu. O algoritmo preferiu deixar episódios sem confirmação em vez de completar padrões através de U ou estados incompatíveis.

Essa assimetria pode ser adequada quando falsos episódios são especialmente prejudiciais, mas pode não ser ótima para todos os domínios. O custo relativo de falsos positivos e falsos negativos deve ser definido antes da aplicação.

### 6.4 Seleção não sobreposta não corrige erros de classificação

O algoritmo do Caderno 007 seleciona intervalos compatíveis entre candidatos observados. Ele não recupera estados P ou A que foram classificados incorretamente e não corrige erros sistemáticos do método de medição.

A qualidade da classificação é uma etapa anterior e independente da seleção combinatória.

## 7. Consequências para as Fórmulas 119–121

1. **Fórmula 119:** a classificação P/A/U/NA deve ser acompanhada da evidência, do método, da sensibilidade e, quando possível, de uma estimativa de incerteza.
2. **Fórmula 120:** a existência de um triplo admissível depende dos estados observados; um erro em qualquer posição pode alterar o conjunto de triplos.
3. **Fórmula 121:** a seleção de episódios não sobrepostos opera sobre candidatos; ela não demonstra que esses candidatos representam os episódios verdadeiros.
4. **Estado U:** é preferível bloquear uma conclusão quando a evidência é insuficiente em vez de forçar P ou A.
5. **Estado A:** só deve ser atribuído quando o protocolo for suficientemente sensível para detectar a relação-alvo caso ela estivesse presente.
6. **Rastreabilidade:** armazenar as observações originais e as classificações, para que uma revisão do critério não apague o histórico.

## 8. Aperfeiçoamento candidato: registro de confiança sem substituir P/A/U/NA

Uma possível melhoria operacional é manter, além do estado categórico, um registro de confiança ou qualidade da evidência. Por exemplo:
- estado: P, A, U ou NA;
- método de detecção;
- sensibilidade estimada;
- limiar aplicado;
- qualidade dos dados;
- incerteza da medida;
- justificativa de P/A/U/NA.

Essa informação adicional não deve converter diretamente uma probabilidade em estado sem limiar justificado. Tampouco pode substituir U por um “P fraco” ou “A fraco” sem definição formal. É uma camada complementar a ser testada, não uma nova fórmula aprovada.

## 9. Limitações do experimento

- Apenas três episódios verdadeiros e nove posições foram usados.
- Erros foram considerados independentes entre posições; erros reais podem ser correlacionados.
- O apagamento sempre gera U; não foram testados erros de NA.
- A correspondência foi exata por índices; aplicações com escalas contínuas podem exigir tolerância ou correspondência aproximada predefinida.
- A seleção priorizou número máximo de episódios não sobrepostos, não a intensidade ou qualidade.
- O experimento não mede confiabilidade de nenhum instrumento real.
- Não testa causalidade, previsão ou superioridade metodológica.

## 10. Próximas experiências

1. Aumentar número e duração dos episódios de referência.
2. Simular erros sistemáticos, dependência entre erros e sensibilidade variável entre escalas.
3. Comparar protocolos com e sem U e medir o custo de cada tipo de erro.
4. Testar classificação probabilística calibrada e critérios de decisão pré-registrados.
5. Avaliar se a confiança adicional melhora precisão e revocação em dados independentes.
6. Replicar os testes com bases públicas em que haja referência ou rótulos de qualidade conhecidos.

## 11. Estado deste caderno

**Demonstrado na simulação:** erros de classificação e estados desconhecidos reduzem a recuperação de episódios; U evita atravessar lacunas, mas pode diminuir revocação; seleção de intervalos não corrige erros anteriores.

**Ainda não demonstrado:** desempenho em qualquer sistema real, melhor limiar universal, superioridade metodológica ou validade científica geral das Fórmulas 119–121.

Este caderno complementa os Cadernos 006–008, sem substituir fórmulas, renumerar registros ou converter resultados sintéticos em evidência empírica.
