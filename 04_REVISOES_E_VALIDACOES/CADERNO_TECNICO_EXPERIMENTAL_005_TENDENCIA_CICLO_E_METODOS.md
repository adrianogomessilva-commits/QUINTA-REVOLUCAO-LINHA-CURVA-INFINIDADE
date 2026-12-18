# Caderno Técnico Experimental 005 — Separação entre tendência e ciclo e sensibilidade ao método

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Conjunto:** Statsmodels macrodata, Estados Unidos, 1959Q1–2009Q3  
**Natureza:** comparação de métodos de transformação e remoção de tendência  
**Status:** exploração descritiva com dados históricos públicos; não é inferência causal nem validação geral das fórmulas.

## 1. Pergunta

No Caderno 003, a correlação entre níveis de desemprego e inflação cresceu com suavização temporal. Os Cadernos 004 mostraram que as duas séries têm persistência e que os diagnósticos de raiz unitária são sensíveis à especificação.

A pergunta agora é: **o sinal e a intensidade da relação permanecem iguais quando separamos tendência e flutuação de curto/médio prazo por métodos diferentes?**

A finalidade é verificar se a associação observada nas escalas maiores pode estar concentrada nas tendências de baixa frequência, enquanto as flutuações em torno das tendências se comportam de outra forma.

## 2. Decomposição Hodrick–Prescott (HP)

O filtro HP decompõe a série (y_t) em tendência (\tau_t) e componente cíclico (c_t):

\[
y_t=\tau_t+c_t.
\]

A tendência minimiza:

\[
\sum_{t=1}^{T}(y_t-\tau_t)^2+
\lambda\sum_{t=2}^{T-1}
\left[(\tau_{t+1}-\tau_t)-(\tau_t-\tau_{t-1})\right]^2.
\]

- (y_t): observação da série no trimestre t;
- (\tau_t): tendência estimada;
- (c_t): componente cíclico, calculado como (y_t-\tau_t);
- (T): número de observações;
- (\lambda): parâmetro de suavização da tendência;
- (t): índice temporal;
- (\sum): soma no intervalo especificado;
- (\Delta^2\tau_t), representado pelo termo entre colchetes: segunda diferença da tendência.

O Statsmodels 0.14.6 documenta (\lambda=1600) como valor sugerido para dados trimestrais, mas isso é uma convenção de uso, não uma garantia de adequação a toda série. Documentação: https://www.statsmodels.org/v0.14.6/generated/statsmodels.tsa.filters.hp_filter.hpfilter.html

## 3. Associação das tendências e dos componentes cíclicos

Para (\lambda=1600):

| Componentes comparados | Pearson (r) | Spearman (\rho) |
|---|---:|---:|
| Tendência do desemprego × tendência da inflação | +0,474407 | +0,442136 |
| Ciclo do desemprego × ciclo da inflação | −0,401172 | −0,464729 |

**Achado:** a associação entre as tendências estimadas é positiva, mas a associação entre os ciclos estimados é negativa. Isso é bem diferente da leitura simplificada de que “a correlação cresce em escalas maiores”.

A leitura mais prudente é que o resultado depende de qual componente da série está sendo comparado. Tendência e ciclo respondem a perguntas diferentes.

## 4. Sensibilidade do componente cíclico ao parâmetro λ

| (\lambda) | Pearson entre ciclos | Spearman entre ciclos |
|---:|---:|---:|
| 100 | −0,258977 | −0,295712 |
| 400 | −0,346072 | −0,397422 |
| 1.600 | −0,401172 | −0,464729 |
| 6.400 | −0,420464 | −0,500286 |
| 25.600 | −0,393708 | −0,458767 |

Em todas as cinco escolhas, a correlação entre ciclos permaneceu negativa. Sua magnitude variou. Isso é uma regularidade dentro dessas escolhas e deste conjunto, mas não prova que o ciclo econômico “verdadeiro” tenha uma correlação negativa fixa.

## 5. Sensibilidade a outros métodos de remoção de tendência

### 5.1 Remoção de tendência linear

Cada série foi regredida contra uma constante e uma tendência temporal linear; a correlação entre resíduos foi:

