# Caderno Técnico Experimental 003 — Relação temporal em dados macroeconômicos públicos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Natureza:** exploração inicial com dados históricos públicos reais  
**Status:** análise descritiva multiescalar; inferência e validação independente pendentes.

## 1. Por que este conjunto de dados foi escolhido

Depois dos testes sintéticos 001 e 002, foi iniciado um primeiro exercício com dados observados publicamente disponíveis. O conjunto `macrodata`, distribuído pelo pacote Statsmodels, contém 203 observações trimestrais dos Estados Unidos, de 1959Q1 a 2009Q3, e 14 variáveis. A documentação informa que os dados vêm do Federal Reserve Bank of St. Louis (FRED), exceto a taxa de desemprego, obtida do Bureau of Labor Statistics (BLS).

Fonte de referência e definição das variáveis:
https://www.statsmodels.org/stable/datasets/generated/macrodata.html

A amostra é histórica e termina em 2009Q3. Ela é usada como conjunto de estudo reproduzível, não como retrato da economia atual.

## 2. Pergunta de investigação

Como a associação observada entre taxa de desemprego e inflação varia quando os dados são examinados em escalas temporais diferentes?

A pergunta não é se o desemprego causa inflação, nem se uma curva econômica universal foi comprovada. A pergunta é somente como a medida de associação muda sob diferentes transformações e escalas.

## 3. Variáveis utilizadas

- **Desemprego (`unemp`):** taxa de desemprego ajustada sazonalmente, em porcentagem.
- **Inflação (`infl`):** taxa anualizada calculada pela documentação como (400\times\ln(CPI_t/CPI_{t-1})). A primeira observação, 1959Q1, aparece como zero por não haver observação trimestral anterior para o cálculo.

Foram utilizadas as 203 observações. Em um teste de sensibilidade separado, a primeira observação foi excluída.

## 4. Método A — Suavização gaussiana em diferentes escalas temporais

Cada série foi suavizada separadamente com filtro gaussiano de desvio-padrão (\sigma), medido em trimestres. Depois foi calculada a correlação de Pearson entre as séries suavizadas. O filtro foi aplicado com tratamento refletido nas extremidades (`mode="reflect"`).

\[
u_{\sigma}=G_{\sigma}*u,\qquad
\pi_{\sigma}=G_{\sigma}*\pi
\]

\[
r_{\sigma}=\operatorname{Corr}(u_{\sigma},\pi_{\sigma})
\]

Onde:
- (u): série trimestral de desemprego;
- (\pi): série trimestral de inflação;
- (G_{\sigma}): filtro gaussiano de escala (\sigma);
- (\sigma): desvio-padrão do filtro, em trimestres;
- ( * ): convolução;
- (r_{\sigma}): correlação de Pearson entre as séries suavizadas.

A documentação oficial do SciPy descreve o parâmetro `sigma` como o desvio-padrão do filtro gaussiano:
https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.gaussian_filter1d.html

### Resultados

| Escala gaussiana (\sigma) (trimestres) | Aproximação temporal | Pearson (r) | Spearman (\rho) |
|---:|---|---:|---:|
| 0 | sem suavização | +0,065015 | +0,103707 |
| 0,5 | escala muito curta | +0,076234 | +0,114405 |
| 1 | 1 trimestre | +0,102095 | +0,123608 |
| 2 | 2 trimestres | +0,160115 | +0,159721 |
| 4 | 1 ano | +0,309223 | +0,288637 |
| 8 | 2 anos | +0,518652 | +0,489182 |
| 12 | 3 anos | +0,607276 | +0,543831 |
| 16 | 4 anos | +0,658868 | +0,565793 |

A associação positiva calculada aumenta com a suavização gaussiana nesta amostra. O resultado é descritivo: os valores não provam causalidade, previsão ou estabilidade futura.

## 5. Método B — Médias móveis em janelas temporais

