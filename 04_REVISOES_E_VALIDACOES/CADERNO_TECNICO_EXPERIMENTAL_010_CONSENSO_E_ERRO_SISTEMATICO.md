# Caderno Técnico Experimental 010 — Consenso de múltiplos avaliadores e erros sistemáticos compartilhados

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Natureza:** simulação Monte Carlo de consenso de classificações  
**Status:** teste sintético; não é estudo com avaliadores humanos, instrumento real ou dados de campo.

## 1. Objetivo

O Caderno 009 mostrou que inversões de P/A e estados U podem reduzir a recuperação de episódios. A questão seguinte é saber se múltiplas classificações independentes podem melhorar a qualidade do perfil e, sobretudo, o que ocorre quando os avaliadores compartilham uma fonte sistemática de erro.

O objetivo é comparar:
- uma classificação isolada;
- consenso por maioria entre 3, 5 e 7 avaliadores simulados;
- erros individuais independentes;
- erro sistemático comum compartilhado por todos;
- concordância entre avaliadores versus acerto em relação à referência conhecida.

Essa distinção é importante: vários avaliadores podem concordar entre si e, ainda assim, estar errados pelo mesmo motivo.

## 2. Sequência de referência

Foi mantida a sequência sintética com três episódios P–A–P, usada no Caderno 009:

[
mathbf z=(P,A,P,P,A,P,P,A,P).
]

Os episódios verdadeiros são:

[
mathcal E_{mathrm{verd}}={(1,2,3),(4,5,6),(7,8,9)}.
]

A classificação é feita por posição; um episódio só é recuperado como verdadeiro quando os índices do triplo coincidem exatamente com os índices de referência.

## 3. Modelo de observadores simulados

Em cada posição e para cada avaliador:
- o estado verdadeiro é P ou A;
- ocorre ou não uma inversão individual, com probabilidade (e=0{,}03);
- ocorre ou não apagamento para U, com probabilidade (u=0{,}05).

Além desses erros individuais, introduzimos um erro sistemático comum:
- com probabilidade (c), a classificação verdadeira de uma posição é invertida para **todos** os avaliadores daquela posição;
- a inversão comum é gerada uma vez por posição e repetição;
- depois, cada avaliador ainda pode sofrer seu erro individual;
- apagamentos individuais continuam independentes.

Foram examinados:
- avaliadores por posição: (min{1,3,5,7});
- erro comum: (cin{0;0{,}01;0{,}03;0{,}05;0{,}10});
- erro individual: (e=0{,}03);
- apagamento individual: (u=0{,}05);
- repetições: 50.000 por combinação;
- sementes pseudoaleatórias determinísticas registradas no script de execução local.

O consenso foi definido assim:
- se P receber mais votos válidos que A, o resultado é P;
- se A receber mais votos válidos que P, o resultado é A;
- se houver empate ou todos os votos forem U, o resultado é U.

A regra não força decisão quando a evidência dos avaliadores é equilibrada ou insuficiente.

## 4. Métricas

- **Precisão:** proporção dos episódios detectados que coincidem exatamente com episódios verdadeiros.
- **Revocação:** proporção dos episódios verdadeiros recuperados entre todas as repetições.
- **Recuperação exata:** proporção de repetições em que os três episódios verdadeiros foram recuperados simultaneamente, sem falsos episódios.
- **Acurácia por posição:** proporção das nove classificações finais que coincidem com os nove estados verdadeiros.
- **Fleiss' kappa:** concordância categórica entre múltiplos avaliadores, ajustada pela concordância esperada ao acaso.

A revocação é uma medida por episódio ao longo de todas as repetições; recuperação exata é uma medida por repetição completa. Não são intercambiáveis.

## 5. Resultado com erros individuais, sem erro sistemático comum

Quando (c=0), os erros individuais são independentes entre avaliadores.

| Avaliadores | Precisão | Revocação | Recuperação exata dos 3 episódios | Acurácia média por posição |
|---:|---:|---:|---:|---:|
| 1 | 97,74% | 77,30% | 48,39% | 92,28% |
| 3 | 99,83% | 96,70% | 90,93% | 98,94% |
| 5 | 99,98% | 99,56% | 98,72% | 99,86% |
| 7 | 100,00%* | 99,95% | 99,84% | 99,98% |

* O valor não arredondado de precisão ficou abaixo de 100%; o arredondamento a duas casas produz 100,00%.

**Interpretação:** sob a hipótese artificial de erros independentes e sem viés comum, a votação majoritária reduz a probabilidade de uma classificação errada. A melhoria decorre diretamente da independência das falhas individuais.

## 6. Resultado com erro sistemático comum de 5%

Agora todos os avaliadores podem cometer o mesmo erro na mesma posição com probabilidade (c=0{,}05), além dos erros individuais de 3% e apagamento U de 5%.

| Avaliadores | Precisão | Revocação | Recuperação exata dos 3 episódios | Acurácia média por posição |
|---:|---:|---:|---:|---:|
| 1 | 93,29% | 64,65% | 30,61% | 87,64% |
| 3 | 95,83% | 80,49% | 57,33% | 94,01% |
| 5 | 96,01% | 82,84% | 62,55% | 94,91% |
| 7 | 96,03% | 83,14% | 63,10% | 95,04% |

**Interpretação:** acrescentar avaliadores ainda ajuda, mas o ganho diminui. Como a inversão sistemática afeta todos na mesma posição, a maioria não consegue eliminá-la.

A diferença entre cinco e sete avaliadores, neste cenário, é pequena: recuperação exata de 62,55% para 63,10%. O limite imposto pelo erro compartilhado permanece.

## 7. Sensibilidade ao erro sistemático comum