- Pearson: +0,071802;
- Spearman: +0,090499.

Esse método remove apenas uma tendência linear estimada. Não separa, necessariamente, componentes econômicos de tendência e ciclo.

### 5.2 Primeiras diferenças

No Caderno 003, a correlação entre as primeiras diferenças trimestrais foi:

- Pearson: −0,143210;
- Spearman: −0,170579.

A primeira diferença mede variações de um trimestre para o seguinte, e não níveis ou tendências de longo prazo.

### 5.3 Comparação resumida

| Transformação | Pearson | Spearman | Interpretação |
|---|---:|---:|---|
| Níveis originais | +0,065015 | +0,103707 | associação contemporânea entre níveis |
| Resíduos de tendência linear | +0,071802 | +0,090499 | associação após retirar tendência linear |
| Primeiras diferenças | −0,143210 | −0,170579 | associação entre mudanças trimestrais |
| Ciclos HP, (\lambda=1600) | −0,401172 | −0,464729 | associação entre componentes cíclicos estimados |
| Tendências HP, (\lambda=1600) | +0,474407 | +0,442136 | associação entre tendências estimadas |

**Conclusão intermediária:** não existe um único coeficiente que represente “a relação” sem especificar a transformação. Os resultados positivos entre tendências e negativos entre diferenças/ciclos não são necessariamente contraditórios: medem componentes e horizontes distintos.

## 6. Comparação com uma abordagem de regressão preditiva (Hamilton)

James D. Hamilton (2018) criticou o filtro HP, argumentando que ele pode introduzir relações dinâmicas artificiais, especialmente em extremidades de amostra, e propôs uma abordagem baseada em regressão de (y_{t+h}) sobre as quatro observações mais recentes disponíveis em t.

Uma forma simplificada da regressão usada como comparação é:

\[
y_{t+h}=\alpha+\beta_0y_t+\beta_1y_{t-1}
+\beta_2y_{t-2}+\beta_3y_{t-3}+\varepsilon_{t+h}.
\]

- (y_{t+h}): valor futuro da variável após h trimestres;
- (y_t,y_{t-1},y_{t-2},y_{t-3}): quatro observações mais recentes disponíveis na origem t;
- (h): horizonte de previsão, em trimestres;
- (\alpha): intercepto;
- (\beta_0,\ldots,\beta_3): coeficientes estimados;
- (\varepsilon_{t+h}): erro de previsão/resíduo;
- (t): índice de origem temporal.

Os resíduos das regressões separadas foram alinhados no trimestre previsto e comparados entre desemprego e inflação:

| Horizonte h | Duração | Observações alinhadas | Pearson entre resíduos | Spearman | R² desemprego | R² inflação |
|---:|---|---:|---:|---:|---:|---:|
| 4 | 1 ano | 196 | −0,253814 | −0,251221 | 0,622817 | 0,328762 |
| 8 | 2 anos | 192 | −0,252173 | −0,244877 | 0,249050 | 0,155864 |
| 12 | 3 anos | 188 | −0,164921 | −0,187437 | 0,087391 | 0,089159 |
| 16 | 4 anos | 184 | −0,143162 | −0,170145 | 0,042618 | 0,109805 |

O resultado continua negativo para os quatro horizontes, mas a magnitude diminui com o horizonte. Esses resíduos são uma transformação preditiva específica, e não são equivalentes aos ciclos HP nem às primeiras diferenças.

Referência principal: Hamilton, J. D. (2018), *Why You Should Never Use the Hodrick-Prescott Filter*, The Review of Economics and Statistics, 100(5), 831–843. NBER: https://www.nber.org/papers/w23429

A crítica ao HP é relevante, mas não deve ser transformada em dogma: a literatura posterior também discute limitações do filtro de Hamilton e compromissos entre os métodos. Uma análise de 2024 examina diferenças nas propriedades cíclicas dos filtros HP e Hamilton: https://doi.org/10.1016/j.red.2024.101237

## 7. Análise separada dos subperíodos

O HP foi reaplicado separadamente a cada subperíodo, com (\lambda=1600). Isso evita usar diretamente uma tendência estimada com observações dos dois regimes, embora introduza novas questões nas extremidades de cada janela.

