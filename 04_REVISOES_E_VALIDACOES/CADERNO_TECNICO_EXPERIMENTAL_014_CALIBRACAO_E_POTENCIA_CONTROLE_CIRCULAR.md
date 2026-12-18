# Caderno Técnico Experimental 014 — Calibração e potência sob autocorrelação: controle circular versus Pearson

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa, cálculo e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** simulação sintética reproduzível; resultados preliminares, condicionados ao processo gerador e ao controle adotado.

## 1. Pergunta de pesquisa

Além de controlar falsos positivos quando duas séries autocorrelacionadas são independentes, um procedimento por deslocamento circular consegue detectar relações cruzadas conhecidas? Qual é o compromisso entre calibração sob a hipótese nula e potência sob alternativas de intensidades diferentes?

Este caderno amplia o Caderno 013. Não substitui os resultados anteriores nem os generaliza para dados observacionais.

## 2. Desenho experimental

Foram avaliados três cenários, cada um com **1.500 repetições Monte Carlo**, séries finais de **N = 240** observações, parâmetro autorregressivo **φ = 0,80**, nível nominal de significância **α = 0,05** e **B = 199** surrogates por teste circular.

### 2.1 Hipótese nula: séries independentes

Em cada repetição, foram geradas duas séries AR(1) independentes:

\[
X_t=\phi X_{t-1}+\epsilon_t,\qquad
Y_t=\phi Y_{t-1}+\nu_t.
\]

As inovações de X e Y foram independentes. Foi usado aquecimento (burn-in) de 500 observações, descartado antes da análise. Sob este cenário, a ausência de dependência cruzada é conhecida por construção.

### 2.2 Alternativas: relação cruzada conhecida

Foram geradas séries com uma influência defasada de X sobre Y:

\[
Y_t=\phi Y_{t-1}+\beta X_{t-1}
+\sqrt{1-\phi^2}\,\eta_t,
\]

em que X e η são processos AR(1) independentes, ambos com φ = 0,80, e β assume os valores 0,50 e 1,00. Foi aplicado burn-in de 500 observações; a análise usa as 240 observações seguintes. As séries foram centralizadas e padronizadas antes dos testes.

**Interpretação:** β controla a intensidade do termo cruzado neste processo gerador. Não deve ser interpretado como uma medida universal ou diretamente transferível de efeito em dados reais.

## 3. Procedimentos comparados

1. **Pearson convencional:** correlação contemporânea de Pearson e valor-p bilateral convencional, que trata as observações como independentes. É um comparador deliberadamente simples; sua validade inferencial é questionável sob autocorrelação.
2. **Deslocamento circular:** correlação contemporânea observada comparada com 199 correlações obtidas ao deslocar circularmente Y. Foram elegíveis deslocamentos de 11 a 229 posições, evitando alinhamentos próximos de zero e da volta completa. O valor-p empírico bilateral foi calculado com correção +1:

\[
p_{circ}=\frac{1+\sum_{b=1}^{B}
I(|r_b^*|\geq |r_{obs}|)}{B+1}.
\]

**Glossário:** \(p_{circ}\) é o valor-p empírico circular; B é o número de surrogates (199); b identifica cada surrogate; I(·) é a função indicadora (1 se a condição for verdadeira, 0 caso contrário); \(r_b^*\) é a correlação no deslocamento b; \(r_{obs}\) é a correlação observada; |·| indica valor absoluto; Σ representa a soma.

O teste circular usa a mesma estatística de correlação contemporânea nos dados observados e nos surrogates. Portanto, este ensaio não avalia busca otimizada de defasagens nem correção por múltiplas defasagens.

## 4. Resultados

### 4.1 Taxas de rejeição observadas

| Cenário | Pearson convencional | Deslocamento circular |
|---|---:|---:|
| Nulo: β = 0 / séries independentes | 537/1.500 = **35,80%** | 82/1.500 = **5,47%** |
| Alternativa: β = 0,50 | 1.457/1.500 = **97,13%** | 1.089/1.500 = **72,60%** |
| Alternativa: β = 1,00 | 1.500/1.500 = **100,00%** | 1.487/1.500 = **99,13%** |

### 4.2 Intervalos de confiança de 95% (Wilson)