| Erro sistemático comum (c) | Avaliadores | Recuperação exata |
|---:|---:|---:|
| 0% | 1 | 48,39% |
| 0% | 3 | 90,93% |
| 0% | 5 | 98,72% |
| 0% | 7 | 99,84% |
| 1% | 3 | 83,49% |
| 1% | 5 | 90,13% |
| 1% | 7 | 91,10% |
| 3% | 3 | 68,98% |
| 3% | 5 | 75,03% |
| 3% | 7 | 75,72% |
| 5% | 3 | 57,33% |
| 5% | 5 | 62,55% |
| 5% | 7 | 63,10% |
| 10% | 3 | 35,21% |
| 10% | 5 | 38,30% |
| 10% | 7 | 38,78% |

O resultado indica que aumentar o número de avaliadores não substitui:
- calibração de instrumentos;
- definições operacionais independentes;
- diversidade de métodos;
- revisão de pressupostos;
- validação contra uma referência externa quando ela existir.

## 8. Concordância não é o mesmo que acurácia

Foi calculado o Fleiss' kappa em simulação adicional com cinco avaliadores, 50.000 repetições e categorias P/A/U. A acurácia do consenso foi calculada sobre os mesmos dados.

| Erro comum (c) | Fleiss' kappa | Acurácia do consenso |
|---:|---:|---:|
| 0% | 0,7063 | 99,86% |
| 1% | 0,7064 | 98,87% |
| 3% | 0,7090 | 96,85% |
| 5% | 0,7101 | 94,85% |
| 10% | 0,7145 | 89,87% |

A concordância corrigida pelo acaso não caiu nesta simulação; ela até aumentou ligeiramente, enquanto a acurácia caiu. O motivo é que o erro comum faz os avaliadores concordarem entre si mesmo quando concordam sobre uma classificação errada.

Portanto:
- kappa mede concordância entre avaliadores ajustada pelo acaso;
- acurácia mede concordância com os rótulos de referência conhecidos;
- sem rótulos de referência, concordância alta não prova que a classificação esteja correta;
- é necessário procurar erros compartilhados e vieses de método.

Referências metodológicas:
- Fleiss (1971), extensão de kappa para múltiplos avaliadores, discutida em revisão/tutorial de confiabilidade interavaliadores: https://pmc.ncbi.nlm.nih.gov/articles/PMC3402032/
- McHugh (2012), *Interrater reliability: the kappa statistic*: https://pmc.ncbi.nlm.nih.gov/articles/PMC3900052/
- Dawid & Skene (1979), estimação de taxas de erro individuais de observadores por algoritmo EM, mesmo quando a resposta verdadeira não está disponível: https://doi.org/10.2307/2346806

O modelo de Dawid–Skene é uma referência potencial para futura pesquisa com múltiplos avaliadores, mas depende de pressupostos sobre o processo de anotação e não elimina automaticamente erros sistemáticos compartilhados.

## 9. Relação com as Fórmulas 119–121

O resultado sugere uma camada auxiliar de qualidade de classificação, sem alterar as fórmulas:

- Estado: P, A, U ou NA.
- Número de avaliadores e métodos.
- Concordância entre avaliadores.
- Evidência de validação externa.
- Sensibilidade do método à característica investigada.
- Possível viés compartilhado.
- Incerteza residual.

A classificação final não deve ser definida por mera votação se os avaliadores usam o mesmo instrumento, o mesmo limiar ou a mesma fonte de dados. Diversidade de métodos pode ser mais informativa que quantidade de avaliadores idênticos.

**Regra candidata:** consenso é apoio à classificação, não prova de verdade. A decisão P/A/U/NA continua exigindo critérios e evidência do domínio.

## 10. Consequências para o método de pesquisa GENIALIDADE

1. **Independência importa:** a votação majoritária só reduz erros de forma forte quando as falhas são suficientemente independentes.
2. **Erro comum limita o ganho:** mais avaliadores com o mesmo viés não resolvem a causa do erro.
3. **Concordância não valida a verdade:** deve-se separar concordância interavaliadores de validade externa.
4. **U permanece necessário:** empate, falta de dados ou ausência de capacidade de detecção não deve ser forçada para P ou A.
5. **Rastreabilidade:** guardar a classificação de cada avaliador e o método utilizado, não apenas o rótulo final.
6. **Validação cega:** quando possível, usar um conjunto de referência ou revisão independente que não participe da construção do critério inicial.

## 11. Limitações

- A sequência contém apenas nove posições e três episódios.
- O erro por posição foi simplificado para inversão ou U.
- O erro sistemático comum foi gerado como inversão binária compartilhada; erros reais podem ter várias causas e correlações.
- Os avaliadores simulados têm a mesma taxa nominal de erro; não há heterogeneidade de competência.
- Não foi testado o aprendizado dos avaliadores ao longo do processo.
- Fleiss' kappa é calculado como estatística de concordância categórica, não como taxa de acerto.
- Nenhum avaliador humano ou dado de campo participou do teste.

## 12. Estado do avanço

**Demonstrado na simulação:**
- consenso de múltiplos avaliadores melhora a recuperação quando os erros individuais são independentes;
- erros sistemáticos compartilhados reduzem muito esse ganho;
- concordância interavaliadores pode permanecer alta enquanto a acurácia diminui;
- o número de avaliadores, isoladamente, não garante confiabilidade.

**Não demonstrado:**
- que a maioria seja o melhor agregador em aplicações reais;
- que kappa ou qualquer métrica isolada garanta validade;
- que a proposta GENIALIDADE tenha vantagem sobre métodos consolidados;
- que exista critério de classificação universal aplicável a todos os campos.

Este caderno complementa o Caderno 009 e a camada de estados das Fórmulas 115 e 119, mantendo os registros originais e a sequência cumulativa sem alterações.