| Período | Observações | Correlação das tendências HP | Correlação dos ciclos HP |
|---|---:|---:|---:|
| 1959Q1–1983Q4 | 100 | +0,472039 | −0,577024 |
| 1984Q1–2009Q3 | 103 | +0,362118 | −0,166210 |
| Amostra inteira | 203 | +0,474407 | −0,401172 |

O ciclo continua negativo nos dois subperíodos, mas é bem mais fraco no segundo. Isso sugere heterogeneidade temporal e impede assumir um coeficiente cíclico único e invariável.

**Limite importante:** o HP é um filtro bilateral e os pontos de extremidade de cada amostra são especialmente sensíveis à forma como a tendência é estimada. O corte em dois subperíodos não remove esse problema; pode torná-lo mais relevante por reduzir o tamanho de cada série.

## 8. Limitações do filtro HP e por que o resultado não é uma “comprovação”

O HP foi usado como análise de sensibilidade, não como árbitro da verdade econômica. Hamilton (2018) documenta riscos de relações dinâmicas artificiais induzidas pelo filtro e problemas nas extremidades. Por isso:
- não se deve eleger a correlação cíclica HP como resultado definitivo;
- não se deve escolher (\lambda) somente porque produz a correlação desejada;
- o resultado deve ser comparado com diferenças, tendência linear, filtros alternativos e modelos dinâmicos;
- relações entre tendências podem refletir movimentos lentos comuns, não uma ligação causal entre as variáveis;
- a separação entre tendência e ciclo depende do método e do parâmetro escolhido.

Uma crítica posterior ao filtro de Hamilton também aponta que alternativas possuem seus próprios compromissos; nenhuma transformação é neutra.

## 9. Relevância para a Linha/Curva da Infinitude

O exercício fortalece uma orientação metodológica para as Fórmulas 119–122:

1. O perfil deve identificar a transformação e a escala efetivamente observada.
2. A intensidade (q) precisa indicar qual grandeza está sendo comparada: correlação de níveis, correlação de primeiras diferenças, correlação de tendências, correlação de ciclos ou resíduo preditivo.
3. A direção (\eta) pode mudar conforme o componente e o método, e essa mudança não deve ser confundida com ausência geral de relação.
4. Se a medida muda de significado entre métodos, a comparabilidade deve ser marcada como indeterminada ou condicionada, nunca presumida.
5. Um padrão P–A–P obtido em diferentes transformações pode ser efeito do filtro, da janela ou da definição operacional. As escalas precisam ser da mesma natureza para que o perfil tenha interpretação consistente.
6. Uma possível utilidade do sistema é manter um registro claro das definições e comparações, mas esse ganho ainda precisa ser medido contra métodos econométricos estabelecidos.

## 10. Conclusão provisória

**Resultado observado:** a correlação entre as tendências estimadas é positiva; a correlação entre os ciclos HP é negativa, e a associação entre resíduos do método preditivo de Hamilton também é negativa. O sinal e a magnitude mudam conforme o componente e o método analisado.

**O que isso indica:** a correlação positiva obtida com suavização de níveis no Caderno 003 não representa, por si, uma relação econômica única ou estável. Parte importante da diferença aparece quando tendência e flutuação são separadas.

**O que ainda não foi demonstrado:** causalidade, cointegração, previsão robusta, mecanismo econômico único, vantagem das fórmulas, ineditismo ou generalização a outros períodos e países.

## 11. Próxima bateria de pesquisa

- Reproduzir a comparação em outros conjuntos históricos públicos e em outro país.
- Testar filtros alternativos com seus pressupostos e parâmetros explicitados.
- Avaliar estabilidade dos resultados em janelas móveis, tratando dependência e extremidades.
- Comparar modelos dinâmicos convencionais antes de qualquer classificação P/A/U/NA.
- Só depois definir estados econômicos específicos e testar a contribuição adicional do perfil das Fórmulas 119–122.

O registro preserva a sequência cumulativa: este caderno complementa os Cadernos 003 e 004; não altera nem substitui fórmulas anteriores.