Como comparação, foram calculadas médias móveis centradas com janelas de 1, 4, 8, 16, 24, 32 e 40 trimestres. As janelas se sobrepõem, e por isso as observações resultantes não são independentes.

| Janela (w) | Duração aproximada | Número de médias válidas | Pearson (r) | Spearman (\rho) |
|---:|---|---:|---:|---:|
| 1 | 1 trimestre | 203 | +0,065015 | +0,103707 |
| 4 | 1 ano | 200 | +0,115024 | +0,124951 |
| 8 | 2 anos | 196 | +0,223436 | +0,220148 |
| 16 | 4 anos | 188 | +0,412874 | +0,428383 |
| 24 | 6 anos | 180 | +0,539528 | +0,529303 |
| 32 | 8 anos | 172 | +0,599629 | +0,622449 |
| 40 | 10 anos | 164 | +0,623618 | +0,633033 |

As duas estratégias de suavização — gaussiana e média móvel — mostram aumento da associação positiva nesta série. Elas não são operações idênticas e não devem ser tratadas como se produzissem as mesmas escalas.

## 6. Método C — Agregação em blocos não sobrepostos

Também foram calculadas médias em blocos consecutivos, sem sobreposição, agrupando os trimestres a partir do início da série. O trecho final incompleto foi descartado em cada tamanho de bloco.

| Bloco | Duração | Número de blocos completos | Pearson (r) | Spearman (\rho) |
|---:|---|---:|---:|---:|
| 1 trimestre | 1 trimestre | 203 | +0,065015 | +0,103707 |
| 4 trimestres | 1 ano | 50 | +0,138760 | +0,156742 |
| 8 trimestres | 2 anos | 25 | +0,200635 | +0,264615 |
| 16 trimestres | 4 anos | 12 | +0,403652 | +0,370629 |
| 24 trimestres | 6 anos | 8 | +0,508822 | +0,404762 |
| 32 trimestres | 8 anos | 6 | +0,512557 | +0,257143 |
| 40 trimestres | 10 anos | 5 | +0,748777 | +0,900000 |

A tendência geral de maior associação em blocos maiores também aparece, mas a quantidade de blocos cai bastante. O resultado de 10 anos baseia-se em apenas cinco pares de médias e, portanto, é especialmente instável. A diferença entre janelas sobrepostas e blocos não sobrepostos mostra que a regra de agregação faz parte do método e precisa ser documentada.

## 7. Método D — Mudanças trimestrais em vez de níveis

Para evitar que a interpretação dependa apenas dos níveis das séries, foram calculadas primeiras diferenças:

\[
\Delta u_t=u_t-u_{t-1},\qquad
\Delta\pi_t=\pi_t-\pi_{t-1}.
\]

A correlação entre as mudanças trimestrais, sem suavização, foi:

\[
r_{\Delta u,\Delta\pi}=-0{,}143210.
\]

Ao suavizar as séries de primeiras diferenças:

| (\sigma) em trimestres | Correlação entre as primeiras diferenças suavizadas |
|---:|---:|
| 0 | −0,143210 |
| 1 | −0,309337 |
| 2 | −0,376439 |
| 4 | −0,282929 |
| 8 | +0,060542 |
| 12 | +0,227442 |
| 16 | +0,242825 |

A associação das mudanças começa negativa e aproxima-se do positivo com suavização mais ampla. Não foi criada uma classificação P/A/U porque não há, nesta fase, limiares econômicos predefinidos e justificados para declarar presença ou ausência da relação. A tabela é mantida como medida contínua e exploratória.

## 8. Sensibilidade à divisão histórica da amostra

A série completa foi separada em dois períodos, somente para verificar heterogeneidade temporal:

| Período | Observações | Correlação de Pearson entre níveis |
|---|---:|---:|
| 1959Q1–1983Q4 | 100 | +0,091351 |
| 1984Q1–2009Q3 | 103 | −0,061234 |
| Amostra completa | 203 | +0,065015 |