| Cenário | Pearson convencional | Deslocamento circular |
|---|---:|---:|
| Nulo | 33,41%–38,26% | 4,43%–6,73% |
| β = 0,50 | 96,16%–97,86% | 70,29%–74,80% |
| β = 1,00 | 99,74%–100,00% | 98,52%–99,49% |

Os intervalos são intervalos binomiais de Wilson para a proporção de rejeições nas 1.500 repetições de cada cenário. Eles representam incerteza Monte Carlo da taxa estimada, não incerteza sobre todos os possíveis processos temporais.

## 5. Interpretação crítica

1. **Calibração sob o nulo:** Pearson convencional rejeitou 35,80% das vezes, muito acima dos 5% nominais, neste processo autocorrelacionado. O controle circular rejeitou 5,47%; seu intervalo de Wilson inclui 5%.
2. **Potência na alternativa β = 0,50:** o controle circular rejeitou 72,60% das vezes. A taxa é menor que a de Pearson, mas a comparação deve ser lida junto ao forte excesso de falsos positivos de Pearson no cenário nulo.
3. **Potência na alternativa β = 1,00:** ambos rejeitaram em quase todas as repetições; o controle circular alcançou 99,13%.
4. A potência depende do processo gerador, do tamanho da amostra, da autocorrelação, da intensidade cruzada, da estatística escolhida e do controle nulo.
5. O deslocamento circular depende de pressupostos como estacionariedade e adequação da invariância por deslocamento. Tendências, sazonalidade, quebras, efeitos de borda e relações com defasagem variável podem comprometer sua interpretação.
6. A alternativa foi construída para conter influência cruzada defasada; a correlação contemporânea pode detectar parte dela porque X é autocorrelacionado. Isso não significa que o teste identifique corretamente a defasagem ou o mecanismo.
7. A simulação não estabelece validade universal do controle circular, causalidade em dados observacionais, nem vantagem geral das Fórmulas 119–122.

## 6. Consequências metodológicas para as Fórmulas 119–122

- **119–120:** a classificação P/A/U/NA precisa depender de um teste e de um controle compatíveis com a pergunta e com as propriedades dos dados. O controle nulo deve ser escolhido antes de interpretar o perfil multiescalar.
- **121:** a frequência de episódios P–A–P deve ser comparada com a distribuição de episódios sob controles nulos; episódios sobrepostos não podem ser contados automaticamente como independentes.
- **122:** a dispersão das intensidades entre reaparecimentos precisa considerar dependência entre episódios e incerteza do procedimento de detecção.
- Um resultado não significativo não prova ausência; a classificação A exige sensibilidade suficiente e escopo operacional explícito. Quando isso não puder ser demonstrado, U é mais adequado.

## 7. Limitações e próximos experimentos

1. Repetir com outros valores de φ, comprimentos de série e intensidades β.
2. Comparar controles circulares, phase randomization, IAAFT e bootstrap em blocos em cenários nos quais suas hipóteses sejam explicitadas.
3. Avaliar distribuição marginal assimétrica, caudas pesadas, heterocedasticidade, sazonalidade, tendência e quebras estruturais.
4. Medir fidelidade dos surrogates por ACF, espectro, distribuição marginal e diagnóstico de convergência.
5. Avaliar testes direcionados a defasagens, com controle de multiplicidade quando várias defasagens ou escalas forem examinadas.
6. Incluir cenários com relações não lineares, relações intermitentes e mudanças de regime.
7. Aplicar a dados reais somente com hipótese nula específica do domínio, baseline estabelecido e validação fora da amostra.

## 8. Conclusão provisória

Neste desenho sintético, Pearson convencional apresentou forte inflação de rejeições sob independência e autocorrelação (35,80%). O deslocamento circular ficou próximo do nível nominal (5,47%) e detectou relações cruzadas simuladas com taxas de 72,60% para β = 0,50 e 99,13% para β = 1,00. O resultado evidencia a necessidade de avaliar conjuntamente calibração e potência; não prova que o deslocamento circular seja adequado a qualquer série nem valida empiricamente as fórmulas do projeto.

---
**Princípio de integridade:** os valores são resultados de uma simulação sintética com parâmetros declarados. Não são observações reais, não demonstram causalidade fora do processo gerador e não autorizam alegações de universalidade, ineditismo ou superioridade geral.