O sinal e a intensidade não são constantes entre os dois subperíodos. Isso impede interpretar o coeficiente da amostra total como uma relação estável em todos os regimes.

As autocorrelações de primeira ordem das séries originais também são elevadas:
- desemprego: aproximadamente 0,971975;
- inflação: aproximadamente 0,644862.

A dependência temporal é, portanto, um aspecto importante. O número bruto de observações não equivale ao número de informações independentes.

## 9. Sensibilidade à primeira observação

A primeira taxa de inflação aparece como zero por construção do conjunto. Ao excluir 1959Q1:
- Pearson sem suavização mudou de 0,065015 para 0,064904;
- Pearson com (\sigma=16) mudou de 0,658868 para 0,660340.

A exclusão dessa observação isolada quase não alterou os resultados principais desta bateria. Isso não resolve os outros problemas de dependência temporal, tendências e possíveis mudanças estruturais.

## 10. Comparação com a Linha/Curva da Infinitude

**Conexões:**
- O estudo observa uma relação entre duas características (desemprego e inflação) em escalas temporais diferentes, aproximando-se da pergunta geral das Fórmulas 119–120.
- O perfil contínuo (r_{\sigma}) permite observar a variação de intensidade e sinal por escala.
- A diferença entre níveis, médias móveis, blocos e primeiras diferenças mostra que método, janela e unidade de análise precisam fazer parte dos critérios (\mathcal M_i) e (\mathcal C_i).

**O que não se deve fazer:**
- Não converter automaticamente os valores em P/A/U com os limiares usados no experimento sintético.
- Não declarar a relação causal.
- Não afirmar que o aumento da correlação após suavização demonstra uma relação econômica estrutural.
- Não tratar médias móveis sobrepostas como observações independentes.
- Não declarar que o resultado representa a economia dos EUA depois de 2009.

**Resultado provisório:** o conjunto histórico confirma que a medida de associação depende fortemente da escala temporal e da transformação escolhida. Isso constitui um exercício real de análise multiescalar, mas não valida por si só a contribuição específica das fórmulas.

## 11. Limitações e próximos cálculos

1. Testar estacionariedade, tendências e mudanças estruturais antes de inferência.
2. Comparar regressões e modelos econométricos de referência, sem atribuir causalidade a uma correlação.
3. Construir intervalos de incerteza que preservem dependência temporal, comparando diferentes comprimentos de bloco e métodos de bootstrap.
4. Repetir com outras relações do próprio conjunto, sempre justificando a escolha das variáveis.
5. Repetir a análise em conjuntos públicos independentes e períodos distintos.
6. Somente após esses testes discutir limiares e estados P/A/U/NA para o domínio econômico.

## 12. Reprodutibilidade e proveniência

- Conjunto: `statsmodels.datasets.macrodata`.
- Versão local do Statsmodels: 0.14.6.
- Observações: 203; frequência trimestral; 1959Q1–2009Q3.
- Variáveis analisadas: `unemp` e `infl`.
- NumPy: 2.3.5; SciPy: 1.17.0; Pandas: 2.2.3.
- Suavização gaussiana: `scipy.ndimage.gaussian_filter1d`, `mode="reflect"`.
- As métricas foram calculadas sobre os dados locais distribuídos pelo Statsmodels; a documentação pública foi usada para confirmar o escopo e a proveniência da amostra.

## 13. Estado do avanço

**Obtido:** primeiro exercício multiescalar com dados históricos reais e públicos; cálculos reproduzíveis de correlação por suavização gaussiana, médias móveis, blocos não sobrepostos, primeiras diferenças e subperíodos.

**Não obtido:** comprovação causal, validade fora da amostra, estabilidade universal, vantagem sobre métodos econométricos ou validação independente da Linha/Curva da Infinitude.

O estudo permanece aberto. O resultado deve ser mantido como evidência descritiva condicionada ao conjunto, sem ser promovido a conclusão geral.
